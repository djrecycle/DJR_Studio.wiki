# Arsitektur

Halaman untuk yang ingin ikut mengembangkan. Kalau kamu hanya memakai aplikasinya,
[Panduan Cepat](Panduan-Cepat) lebih berguna.

---

## Peta folder

| Folder | Isi |
|---|---|
| `src/app` | bootstrap JUCE, window, session state, undo history, typing keyboard |
| `src/audio` | engine, transport, track, mixer, clip audio, metronome, automation |
| `src/midi` | MIDI input, model not, clip, model piano roll, chord & scale |
| `src/plugins` | scanner VST3, manager, chain, jendela editor plugin |
| `src/recording` | rekaman audio & MIDI |
| `src/export` | render offline: seluruh mix, dan per-track untuk freeze |
| `src/project` | serialisasi `.djrs`, layout track |
| `src/ui` | seluruh komponen GUI |
| `tests` | test engine offline |

## Batas yang dipatok

| Hal | Batas |
|---|---|
| Track per sesi | 64 |
| Send per track | 4 |
| Pattern | 16 |
| Penempatan pattern per track | 256 |
| Automation lane per track | 32 |
| Plugin per rantai insert | 32 |
| Kanal per plugin | 8 |
| Langkah undo | 64 |

Batas-batas ini bukan sekadar angka aman — banyak di antaranya dipakai untuk
mengalokasi buffer di muka, supaya audio thread tidak pernah perlu menumbuhkan
apa pun.

---

## Dua thread

Ini inti dari seluruh desainnya.

**Message thread** menjalankan GUI, memuat plugin, membaca dan menulis file,
dan mengedit project. Ia boleh memblokir, boleh mengalokasi, boleh lambat.

**Audio thread** menjalankan `Mixer::process` sekali per blok. Ia **tidak boleh**
mengalokasi, membuka file, atau menunggu lock — sekali saja ia terlambat,
hasilnya bukan bug yang samar, tapi bunyi patah yang langsung terdengar.

### Aturan yang dipakai konsisten

**1. Audio thread selalu `try-lock`, tidak pernah menunggu.**

```cpp
const juce::SpinLock::ScopedTryLockType scoped(trackLock);
if (! scoped.isLocked())
    return;
```

Gagal dapat lock berarti message thread sedang mengubah sesuatu. Melewatkan satu
blok jauh lebih murah daripada membuat device menunggu.

**2. Message thread menahan lock sesingkat mungkin — tanpa alokasi di dalamnya.**

Konsekuensi dari aturan 1: setiap mikrodetik lock dipegang message thread adalah
jendela di mana audio thread bisa gagal dan blok itu keluar sunyi. Jadi alokasi
dan aritmetika dikeluarkan dari dalam lock, buffernya jadi member yang
kapasitasnya diambil di `prepare()`.

**3. Lepas di bawah lock, hancurkan di luarnya.**

```cpp
{
    const juce::SpinLock::ScopedLockType scoped(lock);
    detached = std::move(owned);      // audio thread tidak akan melihatnya lagi
}
detached.reset();                     // free() terjadi di sini, bukan di dalam lock
```

Membebaskan plugin atau buffer sample bisa memakan waktu lama. Menulis pointernya
jadi null **di bawah** lock itulah pembatasnya: callback yang sudah masuk pasti
sudah selesai (karena kita menunggunya), dan setiap callback berikutnya melihat
tidak ada apa-apa. Pola ini dipakai di `Mixer::removeTrack`,
`Track::setFrozenAudio`, `Track::clearPlugins`, dan `Recorder::stop`.

**4. Siapkan sebelum dipublikasikan.**

Track dan plugin di-`prepare()` sebelum masuk ke daftar yang dibaca audio thread,
supaya audio thread tidak pernah melihat objek yang belum siap.

**5. Nilai skalar lewat `std::atomic`, bukan lock.**

Volume, pan, mute, solo, posisi transport — semuanya atomic dengan
acquire/release. Tidak perlu lock untuk satu `float`.

---

## Alur satu blok audio

```
AudioEngine::audioDeviceIOCallbackWithContext
  │
  ├─ salin input device ke buffer sendiri
  ├─ ambil MIDI live dari keyboard / hardware
  ├─ recorder mengambil input   ← sebelum metronome, supaya klik tidak terekam
  │
  ├─ Mixer::process
  │    │
  │    ├─ tentukan siapa yang terdengar (solo, dan bus yang menyuapinya)
  │    ├─ kosongkan buffer penjumlahan bus
  │    │
  │    └─ untuk tiap track dalam urutan topologis:
  │         ├─ Track::processAudio
  │         │    ├─ baca kurva automation
  │         │    ├─ gabungkan MIDI live
  │         │    ├─ render: clip audio, atau not → instrument
  │         │    ├─ instrument (VST3 atau preview synth)
  │         │    ├─ channel: envelope, filter, LFO, arpeggiator
  │         │    ├─ rantai insert
  │         │    ├─ ambil tap pre-fader
  │         │    └─ volume & pan
  │         ├─ tahan untuk PDC        ← sebelum dijumlahkan ke mana pun
  │         ├─ jumlahkan ke bus tujuan tiap send
  │         └─ jumlahkan ke output utama: bus, atau master
  │
  ├─ metronome ditumpangkan
  └─ transport maju
```

**Urutan topologisnya** dibangun dengan algoritma Kahn dan disusun ulang setiap
kali routing berubah — sumber selalu selesai sebelum bus yang menerimanya. Kalau
sebuah siklus lolos validasi (yang seharusnya tidak mungkin), track sisanya tetap
ditambahkan ke urutan alih-alih dibuang: track yang hilang dari urutan akan
sunyi tanpa apa pun di layar yang menjelaskan kenapa.

**PDC** dipasang sebelum sinyal dijumlahkan ke mana pun, sehingga send dan output
utama sama-sama sudah lurus.

---

## Test

Test tidak ikut dibangun secara default:

```bash
cmake -S . -B build-debug -DDJR_STUDIO_BUILD_TESTS=ON
cmake --build build-debug -j$(nproc)
ctest --test-dir build-debug --output-on-failure
```

`ctest` hanya melaporkan lulus/gagal per suite. Untuk melihat tiap assert:

```bash
./build-debug/tests/djr_studio_engine_tests_artefacts/Debug/djr_studio_engine_tests
```

`djr_studio_engine_tests` menjalankan mixer **offline, tanpa audio device**,
dengan blok yang digerakkan tangan supaya assertion-nya deterministik. Yang
dicakup antara lain: insert effect tidak membisukan track, rekam WAV lalu baca
kembali, undo/redo, time signature, metronome, round-trip project, aritmetika
PDC, warp dan pitch, deteksi tempo & pitch, serta pembacaan meter dalam dB.

### Cara menambah test yang benar-benar berarti

**Buktikan test-nya gagal dulu.** Batalkan sementara perbaikannya, jalankan,
pastikan `FAIL`, lalu kembalikan. Test hijau yang belum pernah merah tidak
membuktikan apa pun.

**Untuk test MIDI, bandingkan urutan, bukan offset sample.** Note-off dan note-on
saat loop berputar sama-sama jatuh di sample 0. `MidiBuffer::addEvent`
menyisipkan event bertimestamp sama *setelah* yang sudah ada, jadi urutan
iterasi sama dengan urutan penulisan — itu yang bisa diperiksa.

### Batas yang harus disadari

Suite ini **single-thread dan offline**. Ia tidak pernah membuka audio device,
jadi ia tidak bisa menyentuh kelas bug yang justru paling sering muncul di sini:
race, alokasi di audio callback, dan kontensi lock. Untuk itu perlu build
ThreadSanitizer dengan `Mixer::process` dijalankan di thread terpisah.

Build ASan/UBSan bisa memakai ulang JUCE yang sudah diunduh:

```bash
cmake -S . -B build-asan -DDJR_STUDIO_BUILD_TESTS=ON \
  -DFETCHCONTENT_SOURCE_DIR_JUCE=$PWD/build-debug/_deps/juce-src \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer -g" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
```

UBSan akan melaporkan sejumlah `runtime error` di dalam kode hosting VST3 milik
JUCE (`juce_VST3Common.h`, `juce_VST3PluginFormat.cpp`) berupa *member call on
address which does not point to an object of type 'FUnknown'*. Itu false-positive
vptr yang sudah dikenal: interface COM-style VST3 memang di-cast melewati batas
ABI. Abaikan yang berasal dari `juce-src/`; yang perlu ditanggapi hanya yang
menunjuk ke `src/`.

---

## Gaya kode

- **C++20**, dibangun dengan `-Wall -Wextra -Wpedantic`, dan saat ini nol warning.
  Pertahankan begitu.
- **Komentar menjelaskan *kenapa*, bukan *apa*.** Kode di repo ini banyak memuat
  komentar yang menerangkan alasan sebuah keputusan diambil — terutama di jalur
  realtime, di mana pilihan yang tampak aneh biasanya justru yang benar. Ikuti
  pola itu; jangan menambah komentar yang sekadar mengulang baris di bawahnya.
- **Konvensi penamaan JUCE**: `camelCase` untuk fungsi dan variabel, `PascalCase`
  untuk tipe.

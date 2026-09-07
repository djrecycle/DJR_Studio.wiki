# Troubleshooting

---

## Tidak ada suara

Buka **Tools → Audio Device Settings** dan pastikan device outputnya benar.

Untuk PipeWire, pastikan `pipewire-audio` dan `pipewire-jack` terpasang.

Kalau device sudah benar tapi tetap sunyi, periksa berurutan:

1. Apakah ada track yang **solo**? Track yang di-solo membisukan yang lain.
2. Apakah tombolnya di **Pattern** sementara yang kamu harapkan susunan playlist?
   Mode Pattern hanya memutar pattern yang sedang aktif.
3. Apakah track itu outputnya dialihkan ke **bus** yang sedang mute?

---

## VST3 tidak terdeteksi

Plugin harus berada di salah satu dari:

```
~/.vst3
/usr/lib/vst3
/usr/local/lib/vst3
```

Lalu jalankan **Tools → Scan VST3 Plugins**.

**VST2 dan LV2 tidak didukung** sebagai format plugin host — hanya VST3.

---

## Audio tersendat atau patah-patah

**Cek dulu apakah kamu menjalankan build Debug.** Build Debug mengaktifkan
assertion JUCE dan mematikan optimasi; audionya akan tersendat walau tidak ada
yang salah. Untuk pemakaian sehari-hari selalu pakai Release:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
./build/djr_studio_artefacts/Release/djr_studio
```

Kalau sudah Release dan masih tersendat, naikkan buffer size di **Tools → Audio
Device Settings**. Buffer lebih besar berarti latensi lebih tinggi tapi lebih
tahan terhadap beban.

Sesi yang berat karena instrument virtual bisa diringankan dengan
**[freeze track](Mixer-dan-Routing#freeze-track)**.

---

## Linker error JUCE setelah ganti build type

Hapus folder build lama sekali, lalu configure ulang:

```bash
rm -rf build build-debug build-release
```

---

## Hasil export lebih panjang dari yang diduga

Panjang export dihitung dari titik terjauh di **seluruh** project — termasuk not
yang tertinggal di slot pattern yang tidak pernah kamu tempatkan di playlist.

Periksa keenam belas slot pattern; kemungkinan ada sisa not di salah satunya.

---

## Hasil export cuma pattern, bukan lagunya

Export mengikuti tombol **Pattern/Song**. Pindahkan ke **Song** sebelum
meng-export kalau yang kamu mau lagu utuh.

---

## Rekaman mengambil input yang salah

Tiap track memilih inputnya sendiri, dan bawaannya bukan selalu yang kamu kira.
Klik kanan channel strip di mixer → **Input**, lalu pilih kanal yang benar.

Lihat [Rekaman dan Export](Rekaman-dan-Export#menyiapkan-input).

---

## Huruf di keyboard membunyikan not, bukan menjalankan shortcut

Typing keyboard sedang menyala, dan ia mendapat hak pertama atas setiap huruf
yang dipetakannya — sama seperti FL.

Matikan dari **Preferences**, atau pakai versi ber-modifier dari shortcut yang
kamu mau (`Ctrl+R` untuk record, `Ctrl+↑`/`Ctrl+↓` untuk oktaf).

Lihat [Pintasan Keyboard](Pintasan-Keyboard#typing-keyboard).

---

## Project tidak mau terbuka

`.djrs` menyimpan **jalur** ke file audio, bukan salinan audionya. Kalau sample
atau hasil freeze dipindahkan setelah project disimpan, clipnya tidak akan
ketemu.

Kembalikan file-file itu ke lokasi semula, atau impor ulang.

---

## Masih bermasalah

Buka [issue di repositori](https://github.com/djrecycle/DJR_Studio/issues) dan
sertakan:

- distro dan versinya
- output **Help → About** (memuat commit asal build tersebut)
- apakah build Debug atau Release
- audio backend: ALSA, JACK, atau PipeWire

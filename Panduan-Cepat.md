# Panduan Cepat

Dari sesi kosong sampai file WAV, sekitar sepuluh menit.

---

## Model kerjanya dulu

Ini penting dipahami sebelum menyentuh apa pun, karena berbeda dari DAW
berbasis-timeline seperti Ardour atau Reaper:

```
  pattern  ──ditempatkan──►  playlist  ──dirender──►  WAV
 (isi not)                  (susunan)
```

Kamu **tidak** menulis lagu langsung di timeline. Kamu menulis potongan pendek
bernama **pattern**, lalu menempatkan pattern itu berkali-kali di playlist.
Mengubah isi sebuah pattern otomatis mengubah semua penempatannya sekaligus.

Tombol **Pattern / Song** di transport bar menentukan apa yang **terdengar**:

- **Pattern** — hanya pattern yang sedang diedit, diulang terus. Untuk menulis.
- **Song** — seluruh susunan playlist. Untuk mendengarkan lagunya.

Playlist tetap menampilkan penempatan pattern di kedua mode; tombol itu hanya
soal apa yang diputar, persis seperti FL.

---

## 1. Sesi baru

Sesi kosong sudah berisi enam track siap pakai:

| Track | Jenis | Catatan |
|---|---|---|
| Drums | MIDI | menjawab dengan drum kit, bukan suara bernada |
| Bass, Pad, Keys | MIDI | preview synth bernada |
| Vox, FX | Audio | untuk rekaman dan sample |

Track MIDI berbunyi lewat **preview synth** bawaan selama belum ada instrument
VST3 yang dimuat — jadi kamu bisa langsung mulai tanpa memasang plugin apa pun.

## 2. Bikin beat

Pilih track **Drums**, buka panel **Editor**, lalu pindah ke **Step Sequencer**.

Empat lane drum, satu halaman = satu bar. Di 4/4 itu 16 pad; di 3/4 jadi 12 pad.
Klik pad untuk menyalakan step.

Pad ini menulis not MIDI sungguhan ke clip yang sama dengan yang dilihat piano
roll — step sequencer dan piano roll adalah dua jendela ke data yang sama, bukan
dua sistem terpisah. Apa yang kamu ketuk di sini akan muncul sebagai not di sana.

Tekan **Space** untuk memutar. Pastikan tombolnya di **Pattern** supaya
pattern-nya mengulang.

## 3. Tambah melodi

Pilih track **Bass**, kembali ke **Piano Roll** di panel Editor.

Dengan tool **Draw**, klik di grid untuk menaruh not. Sapukan mouse untuk
menaruh beberapa sekaligus. Tidak punya keyboard MIDI? Ada keyboard on-screen
untuk mendengar not sebelum menaruhnya, dan keyboard komputermu juga bisa
dipakai — lihat [Pintasan Keyboard](Pintasan-Keyboard#typing-keyboard).

Kalau belum lancar teori musik, nyalakan **scale highlight** supaya baris yang
di luar nada tersamar, dan pakai **chord stamp** untuk menaruh akord utuh dengan
satu klik. Keduanya ada di menu helper di toolbar piano roll —
lihat [Piano Roll](Piano-Roll).

## 4. Susun di playlist

Pattern tadi adalah pattern 1. Untuk membuat bagian lain, pindah ke pattern
berikutnya lewat panah di header Editor dan tulis isi yang berbeda. Tersedia 16
slot pattern.

Di panel **Playlist**, pakai tool **Paint** untuk menaruh pattern di timeline.
Satu pattern boleh ditempatkan berkali-kali, dan tiap penempatan boleh dipotong
berbeda tanpa mengubah pattern aslinya.

Pindahkan tombol ke **Song**, tekan **Space** — sekarang yang terdengar susunan
lengkapnya.

## 5. Mixing

Buka panel **Mixer**. Tiap track punya fader, pan, dan meter yang dibaca dalam
desibel.

Butuh reverb yang dipakai bareng beberapa track? Itu pekerjaan bus — lihat
[Mixer dan Routing](Mixer-dan-Routing).

Ingin volume berubah sepanjang lagu? Klik kanan fader untuk membuat
**automation lane**, yang muncul sebagai lane sendiri di bawah track di
playlist.

## 6. Export

**Pastikan tombolnya di Song lebih dulu** — export mengikuti tombol Pattern/Song,
jadi export saat mode Pattern akan menghasilkan patternnya saja, bukan lagunya.

Lalu **File → Export Audio**, tentukan nama file. Panjangnya dihitung otomatis
dari isi project; tidak ada rentang bar yang perlu diisi. Rendernya offline dan
lebih cepat dari realtime — tidak perlu menunggu selama durasi lagu.

Hasilnya WAV 24-bit stereo. Detailnya di
[Rekaman dan Export](Rekaman-dan-Export#export-wav).

---

## Simpan sesering mungkin

**Ctrl+S**. Project tersimpan sebagai file `.djrs` yang memuat pattern,
penempatan, routing mixer, automation, dan state parameter tiap plugin VST3.

v1.0.0 belum diuji di banyak distro. Jangan pertaruhkan pekerjaan penting pada
satu file yang belum pernah kamu buka ulang — sesekali tutup dan buka lagi
projectmu untuk memastikan semuanya kembali utuh.

---

## Selanjutnya

- **[Piano Roll](Piano-Roll)** — tujuh tool, chord stamp, scale, velocity lane
- **[Playlist](Playlist)** — delapan tool, warp, automation lane
- **[Pintasan Keyboard](Pintasan-Keyboard)** — daftar lengkap

# Mixer dan Routing

---

## Channel strip

Tiap track punya fader, knob pan, tombol mute/solo, dan meter.

**Meternya dibaca dalam desibel, bukan amplitudo.** Ini penting: kalau digambar
linier, not pada level yang benar-benar normal akan duduk di seperlima bawah bar
dan menaikkan fader nyaris tidak menggerakkannya. Dengan skala dB, -6 dBFS
duduk sekitar sepersepuluh dari atas, dan lantainya di -60 dBFS.

---

## Bus dan send

Sampai **64 track** dalam satu sesi, tiap track punya **4 slot send**.

### Membuat bus

Bus dibuat dari playlist — klik kanan area track, pilih tambah bus. Bus adalah
track yang tugasnya menerima kiriman dari track lain, memprosesnya sekali, lalu
meneruskannya.

### Dua cara mengirim ke bus

| Cara | Efeknya |
|---|---|
| **Alihkan output** | seluruh sinyal track pergi ke bus, tidak lagi langsung ke master |
| **Send** | salinan sinyal dikirim ke bus, sementara aslinya tetap jalan ke master |

Send dipakai untuk efek yang dibagi — satu reverb yang menerima kiriman dari
beberapa track sekaligus. Alih output dipakai untuk pengelompokan — semua drum
lewat satu bus supaya bisa di-fader bersama.

### Pre-fader vs post-fader

Tiap send bisa diambil sebelum atau sesudah fader track:

- **Post-fader** (bawaan) — menurunkan fader ikut menurunkan kiriman ke bus.
  Ini yang biasanya kamu mau: reverbnya ikut mengecil bersama sinyal keringnya.
- **Pre-fader** — kiriman tetap sama berapa pun posisi fader. Berguna untuk
  monitor mix, atau efek yang harus tetap ada saat sinyal keringnya diturunkan
  habis.

Titik ambilnya persis di antara insert dan fader — itulah arti "pre-fader", dan
itu sebabnya menggeser fader tidak ikut menggeser send-nya.

### Feedback loop dicegah

Routing yang akan membuat sinyal berputar balik ke dirinya sendiri **ditolak**,
dan tujuan yang akan menyebabkannya ditampilkan abu-abu di menu — bukan
ditawarkan lalu ditolak setelah diklik.

Track diproses dalam urutan topologis: sumber selalu selesai sebelum bus yang
menerimanya, jadi saat giliran sebuah bus tiba, semua yang mengisinya sudah
lengkap.

### Solo dan bus

Men-solo track yang outputnya lewat bus otomatis membuka bus itu juga. Tanpa
itu, men-solo sebuah track justru akan membisukannya — karena jalan keluarnya
ikut tertutup.

---

## Freeze track

Merender satu track ke file, lalu memutar hasil render itu saja. Instrument dan
seluruh insert dilepas dari CPU sampai di-unfreeze.

Yang tetap jalan setelah di-freeze: **volume, pan, dan routing**. Jadi track
beku tetap bisa dimixing seperti biasa — yang hilang hanya kemampuan mengubah
not atau setelan pluginnya.

Berguna saat sesi mulai berat karena instrument virtual yang mahal, sementara
part-nya sendiri sudah selesai.

---

## Plugin delay compensation

Berjalan otomatis, tidak ada yang perlu disetel.

Plugin sering butuh waktu untuk memproses — sebuah look-ahead limiter mungkin
menahan sinyal beberapa ribu sample. Tanpa kompensasi, track dengan plugin
seperti itu akan terdengar terlambat dibanding track lain.

Cara kerjanya: jalur terpanjang dari sumber mana pun ke master dihitung, lalu
setiap track lain **ditahan** selama selisihnya, sehingga semuanya tiba
serentak. Penahanannya dipasang sebelum sinyal dijumlahkan ke mana pun — jadi
send dan output utama sama-sama sudah lurus, dan bus di hilir menerima sinyal
yang sudah sejajar.

Bus tidak dikompensasi lagi: semua yang masuk ke bus sudah sejajar sejak
sumbernya, jadi menahannya sekali lagi justru akan menggandakan penundaan.

Latensi total yang dibawa mix bisa dilihat di status bar.

Sistem ini juga memantau perubahan di tengah jalan — sebuah plugin yang mengubah
latensinya sendiri saat berjalan (biasanya karena tombol oversampling) akan
tertangkap, karena tidak ada mekanisme di VST3 yang memberi tahu host soal itu.

---

## Insert chain

Panel **Insert Chain** menampilkan rantai efek track yang sedang dipilih. Plugin
diproses berurutan dari atas ke bawah.

Instrument berada di posisi khusus di depan rantai — dialah yang mengubah MIDI
jadi audio, jadi ia selalu jalan lebih dulu.

Di antara instrument dan insert ada tahap milik channel itu sendiri: envelope,
filter, LFO, dan arpeggiator. Letaknya di situ persis seperti FL, dan itulah
sebabnya envelope membentuk suara instrumentnya, bukan membentuk apa pun yang
sudah diubah oleh insert.

---

## Master

Strip paling kanan. Gain master dan meter akhir.

Meternya membaca sinyal setelah semua penjumlahan — kalau di sini merah,
turunkan fader track, bukan gain masternya.

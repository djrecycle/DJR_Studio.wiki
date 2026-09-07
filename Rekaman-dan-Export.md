# Rekaman dan Export

---

## Merekam audio

### Menyiapkan input

Tiap track memilih inputnya sendiri, bukan selalu ikut soket pertama device.
Klik kanan channel strip di mixer → **Input**, lalu pilih:

- **None** — track tidak menerima input
- **In 1**, **In 2**, … — satu kanal, mono
- **In 1 + In 2**, … — sepasang kanal, stereo

Ini yang membuat kamu bisa merekam gitar di soket 2 sementara mikrofon di soket
1 dipakai track lain.

### Merekam

1. **Arm** track yang mau direkam
2. Nyalakan **input monitoring** kalau ingin mendengar sinyalnya saat merekam
3. Tekan **Ctrl+R** (atau **R** kalau typing keyboard sedang mati)

Hasilnya WAV **24-bit**, ditulis ke disk oleh thread terpisah supaya audio
callback tidak pernah menunggu operasi file.

### Metronome dan count-in

Metronome dinyalakan dari **Tools → Metronome**.

Count-in — klik kosong sebelum rekaman benar-benar jalan — diatur di menu yang
sama: **off**, **1 bar**, atau **2 bar**.

Klik metronome ditumpangkan di atas mix **setelah** recorder mengambil
inputnya, jadi tidak pernah ikut terekam. Klik itu juga tetap berbunyi saat
transport berhenti, karena count-in memang harus berbunyi sebelum playback
berguling.

---

## Merekam MIDI

Hubungkan keyboard MIDI, arm track MIDI, lalu rekam seperti di atas. Not yang
kamu mainkan masuk ke pattern yang sedang aktif.

Tanpa hardware MIDI, keyboard komputer bisa dipakai — lihat
[Pintasan Keyboard](Pintasan-Keyboard#typing-keyboard).

### Ke mana not live pergi

- Kalau ada track yang **di-arm**, not live masuk ke track itu
- Kalau **tidak ada** yang di-arm, not live mengikuti track yang sedang
  **dipilih**

Aturan kedua itu yang membuat keyboard langsung berbunyi begitu kamu memilih
sebuah track, tanpa perlu meng-arm apa pun.

---

## Export WAV

**File → Export Audio**, lalu tentukan nama dan lokasi file.

### Yang perlu diketahui sebelum menekannya

> **Export mengikuti tombol Pattern/Song.** Export saat mode **Pattern** akan
> merender pattern yang sedang aktif, bukan lagunya. Pastikan tombolnya di
> **Song** kalau yang kamu mau lagu utuh.

### Yang ditentukan otomatis

| Hal | Nilainya |
|---|---|
| Titik mulai | selalu dari awal |
| Panjang | dihitung dari isi project, dibulatkan ke atas ke bar penuh |
| Sample rate | mengikuti audio device yang sedang aktif |
| Format | WAV 24-bit stereo |

Tidak ada rentang bar yang perlu diisi.

Perhitungan panjangnya mengambil titik terjauh dari **semua** penempatan
pattern, **semua** not di keenam belas slot pattern, dan **semua** clip audio.
Konsekuensinya: not yang tertinggal di pattern yang tidak pernah kamu tempatkan
di playlist tetap ikut memperpanjang hasil export. Kalau file hasilnya lebih
panjang dari yang kamu duga, itu biasanya penyebabnya.

### Ekornya

Setelah bagian bermusik selesai, render diteruskan sebentar supaya apa pun yang
masih berdengung — reverb tail, release panjang — sempat meluruh, bukan berhenti
mendadak dengan bunyi klik. Ekor itu berhenti sendiri begitu sinyalnya benar-benar
senyap.

### Kecepatan

Render berjalan offline, lebih cepat dari realtime. Lagu lima menit tidak butuh
lima menit untuk di-export.

---

## Menyimpan project

**Ctrl+S**. Formatnya `.djrs`, memuat:

- pattern dan isinya
- penempatan di playlist, beserta potongan tiap penempatan
- clip audio: trim, fade, gain, mode warp, pitch, dan riwayat edit destruktifnya
- routing mixer: output, send, pre/post-fader
- automation lane beserta seluruh titiknya
- state parameter tiap plugin VST3
- setelan channel: envelope, filter, LFO, arpeggiator
- layout panel

Edit destruktif pada sample (reverse, normalise) disimpan sebagai **daftar
operasi**, bukan salinan audionya. File di disk tetap yang asli, dan daftar
pendek itu diputar ulang saat project dibuka — jauh lebih hemat daripada
menyimpan salinan kedua tiap take yang pernah dinormalisasi.

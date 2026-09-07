# DJR_Studio

DAW native Linux berbasis C++20, JUCE 8, dan CMake. MIDI, audio, VST3, mixer,
piano roll, dan step sequencer dalam satu shell panel mengambang ala FL Studio.

**Versi saat ini: 1.0.0**

---

## Mulai dari mana

| Kalau kamu… | Buka ini |
|---|---|
| Baru pertama kali memasang | **[Instalasi](Instalasi)** |
| Sudah terpasang, ingin bikin lagu pertama | **[Panduan Cepat](Panduan-Cepat)** |
| Mencari fungsi tombol tertentu | **[Pintasan Keyboard](Pintasan-Keyboard)** |
| Ada yang tidak jalan | **[Troubleshooting](Troubleshooting)** |
| Mau ikut mengembangkan | **[Arsitektur](Arsitektur)** |

## Panduan per bagian

- **[Playlist](Playlist)** — menyusun pattern dan clip audio di timeline,
  automation lane, warp mengikuti tempo
- **[Piano Roll](Piano-Roll)** — menulis not, chord stamp, scale highlight,
  velocity lane, step sequencer
- **[Mixer dan Routing](Mixer-dan-Routing)** — send/bus, freeze track, plugin
  delay compensation
- **[Rekaman dan Export](Rekaman-dan-Export)** — merekam audio & MIDI,
  metronome, count-in, render WAV

## Apa itu DJR_Studio

Sebuah DAW yang dibangun khusus untuk Linux — bukan port, bukan lapisan
kompatibilitas. Alur kerjanya meniru FL Studio: kamu menulis **pattern** di
piano roll atau step sequencer, lalu **menempatkan** pattern itu berkali-kali di
playlist. Tombol Pattern/Song menentukan mana yang terdengar — pattern yang
sedang diedit saja, atau seluruh susunan playlist.

Yang membedakannya dari kebanyakan proyek DAW hobi:

- **Audio engine realtime-safe.** Tidak ada alokasi memori, file I/O, atau lock
  yang memblokir di dalam audio callback. Ini bukan klaim di atas kertas — ada
  test offline yang menjalankan mixer tanpa audio device untuk membuktikannya.
  Detailnya di [Arsitektur](Arsitektur).
- **Plugin delay compensation otomatis.** Track dengan latensi plugin berbeda
  tetap serentak sampai ke master.
- **VST3 penuh**, termasuk state parameter yang ikut tersimpan ke project.

## Batasan yang perlu diketahui

- **Linux saja.** Tidak ada build Windows atau macOS.
- **VST3 saja.** VST2 dan LV2 tidak didukung sebagai format plugin host.
- **Belum diuji luas.** v1.0.0 berjalan baik di Debian/Ubuntu, tapi belum
  melewati pengujian di banyak distro. Simpan pekerjaanmu sesering mungkin.

## Lisensi & sumber

Kode dan lisensi ada di [repositori utama](https://github.com/djrecycle/DJR_Studio).

# Piano Roll

Tempat menulis not. Ada di panel **Editor**, berbagi panel dengan step
sequencer — keduanya jendela ke clip yang sama, jadi apa pun yang kamu ketuk di
step sequencer muncul sebagai not di sini, dan sebaliknya.

---

## Tujuh tool

| Tool | Fungsi |
|---|---|
| **Select** | marquee, geser dan ubah panjang not; geser & hapus grup |
| **Draw** | menaruh not; sapukan mouse untuk serangkaian not sekaligus |
| **Delete** | menghapus not |
| **Mute** | membisukan not tanpa menghapusnya — tetap tergambar dan bisa diedit |
| **Slice** | memotong not jadi dua |
| **Zoom** | tarik rentang untuk memperbesar ke situ |
| **Playback** | klik untuk memindahkan playhead lalu memutar |

---

## Scale highlight

Membuat baris yang **di luar nada** tersamar, sehingga yang tersisa terang
hanyalah not yang cocok. Tidak ada yang dilarang — kamu tetap bisa menaruh not
di mana saja; ini bantuan mata, bukan pagar.

Buka lewat menu helper di toolbar piano roll:

- **Off (chromatic)** — semua baris sama terang, tidak ada yang disamarkan
- **Root** — nada dasar, 12 pilihan (C sampai B)
- **Scale** — 13 pilihan:

| Kategori | Pilihan |
|---|---|
| Dasar | chromatic, major, natural minor |
| Minor lain | harmonic minor, melodic minor |
| Mode | dorian, phrygian, lydian, mixolydian, locrian |
| Pentatonik & blues | major pentatonic, minor pentatonic, blues |

Memilih root saat highlight masih mati otomatis menyalakannya — memilih nada
dasar yang tidak mengubah apa pun di layar jelas bukan yang kamu maksud.

---

## Chord stamp

Mengubah tool **Draw**: alih-alih satu not, sekali klik menaruh akord utuh
dengan not dasar di tempat yang kamu klik.

Pilihannya dikelompokkan seperti chord picker FL:

| Kelompok | Isi |
|---|---|
| **Triads** | major, minor, diminished, augmented, sus2, sus4 |
| **Seventh chords** | major7, minor7, dominant7, diminished7, half-diminished7, minor-major7 |
| **Off** | kembali ke not tunggal |

Not hasil satu stampel diperlakukan sebagai **grup**: menggeser satu berarti
menggeser seluruh akord, mengubah panjang satu mengubah semuanya. Itu yang kamu
mau saat memindahkan progresi.

Kalau ingin membongkarnya dan menggarap tiap not sendiri-sendiri, pilih
akordnya lalu tekan **Ctrl+U** (*ungroup*).

---

## Velocity lane

Lajur di bawah grid yang menampilkan velocity tiap not sebagai batang. Tarik
batangnya untuk mengubah seberapa keras not itu dimainkan.

Nyalakan/matikan lewat **View → Velocity Lane**.

---

## Keyboard on-screen

Deretan tuts di sisi kiri. Klik untuk mendengar nadanya tanpa perlu hardware
MIDI — berguna untuk mencari not sebelum menaruhnya.

Keyboard komputermu juga bisa jadi keyboard MIDI. Ada dua layout, lihat
[Pintasan Keyboard](Pintasan-Keyboard#typing-keyboard).

---

## Follow playhead

Saat memutar, piano roll menggeser tampilan sendiri supaya playhead tetap
kelihatan. Kalau kamu ingin menggulir bebas sambil mendengarkan, matikan lewat
tombol follow di toolbar — playhead tetap bergerak, tampilannya saja yang
berhenti mengejar.

---

## Step sequencer

Halaman kedua dari panel Editor. Empat lane drum, satu halaman = satu bar:
16 pad di 4/4, 12 pad di 3/4.

Yang ditulisnya not MIDI sungguhan ke clip yang sama dengan piano roll — bukan
format terpisah. Ketuk pola drum di sini, buka piano roll, dan kamu akan melihat
not-notnya di sana siap digeser atau diubah velocity-nya.

---

## Pintasan

| Tombol | Fungsi |
|---|---|
| `Ctrl+C` / `Ctrl+V` | salin & tempel blok not |
| `Ctrl+U` | bongkar grup akord hasil chord stamp |
| `Ctrl+↑` / `Ctrl+↓` | geser not terpilih satu oktaf |
| `Delete` / `Backspace` | hapus not terpilih |
| `Esc` | batalkan pilihan |

Daftar lengkap termasuk pintasan global ada di
**[Pintasan Keyboard](Pintasan-Keyboard)**.

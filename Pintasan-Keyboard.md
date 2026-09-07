# Pintasan Keyboard

---

## Global

| Tombol | Fungsi |
|---|---|
| `Space` | putar / berhenti |
| `Esc` | tutup dialog |
| `Ctrl+N` | project baru |
| `Ctrl+O` | buka project |
| `Ctrl+S` | simpan project |
| `Ctrl+Z` | undo |
| `Ctrl+Shift+Z` atau `Ctrl+Y` | redo |
| `Ctrl+R` | mulai / hentikan rekaman |
| `R` | mulai / hentikan rekaman — **hanya saat typing keyboard mati** |
| `Ctrl+↑` / `Ctrl+↓` | naik / turun oktaf typing keyboard |

Undo/redo menyimpan **64 langkah**, mencakup seluruh edit clip maupun not.

---

## Piano roll

| Tombol | Fungsi |
|---|---|
| `Ctrl+C` | salin blok not terpilih |
| `Ctrl+V` | tempel |
| `Ctrl+U` | bongkar grup akord hasil chord stamp |
| `Ctrl+↑` / `Ctrl+↓` | geser not terpilih satu oktaf |
| `Delete` / `Backspace` | hapus not terpilih |
| `Esc` | batalkan pilihan |

`Ctrl+↑`/`Ctrl+↓` punya dua arti tergantung keadaan: kalau ada not yang
**terpilih**, ia menggeser not itu; kalau tidak ada, ia menggeser oktaf typing
keyboard.

---

## Playlist

| Tombol | Fungsi |
|---|---|
| `Delete` / `Backspace` | hapus clip terpilih |
| `Esc` | batalkan pilihan |

---

## Typing keyboard

Keyboard komputer dipakai sebagai keyboard MIDI. Dinyalakan dari
**Preferences**, dengan dua pilihan layout.

### Layout FL Studio

Dua baris, dua oktaf — layout yang dipakai FL dan tracker:

```
Oktaf atas :  2 3   5 6 7        (nada kromatis)
              Q W E R T Y U      (nada diatonis)

Oktaf bawah:  S D   G H J        (nada kromatis)
              Z X C V B N M      (nada diatonis)
```

### Layout Simple

Baris huruf dibaca lurus menaiki tangga nada:

```
A S D F G H J  =  C D E F G A B
```

Dengan nada kromatisnya di baris atasnya.

### Kenapa `R` bisa berarti dua hal

Saat typing keyboard **menyala**, ia mendapat hak pertama atas setiap huruf yang
dipetakannya — persis seperti FL. Dengan layout FL, `R` adalah F di atas middle
C, bukan record.

Itu sebabnya `Ctrl+R` ada: kombinasi itu tidak pernah bisa diklaim oleh baris
not, jadi record selalu bisa dijangkau apa pun keadaannya. Kalau typing keyboard
sedang mati, `R` polos juga berfungsi.

Alasan yang sama berlaku untuk pergeseran oktaf. Kebanyakan DAW menaruhnya di
`Z` dan `X`, tapi di layout FL kedua tombol itu adalah not — jadi di sini
dipakai `Ctrl+↑`/`Ctrl+↓`.

---

## Panel

Panel dibuka dan ditutup dari menu **View**:

| Panel | Isi |
|---|---|
| **Playlist** | timeline, penempatan pattern, automation lane |
| **Editor** | piano roll dan step sequencer |
| **Mixer** | channel strip, fader, routing |
| **Plugins** | daftar VST3 yang terpasang |
| **Insert Chain** | rantai efek track terpilih |
| **Sample Editor** | edit clip audio; tertutup sampai ada clip yang memintanya |

Menu View juga memuat **Reset Panel Layout** kalau susunannya terlanjur kacau,
serta pengalih **Velocity Lane** dan **Browser**.

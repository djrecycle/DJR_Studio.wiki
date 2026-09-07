# Playlist

Timeline tempat pattern dan clip audio disusun jadi lagu.

Playlist **selalu** menampilkan penempatan pattern. Tombol Pattern/Song di
transport bar hanya menentukan apa yang **terdengar** — bukan apa yang terlihat.

---

## Delapan tool

| Tool | Fungsi |
|---|---|
| **Select** | marquee, geser dan trim clip; geser & hapus grup |
| **Paint** | menaruh clip dengan klik atau sapuan; otomatis dipotong agar pas mengisi celah |
| **Delete** | menghapus clip |
| **Mute** | membisukan clip tanpa menghapusnya |
| **Slip** | menggeser isi di dalam clip, sementara clipnya tetap di tempat |
| **Slice** | memotong clip jadi dua, dengan garis pratinjau sebelum dipotong |
| **Zoom** | tarik rentang untuk memperbesar ke situ |
| **Playback** | klik untuk memindahkan playhead lalu memutar |

**Paint** punya perilaku yang layak diingat: kalau celah yang tersedia lebih
sempit dari clipnya, clipnya dipotong agar muat — bukan ditolak.

---

## Pattern vs penempatan

Satu pattern bisa ditempatkan berkali-kali di playlist, dan tiap penempatan
boleh dipotong berbeda — mengambil hanya separuh pattern, misalnya — **tanpa
mengubah patternnya sendiri**.

Konsekuensinya: mengedit isi sebuah pattern mengubah semua penempatannya
sekaligus. Itu fitur, bukan efek samping. Kalau kamu ingin variasi yang berdiri
sendiri, buat pattern baru (tersedia 16 slot).

Pattern bisa diberi nama supaya susunannya terbaca.

---

## Clip audio

Selain pattern, playlist menampung clip audio yang bisa digeser, di-trim,
dipotong, dan diberi fade.

### Warp mengikuti tempo

Clip audio bisa mengikuti tempo project lewat dua mode:

| Mode | Cara kerja | Kapan dipakai |
|---|---|---|
| **Resample** | mengubah kecepatan baca | cepat dan murah, **tapi pitch ikut bergeser** |
| **Stretch** | WSOLA | **pitch tetap** saat tempo berubah, lebih mahal |

Untuk drum loop yang tempo aslinya dekat dengan tempo lagu, resample biasanya
tidak terdengar bermasalah. Untuk vokal atau materi bernada, pakai stretch.

### Clip gain

Tiap clip audio punya handle gain berupa strip tipis di bagian atasnya. Tarik ke
atas/bawah untuk menaikkan atau menurunkan levelnya, terpisah dari fader track.

---

## Automation lane

Lane sendiri yang digambar di bawah track, berisi kurva yang mengendalikan satu
parameter sepanjang lagu.

**Membuatnya:** klik kanan fader atau knob pan di mixer, pilih *create
automation clip*. Itu rute terpendek dari mendengar level ke mengotomasinya.

Yang bisa diotomasi:

- **Volume** track
- **Pan** track
- **Tiap parameter plugin** yang dimuat di track itu

Titik-titik di kurva bisa ditarik, dan tiap segmen punya *tension* — tarik
handle-nya untuk melengkungkan garis. Kurvanya selalu monoton, jadi menarik
handle tidak akan pernah membuat garisnya berbalik arah.

Nilai di antara titik dibaca per sub-blok dan di-ramp, bukan dipatok satu nilai
per blok — sapuan cepat tetap mulus, tidak berubah jadi tangga yang terdengar.

---

## Tinggi lane

Tiap lane bisa ditarik tingginya sendiri-sendiri. Track yang sedang digarap bisa
dibuat tinggi, sisanya dipendekkan.

---

## Snap

Snap grid diatur dari transport bar. Selain `Line`, `Cell`, dan `None`, tersedia
pembagian sampai sepertiga dan seperenam:

`bar` · `beat` · `1/2 beat` · `1/3 beat` · `1/4 beat` · `1/6 beat` ·
`step` · `1/2 step` · `1/3 step` · `1/4 step` · `1/6 step`

Pembagian sepertiga itu yang membuat triplet bisa ditulis tanpa mematikan snap.

Setiap editor menerjemahkan `Line` dan `Cell` menurut zoom dan gridnya
masing-masing.

---

## Pintasan

| Tombol | Fungsi |
|---|---|
| `Delete` / `Backspace` | hapus clip terpilih |
| `Esc` | batalkan pilihan |

Daftar lengkap ada di **[Pintasan Keyboard](Pintasan-Keyboard)**.

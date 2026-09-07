# Instalasi

Ada dua jalan: pasang paket `.deb` yang sudah jadi, atau build dari sumber.

---

## Jalur cepat — paket `.deb`

```bash
sudo apt install ./djr-studio-1.0.0-Linux.deb
```

`apt install` (bukan `dpkg -i`) dipakai supaya dependensi ikut ditarik otomatis.

Jalankan lewat menu aplikasi (**DJR_Studio**) atau dari terminal:

```bash
djr_studio
```

Melepasnya kembali:

```bash
sudo apt remove djr-studio
```

---

## Build dari sumber

### 1. Dependensi

Debian / Ubuntu dan turunannya:

```bash
sudo apt update
sudo apt install -y build-essential cmake git pkg-config libasound2-dev libjack-jackd2-dev libfreetype6-dev libfontconfig1-dev libx11-dev libxext-dev libxinerama-dev libxcursor-dev libxrandr-dev libgl1-mesa-dev libcurl4-openssl-dev
```

Distro lain perlu padanan paket yang sama: ALSA, JACK, FreeType, Fontconfig,
X11 beserta ekstensinya (Xext, Xinerama, Xcursor, Xrandr), OpenGL, dan cURL.

JUCE **tidak** perlu dipasang atau di-clone terpisah — CMake menariknya sendiri
lewat `FetchContent` saat configure pertama.

### 2. Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

Configure pertama akan mengunduh JUCE, jadi butuh koneksi internet dan agak
lama. Build berikutnya memakai cache.

### 3. Jalankan

```bash
./build/djr_studio_artefacts/Release/djr_studio
```

> **Pakai Release, bukan Debug, untuk pemakaian sehari-hari.** Build Debug
> mengaktifkan assertion JUCE dan mematikan optimasi — audionya akan tersendat
> walau tidak ada yang salah. Debug hanya berguna saat mencari bug.

---

## Membuat paket `.deb` sendiri

```bash
cd build && cpack -G DEB
```

Atau pakai skrip yang sudah disediakan, yang membangun sekaligus memasang ulang:

```bash
./scripts/reinstall-deb.sh
```

Skrip itu membaca nama paket dari `CPackConfig.cmake` hasil configure, jadi
mengikuti sendiri setiap kali versinya naik.

Untuk sekadar menjalankan hasil build tanpa memasang:

```bash
./scripts/run-local.sh
```

---

## Menjalankan test

Test tidak ikut dibangun secara default — harus diminta:

```bash
cmake -S . -B build-debug -DDJR_STUDIO_BUILD_TESTS=ON
cmake --build build-debug -j$(nproc)
ctest --test-dir build-debug --output-on-failure
```

`ctest` hanya melaporkan lulus/gagal per suite. Untuk melihat tiap assert satu
per satu, jalankan binernya langsung:

```bash
./build-debug/tests/djr_studio_engine_tests_artefacts/Debug/djr_studio_engine_tests
```

Apa yang diuji dijelaskan di [Arsitektur](Arsitektur#test).

---

## Skema versi

Versi dibentuk otomatis saat configure: bagian angka dari `DJR_VERSION_BASE` di
`CMakeLists.txt`, sisanya dari git. Binary hasil build selalu bisa dilacak balik
ke commit asalnya — lihat **Help → About**. Build dari working tree yang masih
kotor ditandai `-dirty`, supaya sebuah artefak tidak pernah mengaku sebagai
commit yang bukan dirinya.

Selama `DJR_VERSION_STAGE` kosong (rilis stabil seperti `1.0.0`), paket Debian
memakai versi apa adanya. Kalau ada pre-release, `DJR_VERSION_STAGE` diisi
(misalnya `beta`) dan paketnya jadi `1.0.0~beta` — tilde membuatnya diurutkan
*di bawah* `1.0.0`, sehingga rilis stabil berikutnya terdeteksi sebagai upgrade.

---

Ada yang gagal? Lihat **[Troubleshooting](Troubleshooting)**.

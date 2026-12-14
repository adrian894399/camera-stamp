# Camera Stamp — Timestamp, Weather & Location

Aplikasi mobile pencatat dokumentasi foto lapangan berbasis **React Native (Expo)** dan **TypeScript** yang mengambil foto melalui kamera, menempelkan **stempel tanggal & jam real-time**, **alamat lokasi GPS**, **koordinat**, **temperatur & kondisi cuaca (Open-Meteo API)**, serta **watermark identitas** langsung ke atas foto dan menyimpannya ke galeri sebagai **satu file gambar JPG utuh**.

- **Nama:** Adrian Akbar Firdaus
- **NIM:** 41155050240017
- **Repository:** [camera-stamp](https://github.com/adrian894399/camera-stamp)

### Download Aplikasi (Android APK)

[![Download APK v1.0.0](https://img.shields.io/badge/Download_APK-v1.0.0_(Android)-0284c7?style=for-the-badge&logo=android&logoColor=white)](https://github.com/adrian894399/camera-stamp/releases/download/v1.0.0/Camera-Stamp-v1.0.0.apk)

- **Unduh Langsung APK:** [Camera-Stamp-v1.0.0.apk (`v1.0.0`)](https://github.com/adrian894399/camera-stamp/releases/download/v1.0.0/Camera-Stamp-v1.0.0.apk)
- **Halaman GitHub Releases:** [Releases `v1.0.0`](https://github.com/adrian894399/camera-stamp/releases/tag/v1.0.0)

---

## 1. Latar Belakang Aplikasi

Dalam aktivitas pelaporan lapangan, survei lokasi, absensi proyek, maupun dokumentasi kegiatan luar ruangan, sebuah foto sering kali perlu memiliki bukti kontekstual yang jelas: **kapan foto diambil**, **di mana lokasinya**, **berapa koordinat GPS-nya**, serta **bagaimana kondisi cuaca saat itu**. Menggunakan aplikasi kamera bawaan tidak menyertakan informasi cuaca maupun alamat secara otomatis di dalam gambar, sehingga menyulitkan verifikasi dokumentasi.

**Camera Stamp** dibangun untuk menjawab kebutuhan tersebut secara sederhana, cepat, dan tanpa ketergantungan API berbayar:

- Mengambil foto langsung dari kamera belakang maupun depan menggunakan **`expo-camera` (`CameraView`)**.
- Mendeteksi koordinat GPS (5 angka desimal) dan mengubahnya menjadi alamat lokasi (*reverse geocoding*) menggunakan **`expo-location`**.
- Mengambil suhu terkini (`°C`) dan kondisi cuaca berbahasa Indonesia secara gratis tanpa *API key* melalui **Open-Meteo Forecast API** berdasarkan kode cuaca standar **WMO**.
- Membekukan waktu tepat saat foto diambil, menggabungkan foto dan kartu stempel (*overlay*) menjadi satu file JPG utuh menggunakan **`react-native-view-shot`**, lalu menyimpannya ke galeri perangkat melalui **`expo-media-library`**.
- Menyertakan watermark **`Adrian Akbar Firdaus - 41155050240017`** pada kartu stempel (ikut tersimpan permanen di hasil foto galeri), layar izin kamera, serta *splash screen* kustom.

---

## 2. Teknologi, Alat, dan Library yang Digunakan

### A. Platform & Perangkat Pendukung
- **Expo Go** — Aplikasi klien Android/iOS untuk pengujian cepat via pemindaian QR Code (`npx expo start`).
- **Android SDK & Gradle** — Digunakan untuk membangun APK standalone Android (`Camera-Stamp-v1.0.0.apk`, mendukung `arm64-v8a`, `armeabi-v7a`, dan `x86_64`) dengan kompresi native library (`expo.useLegacyPackaging=true`) & R8 minification.
- **Node.js, npm / npx, & Metro Bundler** — Runtime dan bundler JavaScript/TypeScript.

### B. Framework, Bahasa, dan Library Utama

| Teknologi / Package | Versi | Kegunaan |
| :--- | :--- | :--- |
| **React Native** | `0.88.2` | Framework antarmuka aplikasi mobile lintas platform |
| **Expo** | `~58.1.3` | Toolchain, konfigurasi plugin izin native (`app.json`), dan runtime pengembangan |
| **React** | `19.3.0` | Library UI berbasis komponen fungsional & hooks (`useState`, `useEffect`, `useRef`) |
| **TypeScript** | `~6.0.3` | Static typing (*strict mode*) untuk menjamin keamanan tipe data |
| **expo-camera** | `~58.0.15` | Preview kamera layar penuh (`CameraView`), toggle belakang/depan, dan pengambilan foto (`takePictureAsync`) |
| **expo-location** | `~58.0.24` | Permintaan izin lokasi, pembacaan koordinat GPS (`getCurrentPositionAsync`), dan *reverse geocoding* alamat |
| **expo-media-library** | `~58.0.15` | Menyimpan gambar hasil penggabungan ke galeri perangkat via subpath `expo-media-library/legacy` dengan izin *write-only* (`saveToLibraryAsync`) |
| **react-native-view-shot** | `6.1.1` | Merender `<View ref={stampedPhotoRef} collapsable={false}>` (foto + kartu stempel) menjadi satu file `.jpg` utuh (`captureRef`) |
| **react-native-safe-area-context** | `~5.11.1` | Menjaga tata letak UI aman dari status bar & *notch* melalui `SafeAreaProvider` + `SafeAreaView` |
| **expo-status-bar** | `~58.0.6` | Pengaturan gaya status bar perangkat |

### C. Layanan API Eksternal (Gratis, Tanpa API Key)
- **Open-Meteo Forecast API:**
  `https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,weather_code&timezone=auto`
  Mengembalikan suhu aktual (`temperature_2m`, dibulatkan ke °C) dan kode cuaca WMO (`weather_code`).

### D. Pemetaan Kode Cuaca WMO (`mapWeatherCode`)

| Kode WMO | Label Bahasa Indonesia |
| :---: | :--- |
| `0` | Cerah |
| `1, 2` | Cerah Berawan |
| `3` | Berawan |
| `45, 48` | Berkabut |
| `51, 53, 55, 56, 57` | Gerimis |
| `61, 63, 65, 66, 67, 80, 81, 82` | Hujan |
| `71, 73, 75, 77, 85, 86` | Salju |
| `95, 96, 99` | Badai Petir |
| Lainnya | Tidak Diketahui |

### E. Struktur Proyek

```text
camera-stamp/
├── App.tsx                       # Seluruh logika kamera, GPS, Open-Meteo, view-shot, simpan galeri, & UI
├── index.ts                      # Entry point aplikasi Expo
├── app.json                      # Konfigurasi Expo, branding, splash screen, dan plugin izin kamera/lokasi/galeri
├── assets/
│   └── splash-custom.png         # Splash screen kustom tema gelap dengan watermark pengembang
├── screenshots/                  # Dokumentasi screenshot pengujian langsung APK Android & hasil JPG galeri
├── package.json                  # Daftar dependensi dan skrip npm
├── tsconfig.json                 # Konfigurasi TypeScript (strict mode)
└── README.md                     # Dokumentasi proyek
```

---

## 3. Cara Menjalankan dan Memakai Aplikasi

### A. Install Langsung via File APK (Direkomendasikan untuk HP Android)
Anda dapat langsung memasang aplikasi di HP Android tanpa perlu Node.js, laptop, atau Expo Go:
1. Unduh file **`Camera-Stamp-v1.0.0.apk`** melalui link berikut:
   - Link langsung: [Download `Camera-Stamp-v1.0.0.apk`](https://github.com/adrian894399/camera-stamp/releases/download/v1.0.0/Camera-Stamp-v1.0.0.apk)
   - Atau melalui tab **[Releases](https://github.com/adrian894399/camera-stamp/releases)** pada repository GitHub ini.
2. Buka file APK di HP Android (minimal **Android 7.0 / API 24**, mendukung `arm64-v8a`, `armeabi-v7a`, dan `x86_64`).
3. Ketuk **Instal** *(aktifkan izin **Instal dari sumber tidak dikenal / Unknown sources** bila diminta)*.
4. Buka aplikasi **Camera Stamp • by Adrian Akbar Firdaus** langsung dari layar utama HP.

### B. Menjalankan dari Source Code (Pengembangan / Expo Go)
1. Clone repository lalu masuk ke folder proyek:
   ```bash
   git clone https://github.com/adrian894399/camera-stamp.git
   cd camera-stamp
   ```
2. Install dependensi:
   ```bash
   npm install
   ```
3. Jalankan server Expo:
   - **Di HP fisik dengan Expo Go (Wi-Fi yang sama):**
     ```bash
     npx expo start
     ```
   - **Jika HP menggunakan data seluler (`4G/5G`) / beda jaringan:**
     ```bash
     npx expo start --tunnel
     ```
   - **Sebagai Development Build Android (disarankan jika Expo Go membatasi izin galeri Android):**
     ```bash
     npx expo run:android
     ```

> **Catatan Windows PowerShell:** Apabila muncul error *Execution Policy* terkait `npm.ps1` / `npx.ps1`, gunakan `npm.cmd` / `npx.cmd` atau jalankan lewat **Command Prompt (CMD)**.

### C. Panduan Memakai Aplikasi
1. **Memberikan Izin Kamera & Lokasi**
   Saat pertama kali dibuka, tekan **"Berikan Izin Kamera"**, lalu setujui izin kamera dan izin lokasi GPS agar alamat, koordinat, dan cuaca termuat otomatis.
2. **Mengarahkan Kamera & Memantau Kartu Stempel**
   - Gunakan tombol **"Ganti Kamera"** (kiri atas) untuk berpindah antara kamera belakang dan kamera depan.
   - Gunakan tombol **"Refresh Info"** (kanan atas) untuk memperbarui lokasi GPS dan cuaca bila berpindah tempat.
   - Kartu stempel di bawah preview menampilkan jam real-time (berjalan setiap detik), nama lokasi, koordinat, suhu & kondisi cuaca, serta watermark pengembang.
3. **Mengambil Foto**
   Tekan **tombol shutter bulat putih** di bagian bawah. Aplikasi menyegarkan waktu, lokasi, dan cuaca lalu menampilkan layar hasil dengan waktu yang sudah dibekukan (*freeze*).
4. **Menyimpan ke Galeri atau Mengulangi**
   - Tekan **"Ulangi"** untuk membatalkan dan kembali memotret.
   - Tekan **"Simpan ke Galeri"** (berubah menjadi *"Menyimpan..."*) → izinkan akses penyimpanan galeri bila diminta → foto dan kartu stempel digabung menjadi 1 gambar `.jpg` utuh (tanpa tombol *Ulangi* / *Simpan*) dan muncul dialog **"Berhasil — Foto beserta jam, lokasi, dan cuaca tersimpan ke galeri."**.

---

## 4. Hasil Screenshot Aplikasi

Berikut dokumentasi lengkap hasil pengujian langsung APK **`Camera-Stamp-v1.0.0.apk`** di perangkat Android (termasuk file `.jpg` asli hasil penggabungan yang tersimpan di galeri `/sdcard/DCIM/`):

| 1. Splash Screen & Branding Kustom | 2. Layar Permintaan Izin Kamera |
| :---: | :---: |
| <img src="./screenshots/01-splash-screen.png" alt="Splash Screen Camera Stamp" width="250" /> | <img src="./screenshots/02-izin-kamera.png" alt="Layar Izin Kamera" width="250" /> |
| *Splash screen tema gelap (`#0f172a`) dengan ikon kamera dan watermark **Crafted by Adrian Akbar Firdaus (41155050240017)**.* | *Tampilan saat izin kamera belum diberikan beserta tombol **Berikan Izin Kamera** dan watermark pengembang.* |

| 3. Layar Kamera Live & Kartu Stempel | 4. Layar Hasil Foto (Timestamp Beku) |
| :---: | :---: |
| <img src="./screenshots/03-kamera-live-stamp.png" alt="Layar Kamera Live dengan Stempel" width="250" /> | <img src="./screenshots/04-hasil-foto-stamp.png" alt="Layar Hasil Foto Ber-stempel" width="250" /> |
| *Preview kamera penuh dengan tombol **Ganti Kamera**, **Refresh Info**, kartu stempel live + watermark, dan tombol shutter.* | *Layar hasil jepretan *edge-to-edge* dengan waktu beku (`09.30.14`) serta tombol **Ulangi** dan **Simpan ke Galeri**.* |

| 5. Notifikasi Tersimpan ke Galeri | 6. File JPG Asli dari Galeri (`/sdcard/DCIM/`) |
| :---: | :---: |
| <img src="./screenshots/05-tersimpan-galeri.png" alt="Notifikasi Berhasil Simpan ke Galeri" width="250" /> | <img src="./screenshots/06-hasil-jpg-galeri.jpg" alt="File JPG Hasil Penggabungan di Galeri" width="250" /> |
| *Alert konfirmasi **"Berhasil — Foto beserta jam, lokasi, dan cuaca tersimpan ke galeri."** setelah `captureRef` + `saveToLibraryAsync`.* | *File `.jpg` utuh yang ditarik langsung dari galeri Android — foto + kartu stempel + watermark menyatu bersih tanpa tombol UI.* |

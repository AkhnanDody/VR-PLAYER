# VR Browser — HTML/JS jadi aplikasi Android

Browser VR Golda yang lama (HTML + JS), dibungkus jadi aplikasi Android pakai **WebView**.
Tidak perlu ditulis ulang ke Kotlin.

Konsepnya **"magic window"**: layar tetap satu, tidak dibelah dua — persis
seperti kode aslinya. Video 360° diputar di dalam bola (`a-videosphere`),
kamu lihat sekeliling dengan **menyeret layar** (drag), bukan giroskop.

## Kode asli Golda (repo AkhnanDody/VR-PLAYER, commit pertama 30 Nov 2026)

Sudah dimasukkan ke `app/src/main/assets/` — tidak ada yang diubah:

- **`index.html`** — A-Frame 1.5.0 (dari CDN), `vr-mode-ui="enabled: false"`
  (tidak ada tombol masuk mode VR belah layar), kolom URL video + tombol
  Play / Pause / Clear / Paste, timer, progress bar, indikator buffering,
  pesan error, tombol fullscreen.
- **`script.js`** — komponen `custom-touch-controls`: drag untuk melihat
  sekeliling (rotasi dibatasi ±39° di sumbu X dan Y), double-tap = maju 10
  detik; logika player: progress/seek, kontrol otomatis sembunyi setelah
  2 detik, fullscreen, tempel URL dari clipboard.
- **`style.css`** — kontrol transparan gaya iOS, aksen biru (#007aff),
  tombol masuk VR disembunyikan (`.a-enter-vr`).

## Yang perlu diketahui soal kode aslinya

- **Lihat sekeliling pakai drag, bukan giroskop.** Di `script.js` tidak ada
  `deviceorientation` — jadi HP digerakkan tidak mengubah pandangan, yang
  mengubah adalah jari menyeret layar. Kalau mau mode giroskop, bisa
  ditambahkan nanti (placeholder pengetes giroskop sudah dihapus karena
  kodenya tidak memakainya).
- **Rotasi dibatasi ±39°.** Kamu tidak bisa melihat ke belakang — hanya
  jendela pandang di depan. Kalau mau putar penuh 360°, ubah `clamp` di
  `custom-touch-controls` (atau hapus batasnya).
- **Butuh internet.** A-Frame dan Font Awesome dimuat dari CDN, dan videonya
  dari URL — izin `INTERNET` sudah ada di Manifest.
- **URL video harus file video langsung** (mis. link `.mp4`), bukan halaman
  YouTube — dan servernya harus mengizinkan CORS (`crossorigin="anonymous"`).
- **Tombol Paste** memakai `navigator.clipboard.readText()` — di WebView
  Android ini bisa gagal tanpa izin; kalau gagal, tempel manual lewat kolom
  URL tetap jalan.

## Cara pakai

1. **Push ke repo GitHub** (repo `VR-PLAYER` sudah dibuat Golda, branch
   `main`). Proyek Android ini bisa ditaruh di folder `android/` di repo yang
   sama, dengan workflow Actions di `.github/workflows/build-apk.yml`.
2. **GitHub Actions otomatis build APK** — ambil di tab Actions → artifact
   `app-debug`, install di HP. Sama seperti cara build aplikasi Venice dulu.

## Yang sudah disiapkan di WebView (`MainActivity.kt`)

- JavaScript + DOM storage aktif — kode JS-mu jalan apa adanya.
- File lokal di `assets/` boleh saling memanggil (`allowFileAccessFromFileURLs`
  dan `allowUniversalAccessFromFileURLs`) — penting kalau JS-mu memuat gambar
  360 atau file `.js` lokal lewat `fetch`.
- Layar penuh (immersive) + layar tetap nyala selama aplikasi dipakai.
- Rotasi layar tidak me-reload halaman (`configChanges` di Manifest) — penting
  supaya tampilan VR tidak reset saat HP dimiringkan.
- Tombol Back: kembali di riwayat halaman dulu, baru keluar aplikasi.
- Fullscreen dari halaman (mis. video) didukung via `WebChromeClient`.

## Status

- **Kode asli sudah masuk (30 Nov 2026, ~20:25 WIB).** Placeholder
  pengetes giroskop sudah diganti dengan kode asli dari repo VR-PLAYER.
- **Belum dites live / belum di-compile di sini** — tidak ada Android SDK di
  VM ini. Build pertama lewat GitHub Actions, sama seperti aplikasi Venice
  v1.1 dulu (yang build-nya sukses di percobaan kedua).
- Versi Gradle/AGP/Kotlin dan workflow Actions-nya disalin dari proyek
  Venice Seedream Android yang sudah terbukti build.

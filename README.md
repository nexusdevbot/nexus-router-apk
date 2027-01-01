# Nexus Router 0.1.1 Beta

**[Unduh APK (57,5 MB)](https://github.com/nexusdevbot/nexus-router-apk/releases/download/v0.1.1/NexusRouter-0.1.1.apk)**

**9Router jalan langsung di HP Android, tanpa VPS.**

- Satu alamat API untuk banyak provider AI
- Dasbor 9Router lengkap di dalam aplikasi
- Tombol Update 9Router, tanpa pasang ulang APK
- Jika versi baru gagal menyala, otomatis kembali ke versi lama
- Bisa jalan di latar belakang dan menyala lagi setelah HP restart
- Bisa dipakai perangkat lain lewat WiFi, wajib API key
- Tunnel untuk akses dari luar rumah

**Baru di 0.1.1:** kontak pengembang, channel, dan grup Telegram ada di dalam aplikasi. Pengguna 0.1.0 cukup pasang APK ini di atasnya.

**Cara pakai**

1. Pasang APK lalu buka. Server menyala sendiri.
2. Ganti sandi bawaan `123456` di Settings.
3. Tambah provider dan buat API key.
4. Isi base URL di aplikasi AI kamu: `http://127.0.0.1:20128/v1`

**Syarat:** Android 8+, HP 64-bit (ARM64), Android System WebView 111+, dan internet.

**Catatan beta:** Tunnel kadang dilaporkan gagal (`Health check timeout`) walau alamatnya sudah aktif. Jika muncul, tunggu sebentar lalu muat ulang halaman Endpoint. sudah diuji di Android 14 ARM64 di server, belum di HP fisik. Login akun provider asli, Tailscale, dan MITM belum diuji. Sebagian HP bisa menghentikan aplikasi latar belakang, jadi nyalakan **Keep running in background** di halaman CLI Tools.

**Kontak & komunitas**

- Pengembang: [@tokonexus](https://t.me/tokonexus)
- Channel: [@tunelling](https://t.me/tunelling)
- Grup diskusi: [@diskusitunelling](https://t.me/diskusitunelling)

Gunakan akun dan API key resmi. Dengan memasang aplikasi ini, kamu menyetujui [Ketentuan Layanan](https://github.com/nexusdevbot/nexus-router-apk/blob/main/KETENTUAN.md).

Dibuat dengan 9Router (MIT). Bukan produk resmi 9Router.

SHA-256: `c81e88dab43e5cffbbf581a4f48e797012e43fc4b640720bc1e0049a533c3e71`

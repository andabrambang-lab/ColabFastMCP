# Security Policy

Repositori ini menyediakan notebook Google Colab untuk menjalankan **FastMCP Server** (`ColabRootMCP`) dan akses **SSH** opsional melalui Cloudflare Quick Tunnel (`trycloudflare.com`). Karena notebook ini memberikan akses eksekusi tingkat `root` di dalam runtime Colab, harap perhatikan panduan keamanan berikut.

## Peringatan Keamanan Utama

1. **Akses `root` Tanpa Autentikasi Bawaan (FastMCP)**

   * Tool `run_shell`, `read_file`, dan `write_file` di `server.py` berjalan dengan hak akses `root` di dalam sesi Colab dan belum menyertakan autentikasi Bearer token secara default.

   * Siapa pun yang mengetahui URL `https://<subdomain>.trycloudflare.com/mcp` dapat menjalankan perintah di dalam runtime Colab Anda.

2. **Kerahasiaan URL Tunnel & SSH Key**

   * **Jangan pernah** membagikan URL `.trycloudflare.com` ke publik, tangkapan layar (*screenshot*), log, maupun commit ke repositori.

   * **Jangan pernah** melakukan commit *private key* (`id_ed25519`, `id_rsa`, `*.pem`, `*.key`) atau `SSH_PUBLIC_KEY` pribadi Anda ke repositori publik. Gunakan **Colab Secrets** untuk menyimpan nilai sensitif.

3. **Sifat Sementara Runtime Colab**

   * Sesi Google Colab bersifat sementara (*ephemeral*) dan tunduk pada ketentuan layanan Google Colab. Hindari menyimpan kredensial produksi atau data sensitif di dalam runtime Colab.

## Praktik Terbaik bagi Pengguna

* **Hentikan runtime segera setelah selesai** (*Runtime → Disconnect and delete runtime*) agar tunnel dan layanan langsung dimatikan.

* Pastikan output sel dibersihkan (*Clear all outputs*) sebelum menyimpan atau melakukan commit ulang file `.ipynb` ke GitHub.

* Untuk penggunaan di luar eksperimen pribadi, tambahkan autentikasi token pada `FastMCP` sesuai dokumentasi versi `fastmcp` yang terpasang.
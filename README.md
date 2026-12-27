
# Google Colab All-in-One: FastMCP Server (+ Optional SSH)

Notebook ini memudahkan anda menjalankan **FastMCP Server** (`ColabRootMCP`) di atas runtime **GPU T4** Google Colab yang diekspos melalui **Cloudflare Quick Tunnel** (`trycloudflare.com`).

Tersedia dua pilihan notebook:

1. **`Colab_FastMCP.ipynb`** — Khusus FastMCP Server (lebih ringan dan cepat).

2. **`Colab_FastMCP_SSH.ipynb`** — FastMCP Server + akses SSH (`sshd` dengan autentikasi *public key*).

## Fitur Utama

* **Otomatisasi Penuh:** Cek GPU Tesla T4, instalasi dependensi (`fastmcp`, `cloudflared`, dan `openssh-server` untuk versi SSH), pembuatan `server.py`, hingga pembuatan URL tunnel.

* **MCP Tools Siap Pakai:**

  * `run_shell`: Menjalankan perintah bash di runtime Colab (dengan batas waktu 60 detik).

  * `read_file`: Membaca isi file dari filesystem Colab.

  * `write_file`: Membuat atau menulis file di filesystem Colab.

* **Bind Lokal Aman:** Layanan di-bind ke `127.0.0.1` dan hanya diakses melalui tunnel `cloudflared`.

## Cara Penggunaan

### 1. Versi FastMCP Saja (`Colab_FastMCP.ipynb`)

1. Buka `Colab_FastMCP.ipynb` di Google Colab.

2. Pastikan runtime menggunakan **GPU T4** (*Runtime → Change runtime type → T4 GPU*).

3. Klik **Runtime → Run all**.

4. Salin **FastMCP Endpoint** (`https://<subdomain>.trycloudflare.com/mcp`) yang muncul di output sel terakhir untuk dihubungkan ke MCP client kamu.

### 2. Versi FastMCP + SSH (`Colab_FastMCP_SSH.ipynb`)

#### A. Persiapan di Komputer Lokal (Cukup Sekali)

1. **Install `cloudflared` di komputer lokal:**

   * **Windows (PowerShell / CMD):**

     ```
     winget install --id Cloudflare.cloudflared
     
     ```

   * **macOS (Homebrew):**

     ```
     brew install cloudflared
     
     ```

   * **Linux (Debian/Ubuntu):**

     ```
     wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
     sudo dpkg -i cloudflared-linux-amd64.deb
     
     ```

2. **Buat SSH Key (jika belum punya):**
   Jalankan di terminal / PowerShell:

   ```
   ssh-keygen -t ed25519
   
   ```

   *(Tekan **Enter** terus hingga selesai untuk menyimpan di lokasi default).*

3. **Salin *public key* kamu:**

   * **Windows (PowerShell):**

     ```
     type $env:USERPROFILE\.ssh\id_ed25519.pub
     
     ```

   * **macOS / Linux:**

     ```
     cat ~/.ssh/id_ed25519.pub
     
     ```

   Salin seluruh baris outputnya (dimulai dari `ssh-ed25519 ...`).

#### B. Menjalankan di Google Colab

1. Buka `Colab_FastMCP_SSH.ipynb` di Google Colab.

2. Masukkan *public key* yang sudah disalin ke parameter `SSH_PUBLIC_KEY` pada sel **1. Konfigurasi**, **atau** simpan di **Colab Secrets** (ikon kunci di sidebar kiri) dengan nama `SSH_PUBLIC_KEY`.

3. Klik **Runtime → Run all**.

4. Tunggu hingga output sel terakhir menampilkan **FastMCP Endpoint** dan **Perintah SSH**.

#### C. Terhubung via SSH dari Komputer Lokal

Salin dan jalankan perintah SSH yang muncul di output sel terakhir Colab:

```
ssh -o ProxyCommand="cloudflared access ssh --hostname %h" root@<subdomain>.trycloudflare.com

```

Saat pertama kali terhubung, akan muncul pertanyaan `Are you sure you want to continue connecting (yes/no/[fingerprint])?`. Ketik `yes` lalu tekan **Enter**.

> **Tips (Opsional):** Jika menggunakan **VS Code Remote - SSH**, tambahkan baris berikut ke file `~/.ssh/config` di komputer lokal agar lebih mudah:
>
> ```
> Host colab-ssh
>     HostName <subdomain>.trycloudflare.com
>     User root
>     ProxyCommand cloudflared access ssh --hostname %h
> 
> ```
>
> Setelah itu, cukup ganti `HostName` setiap kali sesi Colab baru dimulai, lalu jalankan `ssh colab-ssh`.

## Peringatan Keamanan

> **Penting:** Endpoint FastMCP bawaan **belum dilengkapi autentikasi token** dan memiliki akses eksekusi perintah sebagai `root` di dalam sesi Google Colab.
>
> * **Jangan pernah membagikan** URL `.trycloudflare.com` ke publik, screenshot, atau log yang dapat diakses orang lain.
>
> * Jangan melakukan *commit* *public key* pribadi maupun output sel yang berisi URL tunnel aktif ke repositori publik.
>
> * Jika menggunakan notebook ini di lingkungan sensitif, tambahkan autentikasi Bearer token sesuai dokumentasi versi `fastmcp` yang terpasang.

## Troubleshooting Singkat

* **FastMCP gagal jalan / URL tidak muncul:** Cek log melalui perintah `!cat /content/mcp.log` atau `!cat /content/tunnel.log` di sel baru.

* **SSH gagal tersambung (`cloudflared: command not found`):** Pastikan `cloudflared` sudah terpasang di komputer lokal dan terminal sudah di-restart setelah instalasi.

* **SSH `Permission denied (publickey)`:** Pastikan `SSH_PUBLIC_KEY` yang dimasukkan di Colab cocok dengan *private key* di komputer lokal, lalu cek `/content/ssh_tunnel.log`.

* **Runtime terputus:** Sesi Google Colab gratis memiliki batas waktu *idle* dan kuota penggunaan.

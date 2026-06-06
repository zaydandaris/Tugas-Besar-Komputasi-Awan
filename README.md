# Tugas-Besar-Komputasi-Awan
Kelompok: 6
MataKuliah: Komputasi Awan
Universitas: Telkom

+---------------------------+
                  |     Browser Pengguna      |
                  |   [http://192.168.56.12](http://192.168.56.12)    |
                  +-------------+-------------+
                                |
                                v (HTTP Port 80)
                               
+-----------------------------------+-----------------------------------+
|                                                                       |
|  +-------------------------+             +-------------------------+  |
|  |     Node Frontend       |             |      Node Backend       |  |
|  |    (Nginx Server)       |-----------> |   (Python Flask API)    |  |
|  |     192.168.56.12       |  REST API   |      192.168.56.10      |  |
|  +-------------------------+  (Port 5000) +------------+------------+  |
|                                                        |              |
|                                                        | MySQL        |
|                                                        v (Port 3306)  |
|                                          +-------------+-----------+  |
|                                          |      Node Database      |  |
|                                          |      (MySQL Server)     |  |
|                                          |      192.168.56.11      |  |
|                                          +-------------------------+  |
|                                                                       |
+-------------------------- HOST HOST-ONLY NETWORK --------------------+


| Nama Node | Alamat IP | Sistem Operasi | Peran / Service |
| :--- | :--- | :--- | :--- |
| **database** | `192.168.56.11` | Ubuntu 22.04 LTS | MySQL Server (Port 3306) |
| **backend** | `192.168.56.10` | Ubuntu 22.04 LTS | Python Flask Rest API (Port 5000) |
| **frontend** | `192.168.56.12` | Ubuntu 22.04 LTS | Nginx Web Server (Port 80) |

---

## 📋 Prasyarat Sistem

Sebelum menjalankan proyek ini, pastikan mesin *host* (Laptop/PC) Anda sudah terinstal beberapa perangkat lunak berikut:
1. **VirtualBox** (Versi 6.1 atau 7.x)
2. **Vagrant** (Versi terbaru)
3. Koneksi Internet aktif (diperlukan untuk proses unduh box OS dan instalasi *package* saat provisioning pertama kali)

---

## 📂 Struktur Repositori

```text
.
├── Vagrantfile        # Konfigurasi pembuatan 3 VM & pemicu skrip provisioning
└── playbook.yml       # Resep Ansible untuk otomasi setup database, backend, & frontend
🚀 Langkah Instalasi & Penggunaan
1. Kloning / Siapkan Folder Kerja
Buat direktori baru di komputer Anda, lalu letakkan file Vagrantfile dan playbook.yml ke dalam folder tersebut. Contoh pada Windows:

Bash


mkdir C:\\kasrw
cd C:\\kasrw
2. Nyalakan dan Otomatisasi Infrastruktur (Up)
Buka Terminal/PowerShell di direktori tersebut, lalu jalankan perintah:

Bash


vagrant up
Proses ini secara otomatis akan:

Mengunduh Base Box Ubuntu (ubuntu/jammy64).

Membuat dan mengonfigurasi IP ketiga Virtual Machine.

Menginstal Ansible secara lokal di setiap VM.

Menjalankan playbook.yml untuk mengonfigurasi masing-masing node sesuai perannya.

3. Memeriksa Status VM
Pastikan ketiga mesin telah berjalan dengan normal:

Bash


vagrant status
Output yang diharapkan:

Plaintext


database                  running (virtualbox)
backend                   running (virtualbox)
frontend                  running (virtualbox)
4. Mengakses Aplikasi
Buka web browser di laptop Anda, lalu akses alamat:

Plaintext


[http://192.168.56.12](http://192.168.56.12)
Anda sekarang dapat melakukan pencatatan transaksi masuk dan keluar. Data akan dikirim ke node Backend (192.168.56.10) dan disimpan secara permanen di node Database (192.168.56.11).

🛠️ Manajemen Infrastruktur
Sinkronisasi Perubahan Kode (Provisioning Ulang)
Jika Anda melakukan perubahan atau perbaikan kode pada file playbook.yml di komputer host, Anda tidak perlu mematikan VM. Cukup jalankan perintah ini untuk memperbarui konfigurasi secara instan:

Bash


# Sinkronisasi ke seluruh node
vagrant provision

# Atau sinkronisasi khusus ke node frontend saja
vagrant provision frontend
Mematikan dan Menghapus VM
Untuk menghentikan VM sementara waktu:

Bash


vagrant halt
Untuk menyalakan kembali VM yang dihentikan:

Bash


vagrant up
Untuk menghapus total seluruh VM dan membersihkan sisa konfigurasi:

Bash


vagrant destroy -f
⚠️ Catatan Penting & Troubleshooting (Penyelesaian Masalah)
1. Template Literal JavaScript pada Ansible Copy (${item.prop})
Saat mendistribusikan kode HTML/JS melalui modul copy di Ansible, simbol ${variable} sering kali disalahpahami oleh Ansible sebagai variabel internalnya sendiri.

Solusi Modul: Di dalam skrip Ansible, karakter $ diberi tanda escape backslash (\\$) agar dikirim ke server sebagai teks mentah.

PENTING pada JavaScript: Pastikan kode perulangan tabel data di bagian <script> menggunakan tanda Backtick (`), bukan petik tunggal ('). Jika menggunakan petik tunggal, browser akan menampilkan teks rumusnya secara mentah alih-alih data asli dari database.

2. Tampilan Web Tidak Berubah Setelah Perbaikan
Jika Anda sudah melakukan vagrant provision namun tampilan rekapitulasi data di browser belum berubah, hal ini disebabkan oleh browser caching.

Solusi: Lakukan Hard Refresh dengan menekan tombol Ctrl + F5 secara bersamaan pada browser, atau buka situs menggunakan Mode Penyamaran (Incognito Window).

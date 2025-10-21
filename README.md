# Rangkuman Pertemuan 1: Dasar-Dasar Git dan GitHub

Pada pertemuan pertama ini, kita telah mempelajari konsep dasar *version control system* (VCS) menggunakan Git.

## Perintah Utama yang Dipelajari

Berikut adalah ringkasan singkat dari perintah-perintah yang telah dibahas:

### 1. `git init`
* **Fungsi:** Menginisialisasi sebuah repository Git baru. Perintah ini membuat folder `.git` tersembunyi di dalam direktori proyek Anda, yang digunakan untuk melacak semua riwayat perubahan.

### 2. `git branch`
* **Fungsi:** Digunakan untuk mengelola *branch* (cabang). Branch memungkinkan kita untuk mengerjakan fitur, perbaikan bug, atau eksperimen secara terisolasi tanpa mengganggu kode utama (biasanya branch `main` atau `master`).
* **Contoh:** `git branch nama-fitur-baru` untuk membuat branch baru, dan `git checkout nama-fitur-baru` (atau `git switch nama-fitur-baru`) untuk berpindah ke branch tersebut.

### 3. `git pull`
* **Fungsi:** Menarik (mengambil) perubahan terbaru dari *remote repository* (seperti di GitHub) dan secara otomatis menggabungkannya (*merge*) ke branch lokal Anda yang sedang aktif. Ini penting dilakukan sebelum mulai bekerja untuk memastikan kode Anda adalah yang paling baru.

### 4. `git push`
* **Fungsi:** Mendorong (mengirim) *commit* (perubahan yang sudah disimpan) dari repository lokal Anda ke *remote repository*. Ini adalah cara Anda membagikan hasil pekerjaan Anda kepada rekan satu tim.

### 5. `git merge`
* **Fungsi:** Menggabungkan riwayat perubahan dari satu branch ke branch lainnya. Contoh paling umum adalah setelah selesai mengerjakan sebuah fitur di `branch-fitur`, kita kembali ke branch `main` dan menjalankan `git merge branch-fitur` untuk mengintegrasikan fitur tersebut ke kode utama.
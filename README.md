# Lab7Web

Nama: Dedi Ramadhan  
NIM: 312410171  
Kelas: I241B  
Mata Kuliah: Pemrograman Web 2  

## Implementasi Routing dan Layouting Menggunakan CodeIgniter 4

Project ini dibuat untuk memenuhi tugas Praktikum Pemrograman Web 2 menggunakan framework CodeIgniter 4.  
Fokus pada konsep Routing, Controller, View, dan Layouting (Template).

---

## Lab7Web (1)

### Perbaikan Navigation Bar
Navigation bar diperbaiki agar sesuai dengan routing pada Routes.php.

Perbaikan:
- Menggunakan base_url()
- Menyesuaikan URL dengan routing

Daftar menu:
- / → Home  
- /about → About  
- /contact → Contact  
- /faqs → FAQ  
- /page/tos → Terms of Service  

---

### Routing (Routes.php)

Konfigurasi routing:
- / → Page::home  
- /about → Page::about  
- /contact → Page::contact  
- /faqs → Page::faqs  
- /page/tos → Page::tos  

Fungsi:
- Menentukan halaman berdasarkan URL  
- Menghindari error 404  

---

### Controller (Page.php)

Fungsi controller:
- Menerima request  
- Mengirim data ke view  
- Mengatur tampilan  

Data yang dikirim:
- title  
- content  

---

### Layouting (Template)

File:
- template/header.php
- template/footer.php

Digunakan dengan:
$this->include('template/header');
$this->include('template/footer');

Tujuan:
- Menghindari pengulangan kode  
- Konsisten tampilan  
- Mudah dikelola  

---

### Styling

Lokasi: folder public/

Fungsi:
- Mengatur warna  
- Membuat card  
- Mengatur layout  
- Merapikan tampilan  

---

### Struktur Project

- Controllers → logika aplikasi  
- Views → tampilan  
- Template → header & footer  
- Public → CSS  

---

### Hasil

- Navbar berfungsi dengan baik  
- Tidak ada error 404  
- Layout konsisten  
- Menggunakan template  

---

## Lab7Web (2)

### 1. Database dan Tabel

Database: lab_ci4

Tabel: artikel

Field:
- id (primary key, auto increment)
- judul
- isi
- status
- slug

Tujuan: menyimpan data artikel untuk CRUD.

---

### 2. Konfigurasi Database

File: .env

Konfigurasi:
- hostname  
- database  
- username  
- password  

Fungsi: menghubungkan aplikasi dengan MySQL.

---

### 3. Model

Nama: ArtikelModel

Konfigurasi:
protected $table = 'artikel';
protected $allowedFields = ['judul', 'isi', 'status', 'slug'];

Fungsi:
- Ambil data  
- Simpan data  
- Update data  
- Hapus data  

---

### 4. Controller

Nama: Artikel

Method:
- index() → tampilkan semua data  
- view($slug) → detail artikel  
- admin_index() → halaman admin  
- add() → tambah data  
- edit($id) → edit data  
- delete($id) → hapus data  

---

### 5. View

File:
- index.php → daftar artikel  
- detail.php → detail artikel  
- admin_index.php → tabel admin  

Fitur:
- Tampilkan data  
- Tombol edit  
- Tombol delete  

---

### Hasil

- CRUD berjalan  
- Data tersimpan di database  
- Admin bisa kelola data  
- Tampilan rapi  

---

## Sesi Foto Website
<img width="1920" height="1074" alt="IMG_20260408_105717_044_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/25e355a7-8d49-4230-8b56-be606f793f52" />
<img width="1594" height="1062" alt="IMG_20260408_105707_452_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/8cafe136-5c73-4af7-bc7c-30011e7654fa" />
<img width="1602" height="1072" alt="IMG_20260408_105659_373_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/abb74e30-df1e-4905-a240-05e368910d3a" />
<img width="1604" height="1076" alt="IMG_20260408_105650_121_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/8bbae206-2b35-4909-8532-c30f07d3750b" />
<img width="1604" height="1084" alt="IMG_20260408_105642_981_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/cb227406-7163-4d55-a630-2aa5e741a42f" />
<img width="1594" height="1086" alt="IMG_20260408_105632_899_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/c1e8cac1-4dc6-439c-bfa0-f749840c1eb9" />
<img width="1920" height="1080" alt="IMG_20260408_105622_272_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/b12a4d9f-f1de-4656-8961-67ad150ace09" />
<img width="1920" height="1082" alt="IMG_20260408_105612_093_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/d7beb1f7-c8a0-4a8b-aae3-85056c02e6e1" />
<img width="1920" height="1084" alt="IMG_20260408_105559_303_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/65401d6a-4189-4d50-8c73-8c64235b25dc" />
<img width="1920" height="1088" alt="IMG_20260408_105546_418_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/c55f0248-f2c5-4e09-83d4-547125755f2f" />
<img width="1920" height="1084" alt="IMG_20260408_105534_176_transfer_2026-04-08_110226" src="https://github.com/user-attachments/assets/bee0ce0a-e8e6-456a-bdf4-66667f5a3591" />


# 🏥 TES PEGAWAI — RSI GARAM KALIANGET 2026

---

## 📋 Petunjuk Umum

| Item | Keterangan |
|---|---|
| Bahasa | **PHP** (untuk soal PHP) |
| Database | **MySQL** — struktur sudah disediakan |
| Durasi | **45 menit** |
| Pengumpulan | Folder bernama `[Nama Anda]/` berisi file PHP & SQL Compressed |
| Browsing | **Boleh** — kecuali AI (apabila ketahuan, nilai dianggap 0) |
| Nama file | `soal1.php`, `soal2.php`, `soal3.php`, `soal4.sql`, dst. |

---

## 🗄️ Dataset MySQL — `rsigk_test`

Gunakan database bernama **`rsigk_test`**. Jalankan script berikut sebelum mengerjakan soal SQL.

```sql
CREATE DATABASE IF NOT EXISTS rsigk_test;
USE rsigk_test;

-- Tabel Poliklinik
CREATE TABLE poliklinik (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL
);

INSERT INTO poliklinik (nama) VALUES
('Poli Umum'),
('Poli Anak'),
('Poli Jantung'),
('Poli Bedah'),
('Poli Gigi');

-- Tabel Dokter
CREATE TABLE dokter (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    spesialisasi VARCHAR(100) NOT NULL,
    poliklinik_id INT NOT NULL,
    FOREIGN KEY (poliklinik_id) REFERENCES poliklinik(id)
);

INSERT INTO dokter (nama, spesialisasi, poliklinik_id) VALUES
('dr. Ahmad Fauzi', 'Dokter Umum', 1),
('dr. Siti Rahayu', 'Dokter Umum', 1),
('dr. Budi Santoso, Sp.A', 'Spesialis Anak', 2),
('dr. Dewi Lestari, Sp.JP', 'Spesialis Jantung', 3),
('dr. Eko Prasetyo, Sp.B', 'Spesialis Bedah', 4),
('drg. Fina Amelia', 'Dokter Gigi', 5);

-- Tabel Pasien
CREATE TABLE pasien (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    tanggal_lahir DATE NOT NULL,
    jenis_kelamin ENUM('L', 'P') NOT NULL,
    alamat TEXT,
    no_bpjs VARCHAR(20)
);

INSERT INTO pasien (nama, tanggal_lahir, jenis_kelamin, alamat, no_bpjs) VALUES
('Andi Kurniawan', '1985-03-12', 'L', 'Jl. Mawar No.5, Pamekasan', '0001234567890'),
('Budi Hartono', '1990-07-25', 'L', 'Jl. Melati No.3, Pamekasan', NULL),
('Citra Wulandari', '2001-11-08', 'P', 'Jl. Kenanga No.12, Pamekasan', '0009876543210'),
('Dian Permata', '1978-02-14', 'P', 'Jl. Dahlia No.7, Pamekasan', '0001122334455'),
('Eko Setiawan', '2015-06-30', 'L', 'Jl. Anggrek No.1, Pamekasan', NULL),
('Fitri Handayani', '1995-09-05', 'P', 'Jl. Flamboyan No.9, Pamekasan', '0005566778899'),
('Gunawan Putra', '1960-12-20', 'L', 'Jl. Cempaka No.4, Pamekasan', '0003344556677');

-- Tabel Kunjungan
CREATE TABLE kunjungan (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pasien_id INT NOT NULL,
    dokter_id INT NOT NULL,
    tanggal_kunjungan DATE NOT NULL,
    diagnosis TEXT,
    biaya INT NOT NULL,
    status ENUM('Menunggu', 'Dalam Proses', 'Selesai') DEFAULT 'Menunggu',
    FOREIGN KEY (pasien_id) REFERENCES pasien(id),
    FOREIGN KEY (dokter_id) REFERENCES dokter(id)
);

INSERT INTO kunjungan (pasien_id, dokter_id, tanggal_kunjungan, diagnosis, biaya, status) VALUES
(1, 1, CURDATE(), 'ISPA', 75000, 'Dalam Proses'),
(2, 4, CURDATE(), 'Hipertensi', 250000, 'Menunggu'),
(3, 2, CURDATE(), 'Demam Tifoid', 85000, 'Selesai'),
(4, 3, DATE_SUB(CURDATE(), INTERVAL 3 DAY), 'Bronkitis Anak', 150000, 'Selesai'),
(5, 5, DATE_SUB(CURDATE(), INTERVAL 5 DAY), 'Appendisitis', 5500000, 'Selesai'),
(6, 6, DATE_SUB(CURDATE(), INTERVAL 7 DAY), 'Karies Gigi', 350000, 'Selesai'),
(7, 4, DATE_SUB(CURDATE(), INTERVAL 10 DAY), 'Penyakit Jantung Koroner', 750000, 'Selesai'),
(1, 3, DATE_SUB(CURDATE(), INTERVAL 2 DAY), 'Flu Musiman', 90000, 'Selesai'),
(2, 1, DATE_SUB(CURDATE(), INTERVAL 1 DAY), 'Gastritis', 80000, 'Selesai'),
(3, 5, DATE_SUB(CURDATE(), INTERVAL 8 DAY), 'Hernia', 4800000, 'Selesai');
```

---

## 📝 Soal PHP

### **Soal 1 — Manipulasi Array: `filterNoAntrian()` (15 poin)**

Rumah sakit menghasilkan daftar nomor antrian yang mengandung duplikat akibat sistem error.
Buat fungsi PHP bernama `filterNoAntrian()` yang menerima array angka, kemudian:

1. Menghapus nomor antrian **duplikat**
2. Mengambil hanya nomor antrian **ganjil** (nomor ganjil dilayani di loket prioritas)
3. Mengurutkan hasil secara **descending** (nomor terbesar dilayani terakhir)
4. Mengembalikan array hasil

**Contoh Input:**
```php
$antrian = [4, 7, 2, 7, 9, 9, 11, 4, 3, 11];
```

**Output yang diharapkan:**
```
[11, 9, 7, 3]
```

---

### **Soal 2 — Validasi String: `isValidNoBPJS()` (10 poin)**

Nomor BPJS yang valid harus memenuhi syarat berikut:
- Terdiri dari tepat **13 digit angka**
- Tidak boleh mengandung huruf atau karakter lain
- Tidak boleh semua angkanya sama (contoh: `1111111111111` tidak valid)

Buat fungsi PHP bernama `isValidNoBPJS()` yang mengembalikan `true` jika valid, `false` jika tidak.

**Contoh:**
```php
isValidNoBPJS("0001234567890") // true
isValidNoBPJS("12345")         // false — kurang dari 13 digit
isValidNoBPJS("123ABC456789X") // false — ada huruf
isValidNoBPJS("1111111111111") // false — semua digit sama
```

---

### **Soal 3 — PHP + MySQL: Tampilkan Data Kunjungan Hari Ini (20 poin)**

Buat file PHP bernama `soal3.php` yang:

1. **Koneksi** ke database `rsigk_test` menggunakan `PDO` atau `mysqli`
2. **Query** semua kunjungan pasien hari ini (gunakan `CURDATE()`)
3. **Tampilkan** hasil dalam tabel HTML dengan kolom:
   - No. Antrian (gunakan `ROW_NUMBER` atau nomor urut dari PHP)
   - Nama Pasien
   - Nama Dokter
   - Poliklinik
   - Diagnosis
   - Status

4. Jika tidak ada kunjungan hari ini, tampilkan pesan: *"Tidak ada kunjungan hari ini."*

**Nilai tambah:** Tampilkan tabel dengan styling CSS sederhana (border, warna header).

---

## 📊 Soal SQL

### **Soal 4 — JOIN Dasar (10 poin)**

Tampilkan daftar semua kunjungan dengan kolom:
- Nama Pasien
- Nama Dokter
- Nama Poliklinik
- Tanggal Kunjungan
- Status

Urutkan berdasarkan **tanggal kunjungan terbaru**.

---

### **Soal 5 — Agregasi (10 poin)**

Tampilkan statistik kunjungan per poliklinik dengan kolom:
- Nama Poliklinik
- Jumlah Kunjungan
- Total Biaya (format rupiah tidak perlu, cukup angka)
- Rata-rata Biaya

Urutkan dari jumlah kunjungan **terbanyak**.

---

### **Soal 6 — JOIN + Kondisi (15 poin)**

Tampilkan kunjungan yang memenuhi **semua** kondisi berikut:
- Biaya kunjungan **di atas Rp 200.000**
- Status kunjungan adalah **'Selesai'**
- Pasien **memiliki nomor BPJS** (tidak NULL)

Tampilkan kolom: `nama_pasien`, `nama_dokter`, `poliklinik`, `diagnosis`, `biaya`, `no_bpjs`.

---

### **Soal 7 — UPDATE (5 poin)**

Sistem membutuhkan pembaruan status otomatis.  
Ubah status kunjungan menjadi **'Selesai'** untuk semua kunjungan yang:
- Tanggal kunjungannya **lebih dari 3 hari yang lalu**
- Status saat ini **bukan 'Selesai'**

---

### **Soal 8 — Subquery (15 poin)**

Tampilkan data dokter yang total **pendapatan dari biaya kunjungan pasiennya** melebihi **rata-rata pendapatan seluruh dokter**.

Tampilkan kolom: `nama_dokter`, `poliklinik`, `jumlah_pasien`, `total_pendapatan`.

Urutkan dari `total_pendapatan` tertinggi.

---

---

## 🗓️ Struktur Pengumpulan

```
[Nama Peserta]/
├── soal1.php
├── soal2.php
├── soal3.php
├── soal4.sql
├── soal5.sql
├── soal6.sql
├── soal7.sql
└── soal8.sql
```

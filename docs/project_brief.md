# Project Brief: Warehouse Picking & Slotting Analytics

> Studi kasus portfolio dengan dataset publik; persona bersifat simulasi dan tidak berafiliasi dengan perusahaan pemilik data.

- **Peran:** Data Analyst — Rizal Julian Faisal
- **Pengguna Utama:** Warehouse Manager
- **Pengguna Pendukung:** Supervisor Picking, Inventory Planner
- **Tools Inti:** PostgreSQL + DBeaver, Python, Microsoft Excel, Power BI Desktop (PBIP), Git & GitHub

---

## 1. Latar Belakang & Masalah Bisnis
**Problem Statement:**
Manajer gudang ingin mengetahui produk, lokasi rak, dan wave mana yang paling membebani aktivitas picking, serta apakah penempatan produk saat ini membuat operator berjalan lebih jauh dari yang diperlukan.

**Tujuan Project:**
Menemukan titik penumpukan beban picking dan menyusun rekomendasi penempatan produk (slotting) berbasis data yang realistis untuk diuji coba di gudang.

---

## 2. Alur Proses Gudang
Alur operasional utama yang dianalisis:

`Order masuk → WMS membentuk wave → Picking → Staging → Kirim`

![Diagram Alur Warehouse Picking](images/workflow-picking.jpeg)

---

## 3. Pertanyaan Bisnis, KPI, dan Keputusan Terkait

| Kode | Pertanyaan Bisnis | KPI & Cara Hitung | Keputusan Bisnis yang Didukung |
| :--- | :--- | :--- | :--- |
| **P1** | Bagaimana pola order (per bulan & hari, SKU dan unit per order)? | Jumlah order unik; total unit; total unit ÷ order; rata-rata Reference unik per order | Merencanakan kapasitas picking pada hari/bulan dengan order tertinggi (berdasarkan tanggal order dibuat) |
| **P2** | Produk mana yang paling sering diambil, dan seberapa terkonsentrasi permintaannya? | Kelas ABC dari kumulatif baris order per Reference (A: ≤80%, B: 80–95%, C: >95%); unit dilaporkan terpisah | Menentukan prioritas produk yang perlu ditempatkan dekat titik I/O |
| **P3** | Seberapa merata beban antar wave dan operator? | Unit, Reference unik, dan lokasi unik per wave; porsi beban operator (unit operator ÷ total unit) | Menyeimbangkan pembagian wave dan beban kerja (deskriptif, bukan penilaian kinerja) |
| **P4** | Lorong dan level rak mana yang menjadi hotspot? | Total unit pick per lorong dan per level rak | Menilai konsentrasi pick per lorong dan mengevaluasi level ambil |
| **P5** | Apakah produk kelas A berada dekat titik keluar-masuk (I/O)? | Jarak proxy ke I/O per kelas ABC: `\|x − x_IO\| + \|y − y_IO\|` | Menilai efisiensi tata letak produk saat ini |
| **P6** | Mengapa total unit order (228.195) berbeda dengan unit picking (215.192)? | Selisih rekonsiliasi: unit order − unit picking | Memvalidasi akurasi data sebelum rekomendasi diambil |
| **P7** | Berapa perkiraan pengurangan jarak jika produk kelas A didekatkan ke I/O? | Perubahan total jarak proxy sebelum vs sesudah simulasi tukar lokasi (A jauh ↔ C dekat) | Memutuskan kelayakan uji coba relokasi (pilot slotting) |

### Definisi yang Dipakai
- **Unit analisis produk:** Reference (model). Size belum dipakai karena formatnya berbeda antara data order dan picking; ditinjau lagi pada Fase 2.
- **Frekuensi pick:** jumlah baris order per Reference. **Volume:** jumlah unit. Aturan untuk baris duplikat diputuskan pada Fase 2.
- **Batas ABC:** 80/15/5, batas yang umum dipakai. Pada Fase 2 dibandingkan dengan klasifikasi ABC di `Product.csv` (menurut audit publik sudah tersedia). Artikel dataset memakai 20/30/50 untuk skenario Class-Based.

---

## 4. Ringkasan Data
- **Dataset:** *Order Picking Dataset — Footwear Warehouse* (gudang produsen sepatu boot di Kanada)
- **Sumber & Lisensi:** [Mendeley Data](https://data.mendeley.com/datasets/pf2w725pw3/1) — Furlan de Assis (2024), DOI `10.17632/pf2w725pw3.1` (CC BY 4.0)
- **Cakupan Waktu:** Januari – Oktober 2023 (±9,5 bulan)
- **Tabel Utama** *(angka awal dari audit publik, akan diverifikasi ulang pada Fase 2)*:
  - `Customer_Order.csv` — 122.370 baris; 32.634 order; 228.195 unit
  - `Picking_Wave.csv` — 215.192 baris catatan picking
  - `Product.csv` — ±208 produk
  - `Storage_Location.csv` — ±2.292 lokasi rak beserta koordinat
- **File Pendukung:** Titik navigasi, 4 skenario penyimpanan simulasi, dan layout gudang (PDF/SVG/DWG)

---

## 5. Ruang Lingkup & Batasan
**Yang tidak dibahas (Out of Scope):**
- Biaya operasional gudang maupun biaya pemindahan rak.
- Produktivitas per jam (unit/jam), tingkat kesalahan (error rate), dan perankingan kinerja operator.
- Pola musiman tahunan karena data hanya mencakup sekitar 9,5 bulan.

**Keterbatasan data yang wajib diperhatikan:**
- Hanya berasal dari satu gudang sehingga hasilnya tidak bisa digeneralisasi ke semua gudang.
- Tidak memuat durasi picking maupun error rate.
- File skenario *Random, Class-Based, Dedicated,* dan *Hybrid* merupakan simulasi penempatan, bukan stok riil.
- Data telah dianonimkan dan sebagian diacak, serta data wave disusun dari data order — diperlakukan sebagai data realistis dari WMS, bukan rekaman operasional persis.
- Jarak hanya estimasi grid (mengabaikan rak dan rute nyata), dan koordinat titik I/O adalah asumsi yang ditentukan dari layout.

---

## 6. Target Output Akhir
1. Repository GitHub terstruktur dan dapat dijalankan ulang (`warehouse-picking-analytics`).
2. Dashboard Power BI 4 halaman (+1 catatan kualitas data) dalam format PBIP.
3. Laporan insight 2 halaman berbahasa bisnis untuk manajer.
4. Video presentasi singkat 2–3 menit (masalah → temuan → rekomendasi).

---

## 7. Istilah Inti (Glosarium Singkat)
- **SKU:** Kode unik untuk setiap jenis dan varian produk. Di project ini, analisis dilakukan pada level Reference (model produk).
- **Picking:** Proses pengambilan barang dari rak sesuai pesanan.
- **Wave:** Kelompok beberapa pesanan yang dijadwalkan untuk diambil bersama.
- **Slotting:** Pengaturan penempatan produk di lokasi rak agar pengambilan efisien.
- **Replenishment:** Pengisian ulang stok dari area simpan ke area pengambilan.
- **I/O Point:** Titik keluar-masuk barang sebagai acuan jarak tempuh di gudang.
- **Analisis ABC:** Pengelompokan produk berdasarkan tingkat kontribusi frekuensi pengambilan (A paling sering, C paling jarang).
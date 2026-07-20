# 📊 Bank Transaction Monitoring & Analytics System (BTMAS)

Sebuah aplikasi web internal (Dashboard) komprehensif yang dirancang untuk memantau, menganalisis, dan melaporkan lalu lintas transaksi perbankan. Sistem ini mengubah data mentah transaksi menjadi wawasan bisnis yang mudah dibaca melalui visualisasi grafik, metrik KPI, dan tabel interaktif.

## ✨ Fitur Utama

* **📈 KPI Summary Dashboard:** Memantau metrik utama secara instan (Total Transaksi, Total Nominal, Total Fee, dan Success Rate).
* **📊 Visualisasi Data Dinamis:** 
  * Tren Harian & Bulanan (Line Chart)
  * Proporsi Nominal (Donut Chart dengan persentase otomatis)
  * Top Produk, Channel, dan Cabang (Bar Chart)
* **🔍 Filter & Pencarian Lanjutan:** Menyaring data berdasarkan rentang tanggal, cabang, jenis produk, kategori, dan status transaksi (Sukses/Gagal).
* **📑 Manajemen Data Transaksi:** Tabel buku besar interaktif dengan fitur *pagination*, pencarian teks bebas, dan pengurutan data (*sorting*).
* **📥 Sistem Pelaporan (Export):**
  * **Excel (.xlsx):** Ekspor data mentah menggunakan `exceljs` lengkap dengan pemformatan angka (*currency*) dan warna.
  * **CSV (.csv):** Ekspor ringan untuk pengolahan data besar (*big data*) menggunakan `json2csv`.
  * **PDF (.pdf):** Pembuatan laporan resmi ringkasan transaksi (berisi KPI dan Top 5 Data) menggunakan `pdfkit`.

## 🛠️ Tech Stack

**Frontend:**
* [React.js](https://reactjs.org/) - Library UI utama.
* [React Router](https://reactrouter.com/) - Navigasi halaman (SPA).
* [ECharts (echarts-for-react)](https://echarts.apache.org/) - Library visualisasi grafik yang interaktif.
* [Axios](https://axios-http.com/) - HTTP Client untuk komunikasi API.

**Backend:**
* [Node.js](https://nodejs.org/) & [Express.js](https://expressjs.com/) - Server dan framework API.
* [Sequelize](https://sequelize.org/) - ORM (Object-Relational Mapping) untuk manajemen database SQL.
* [ExcelJS](https://github.com/exceljs/exceljs) - Generator file Microsoft Excel.
* [PDFKit](https://pdfkit.org/) - Generator dokumen PDF.

## 🚀 Cara Instalasi & Menjalankan Proyek

Pastikan Anda sudah menginstal **Node.js** dan memiliki server Database yang berjalan di lokal Anda.


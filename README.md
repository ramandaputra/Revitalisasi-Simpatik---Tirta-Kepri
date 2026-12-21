# SIMPATIK V3.0 — Management Information System for Performance Monitoring & Analysis

A web-based management information system developed for **PERUMDA Air Minum Tirta Kepri**. SIMPATIK V2.0 modernizes the legacy application into Laravel 13 while maintaining compatibility with existing operational data and legacy application endpoints.

The system integrates executive dashboards, SCADA telemetry, performance evaluation, technical operations, financial monitoring, WebGIS, and field work order management.

## 1. Problem Solved

The previous SIMPATIK application was built using native PHP. As operational requirements grew, maintaining the application, integrating data sources, and expanding its functionality became increasingly challenging.

SIMPATIK V2.0 addresses these challenges through:

- **Application Modernization:** Migrates the legacy PHP application to Laravel 13 while retaining important legacy functionality.
- **Executive Dashboard:** Provides an overview of company performance, operational conditions, and production data.
- **SCADA Monitoring:** Displays pump conditions, water production, and pressure logger telemetry from water treatment facilities.
- **Performance Evaluation:** Centralizes 18 performance indicators across Finance, Service, Operations, and Human Resources.
- **WebGIS Distribution Network:** Displays customer locations, service zones, distribution infrastructure, and monitoring points on an interactive map.
- **Technical Operations:** Supports production monitoring, distribution monitoring, DMA evaluation, meter maintenance, water quality testing, and water loss analysis.
- **Financial Monitoring:** Provides cash flow, collection efficiency, DRD posting, billing corrections, and arrears monitoring.
- **Field Work Management:** Manages SPKA work orders, field findings, leakage reports, and repair documentation.
- **Legacy Compatibility:** Preserves selected legacy PHP URLs and AJAX endpoints to support existing workflows.
- **Role-Based Access:** Separates access between Admin and Operator users.

## 2. How to Run

### Prerequisites

- PHP 8.3 or later
- Composer
- MySQL
- Node.js and NPM
- Laravel 13
- Access to the required operational and IoT databases.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/ramandaputra/Revitalisasi-Simpatik---Tirta-Kepri.git
cd Revitalisasi-Simpatik---Tirta-Kepri
```

**2. Install dependencies**

```bash
composer install
npm install
```

**3. Prepare the environment file**

```bash
cp .env.example .env
php artisan key:generate
```

On Windows Command Prompt:

```cmd
copy .env.example .env
```

**4. Configure the application environment**

Configure the required application settings and database connections locally through the environment file.

The application requires access to its operational database and IoT telemetry database. Obtain the appropriate configuration from the authorized system administrator.

> Database credentials, internal server addresses, and environment-specific configuration are intentionally excluded from this documentation.

**5. Prepare the database**

Ensure that the required databases, tables, and supporting data are available before running the application.

The repository includes `kepri_kinerja.sql` as a database reference or import source.

Review the database structure, existing records, and application migrations before applying any changes.

Do not import or overwrite an existing operational database without an authorized backup and verification process.

**6. Build frontend assets**

```bash
npm run build
```

For frontend development:

```bash
npm run dev
```

**7. Start the application**

```bash
php artisan serve
```

Open the application at:

```text
http://localhost:8000
```

### Running with Laragon

1. Place the project inside the Laragon `www` directory.
2. Configure the local virtual host to point to the project's `public/` directory.
3. Configure the application environment locally.
4. Ensure the required database services are available.
5. Start Apache and MySQL.
6. Open the local application domain configured in Laragon.

### Main Application Routes

| Route | Description |
|---|---|
| `/` | Executive dashboard and SCADA monitoring |
| `/login` | User authentication |
| `/logout` | User logout |
| `/gis` | Distribution network WebGIS |
| `/kinerja` | Performance indicator management |
| `/kinerja/indikator/{id}` | Performance indicator details |
| `/teknik/produksi` | Water production monitoring |
| `/teknik/distribusi` | Main distribution monitoring |
| `/teknik/dma` | District Meter Area monitoring |
| `/teknik/perawatan-meter` | Meter maintenance and replacement |
| `/teknik/kualitas-air` | Water quality monitoring |
| `/teknik/kehilangan-air` | Non-Revenue Water analysis |
| `/keuangan/arus-kas` | Cash flow monitoring |
| `/keuangan/efisiensi-penagihan` | Collection efficiency |
| `/keuangan/drd-posting` | Billing posting records |
| `/keuangan/perbaikan-rekening` | Billing correction management |
| `/keuangan/tunggakan` | Customer arrears monitoring |
| `/spka` | Field work order management |

## 3. Example Output

### Executive Dashboard & SCADA Monitoring

The dashboard presents operational information from water treatment facilities and supporting telemetry systems.

Example display:

```text
SIMPATIK V2.0
EXECUTIVE DASHBOARD

Water Treatment Facilities:
- Sei Pulai
- Sei Gesek
- Sei Jago
- Kolong Enam

Monitoring:
- Pump Status
- Monthly Water Production (m³)
- Pressure Logger (bar)
- Performance Indicators
- Water Quality Test Results
- SPKA Field Work Tickets
```

The dashboard displays pump monitoring information with automatic refresh based on the configured interval.

### Performance Evaluation

The performance module organizes 18 indicators into four main aspects.

| Aspect | Example Indicators |
|---|---|
| Finance | ROE, Operating Ratio, Cash Ratio, Collection Efficiency, Solvency |
| Service | Service Coverage, Customer Growth, Complaint Resolution, Water Quality, Water Consumption |
| Operations | Production Efficiency, NRW, Operating Hours, Water Pressure, Meter Replacement |
| Human Resources | Number of Employees, Training Employee Ratio, Training Cost Ratio |

Example indicator record:

```text
Indicator  : Water Loss / NRW
Aspect     : Operations
Target     : Configured Performance Target
Realization: Recorded Operational Value
Evaluation : Historical Performance Trend
```

### WebGIS Distribution Network

The GIS module provides an interactive map for viewing customer and operational locations.

Example capabilities:

```text
WebGIS Monitoring

- Customer Search by Connection Number (nosamb)
- Customer Search by Name
- Service Zone Filtering
- Customer Location Markers
- Sensor Location Markers
- Water Treatment Facility Markers
- DMA Information
```

### Technical Operations

The technical module supports monitoring and recording of operational activities.

Example modules:

```text
Technical Operations

1. Water Production
   - Production Target
   - Actual Production

2. Main Distribution Network
   - HDPE
   - RPD
   - PCM
   - WK

3. District Meter Area
   - DMA Monitoring
   - Leakage Evaluation
   - NRW Analysis

4. Meter Maintenance
   - Replacement Targets
   - Actual Meter Replacement

5. Water Quality
   - Color
   - Turbidity
   - TDS
   - pH
   - Residual Chlorine
```

### Financial Monitoring

The financial module provides operational financial information, including:

- Cash flow and cash ratio.
- Collection efficiency.
- DRD posting.
- Billing corrections.
- Customer arrears.
- Disconnection due to arrears.

### SPKA Field Work Management

The SPKA module records field work orders and operational findings.

Example ticket:

```text
SPKA FIELD WORK ORDER

Ticket       : SPKA-0001
Finding      : Distribution Pipe Leakage
Location     : Operational Service Area
Status       : In Progress

Documentation:
- Initial Finding Photo
- Repair Documentation
- Work Status
```

Available work statuses:

- Completed
- In Progress
- Not Yet Followed Up

## 4. Technical Decisions

### Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8.3+ | Backend programming language |
| Laravel 13 | Web application framework |
| MySQL | Relational database |
| Eloquent ORM | Database interaction |
| Spatie Laravel Permission | Role and permission management |
| Blade | Server-side page rendering |
| JavaScript | Client-side interactions |
| Chart.js | Interactive performance charts |
| Leaflet | WebGIS mapping |
| Esri / OpenStreetMap | Map tile and geographic data sources |

### Architecture and Implementation

**1. Legacy PHP to Laravel Migration**

The application is migrated from native PHP into Laravel 13 to provide a more structured application architecture.

The `legacy_backup/` directory preserves the original PHP application, while `legacy_pages/` and compatibility routes support selected legacy workflows.

**2. Dual Database Integration**

SIMPATIK separates its data sources into two main categories:

- Operational and performance data.
- IoT telemetry and SCADA data.

This separation allows the application to retrieve operational performance information and IoT monitoring data from their respective database connections.

**3. Legacy Authentication Compatibility**

The authentication module supports NIK-based login and compatibility with legacy MD5 password hashes, with Bcrypt handling for modern password storage.

Password migration and verification must be handled carefully to avoid weakening authentication security.

**4. Role-Based Access Control**

The application separates user permissions:

- **Admin (Level 1):** Administrative access and management.
- **Operator (Level 2):** Operational data entry and assigned activities.

**5. Executive Dashboard**

The dashboard combines operational metrics, production information, SCADA telemetry, and performance summaries into a centralized interface.

**6. Performance Indicator Management**

The system organizes 18 indicators into four aspects:

- Finance
- Service
- Operations
- Human Resources

Historical indicator information can be presented through detail pages and trend charts.

**7. WebGIS Integration**

Leaflet is used to display geographic information, customer locations, service zones, sensors, and operational facilities.

**8. Legacy Endpoint Compatibility**

Selected legacy PHP paths and AJAX endpoints are retained as aliases or controller-backed routes. This reduces disruption for workflows that still depend on older application URLs.

## 5. Limitations

- The application depends on the availability and consistency of its operational and IoT databases.
- SCADA monitoring accuracy depends on sensor availability, data transmission, and the underlying IoT infrastructure.
- Real-time monitoring intervals depend on the configured refresh mechanism and backend response time.
- WebGIS accuracy depends on the quality of customer coordinates and geographic reference data.
- Legacy password compatibility requires careful security review and a migration strategy.
- Legacy route aliases provide transitional compatibility but should not replace a long-term API standard.
- Performance indicators require accurate and regularly updated source data.
- Production deployment requires database backups, monitoring, access control reviews, and secure environment configuration.
- Map services and external tile providers may have usage limits or availability constraints.

## 6. Next Issues

The following improvements are reasonable next development priorities:

- [ ] **SCADA Data Reliability:** Improve telemetry validation, connection monitoring, missing-data detection, and historical sensor data management.
- [ ] **Performance Reporting:** Add automated periodic reports, downloadable Excel/PDF exports, and comparisons between performance targets and actual results.
- [ ] **Legacy Modernization:** Gradually replace legacy endpoint aliases with standardized APIs, improve automated testing, and strengthen authentication migration.

---

# SIMPATIK V2.0 — Sistem Informasi Manajemen Pemantauan & Analisis Kinerja

Aplikasi sistem informasi manajemen berbasis web yang dikembangkan untuk **PERUMDA Air Minum Tirta Kepri**. SIMPATIK V2.0 memodernisasi aplikasi lama menjadi Laravel 13 dengan tetap mempertahankan kompatibilitas terhadap data operasional dan sejumlah endpoint aplikasi sebelumnya.

Sistem ini mengintegrasikan dashboard eksekutif, telemetri SCADA, evaluasi kinerja, operasional teknik, pemantauan keuangan, WebGIS, dan manajemen pekerjaan lapangan.

## 1. Masalah yang Diselesaikan

Aplikasi SIMPATIK sebelumnya dibangun menggunakan PHP native. Seiring bertambahnya kebutuhan operasional, pemeliharaan aplikasi, integrasi sumber data, dan pengembangan fitur menjadi semakin kompleks.

SIMPATIK V2.0 dikembangkan untuk mengatasi permasalahan tersebut melalui:

- **Modernisasi Aplikasi:** Migrasi aplikasi PHP native ke Laravel 13 dengan tetap mempertahankan fungsi penting dari sistem lama.
- **Dashboard Eksekutif:** Menyediakan ringkasan kinerja perusahaan, kondisi operasional, dan data produksi.
- **Monitoring SCADA:** Menampilkan kondisi pompa, produksi air, dan telemetri sensor tekanan dari instalasi pengolahan air.
- **Evaluasi Kinerja:** Memusatkan 18 indikator kinerja dalam aspek Keuangan, Pelayanan, Operasional, dan SDM.
- **WebGIS Jaringan Distribusi:** Menampilkan lokasi pelanggan, zona pelayanan, infrastruktur distribusi, dan titik monitoring melalui peta interaktif.
- **Operasional Teknik:** Mendukung monitoring produksi, distribusi, evaluasi DMA, perawatan meter, pengujian kualitas air, dan analisis kehilangan air.
- **Monitoring Keuangan:** Menyediakan informasi arus kas, efisiensi penagihan, DRD posting, perbaikan rekening, dan tunggakan.
- **Manajemen Pekerjaan Lapangan:** Mengelola SPKA, temuan lapangan, laporan kebocoran, dan dokumentasi perbaikan.
- **Kompatibilitas Sistem Lama:** Mempertahankan sejumlah URL PHP dan endpoint AJAX lama untuk mendukung alur kerja yang masih digunakan.
- **Pengaturan Hak Akses:** Memisahkan hak akses pengguna Admin dan Operator.

## 2. Cara Menjalankan

### Persyaratan

- PHP 8.3 atau lebih baru
- Composer
- MySQL
- Node.js dan NPM
- Laravel 13
- Akses ke database operasional dan database IoT yang diperlukan.

### Instalasi

**1. Clone repository**

```bash
git clone https://github.com/ramandaputra/Revitalisasi-Simpatik---Tirta-Kepri.git
cd Revitalisasi-Simpatik---Tirta-Kepri
```

**2. Install dependency**

```bash
composer install
npm install
```

**3. Persiapkan file environment**

```bash
cp .env.example .env
php artisan key:generate
```

Untuk Windows Command Prompt:

```cmd
copy .env.example .env
```

**4. Konfigurasi environment aplikasi**

Atur seluruh pengaturan aplikasi dan koneksi database secara lokal melalui file environment.

Aplikasi membutuhkan akses ke database operasional dan database telemetri IoT. Dapatkan konfigurasi yang sesuai dari administrator sistem yang berwenang.

> Kredensial database, alamat server internal, dan konfigurasi environment khusus tidak disertakan dalam dokumentasi ini.

**5. Persiapan database**

Pastikan database, tabel, dan data pendukung yang diperlukan telah tersedia sebelum aplikasi dijalankan.

Repository menyediakan file `kepri_kinerja.sql` sebagai referensi atau sumber impor database.

Periksa struktur database, data yang sudah tersedia, dan migration aplikasi sebelum melakukan perubahan.

Jangan mengimpor atau menimpa database operasional tanpa backup dan proses verifikasi yang telah diizinkan.

**6. Build asset frontend**

```bash
npm run build
```

Untuk pengembangan frontend:

```bash
npm run dev
```

**7. Jalankan aplikasi**

```bash
php artisan serve
```

Buka aplikasi melalui:

```text
http://localhost:8000
```

### Menjalankan dengan Laragon

1. Letakkan folder proyek di direktori `www` Laragon.
2. Atur virtual host lokal agar mengarah ke direktori `public/` proyek.
3. Konfigurasikan environment aplikasi secara lokal.
4. Pastikan layanan database yang diperlukan tersedia.
5. Jalankan Apache dan MySQL.
6. Buka domain lokal yang telah dikonfigurasi di Laragon.

### Daftar Route Utama

| Route | Keterangan |
|---|---|
| `/` | Dashboard eksekutif dan monitoring SCADA |
| `/login` | Autentikasi pengguna |
| `/logout` | Logout pengguna |
| `/gis` | WebGIS jaringan distribusi |
| `/kinerja` | Manajemen indikator kinerja |
| `/kinerja/indikator/{id}` | Detail indikator kinerja |
| `/teknik/produksi` | Monitoring produksi air |
| `/teknik/distribusi` | Monitoring distribusi utama |
| `/teknik/dma` | Monitoring District Meter Area |
| `/teknik/perawatan-meter` | Perawatan dan penggantian meter |
| `/teknik/kualitas-air` | Monitoring kualitas air |
| `/teknik/kehilangan-air` | Analisis kehilangan air |
| `/keuangan/arus-kas` | Monitoring arus kas |
| `/keuangan/efisiensi-penagihan` | Efisiensi penagihan |
| `/keuangan/drd-posting` | Data posting rekening |
| `/keuangan/perbaikan-rekening` | Manajemen perbaikan rekening |
| `/keuangan/tunggakan` | Monitoring tunggakan pelanggan |
| `/spka` | Manajemen pekerjaan lapangan |

## 3. Contoh Output

### Dashboard Eksekutif & Monitoring SCADA

Dashboard menyajikan informasi operasional instalasi pengolahan air dan sistem telemetri pendukung.

Contoh tampilan:

```text
SIMPATIK V2.0
DASHBOARD EKSEKUTIF

Instalasi Pengolahan Air:
- Sei Pulai
- Sei Gesek
- Sei Jago
- Kolong Enam

Monitoring:
- Status Pompa
- Produksi Air Bulanan (m³)
- Logger Tekanan (bar)
- Indikator Kinerja
- Hasil Uji Kualitas Air
- Tiket Pekerjaan Lapangan SPKA
```

Dashboard menampilkan informasi monitoring pompa dengan pembaruan otomatis sesuai interval yang dikonfigurasi.

### Evaluasi Kinerja

Modul kinerja mengelompokkan 18 indikator ke dalam empat aspek utama.

| Aspek | Contoh Indikator |
|---|---|
| Keuangan | ROE, Rasio Operasi, Cash Ratio, Efisiensi Penagihan, Solvabilitas |
| Pelayanan | Cakupan Pelayanan, Pertumbuhan Pelanggan, Penyelesaian Pengaduan, Kualitas Air, Konsumsi Air |
| Operasional | Rasio Efisiensi Produksi, Air Tidak Berekening / NRW, Jam Operasi, Tekanan Air, Penggantian Meter |
| SDM | Jumlah Pegawai, Rasio Pegawai Diklat, Rasio Biaya Diklat |

Contoh data indikator:

```text
Indikator : Tingkat Kehilangan Air / NRW
Aspek     : Operasional
Target    : Target Kinerja yang Dikonfigurasi
Realisasi : Nilai Operasional yang Dicatat
Evaluasi  : Tren Kinerja Historis
```

### WebGIS Jaringan Distribusi

Modul GIS menyediakan peta interaktif untuk melihat lokasi pelanggan dan titik operasional.

Contoh kemampuan:

```text
WebGIS Monitoring

- Pencarian Pelanggan berdasarkan Nomor Sambungan (nosamb)
- Pencarian Pelanggan berdasarkan Nama
- Filter Zona Wilayah
- Marker Lokasi Pelanggan
- Marker Lokasi Sensor
- Marker Instalasi Pengolahan Air
- Informasi DMA
```

### Operasional Teknik

Modul teknik mendukung monitoring dan pencatatan aktivitas operasional.

Contoh modul:

```text
Operasional Teknik

1. Produksi Air
   - Target Produksi
   - Realisasi Produksi

2. Jaringan Distribusi Utama
   - HDPE
   - RPD
   - PCM
   - WK

3. District Meter Area
   - Monitoring DMA
   - Evaluasi Kebocoran
   - Analisis NRW

4. Perawatan Meter
   - Target Penggantian
   - Realisasi Penggantian Meter

5. Kualitas Air
   - Warna
   - Kekeruhan
   - TDS
   - pH
   - Sisa Chlor
```

### Monitoring Keuangan

Modul keuangan menyediakan informasi operasional keuangan, meliputi:

- Arus kas dan cash ratio.
- Efisiensi penagihan.
- DRD posting.
- Perbaikan rekening.
- Tunggakan pelanggan.
- Pemutusan akibat tunggakan.

### Manajemen Pekerjaan Lapangan SPKA

Modul SPKA mencatat surat perintah kerja dan temuan operasional di lapangan.

Contoh tiket:

```text
SPKA FIELD WORK ORDER

Tiket      : SPKA-0001
Temuan     : Kebocoran Pipa Distribusi
Lokasi     : Wilayah Pelayanan Operasional
Status     : Sedang Proses

Dokumentasi:
- Foto Temuan Awal
- Dokumentasi Perbaikan
- Status Pekerjaan
```

Status pekerjaan yang tersedia:

- Selesai
- Sedang Proses
- Belum Ditindaklanjuti

## 4. Keputusan Teknis

### Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| PHP 8.3+ | Bahasa pemrograman backend |
| Laravel 13 | Framework aplikasi web |
| MySQL | Database relasional |
| Eloquent ORM | Interaksi database |
| Spatie Laravel Permission | Manajemen role dan permission |
| Blade | Rendering halaman server-side |
| JavaScript | Interaksi sisi klien |
| Chart.js | Grafik kinerja interaktif |
| Leaflet | Pemetaan WebGIS |
| Esri / OpenStreetMap | Sumber peta dan data geografis |

### Arsitektur dan Implementasi

**1. Migrasi PHP Native ke Laravel**

Aplikasi dimigrasikan dari PHP native ke Laravel 13 untuk menyediakan arsitektur aplikasi yang lebih terstruktur.

Direktori `legacy_backup/` menyimpan aplikasi PHP asli, sedangkan `legacy_pages/` dan route kompatibilitas mendukung sejumlah alur kerja dari sistem lama.

**2. Integrasi Dua Database**

SIMPATIK memisahkan sumber data menjadi dua kategori utama:

- Data operasional dan kinerja.
- Data telemetri IoT dan SCADA.

Pemisahan ini memungkinkan aplikasi mengambil informasi kinerja operasional dan monitoring IoT dari koneksi database masing-masing.

**3. Kompatibilitas Autentikasi Sistem Lama**

Modul autentikasi mendukung login berbasis NIK dan kompatibilitas terhadap hash password MD5 lama, dengan Bcrypt untuk penyimpanan password modern.

Migrasi dan verifikasi password harus dilakukan secara hati-hati agar tidak menurunkan keamanan autentikasi.

**4. Pengaturan Hak Akses**

Aplikasi memisahkan hak akses pengguna:

- **Admin (Level 1):** Akses administratif dan pengelolaan.
- **Operator (Level 2):** Penginputan data operasional dan aktivitas sesuai kewenangan.

**5. Dashboard Eksekutif**

Dashboard menggabungkan metrik operasional, informasi produksi, telemetri SCADA, dan ringkasan kinerja dalam satu antarmuka terpusat.

**6. Manajemen Indikator Kinerja**

Sistem mengelompokkan 18 indikator ke dalam empat aspek:

- Keuangan
- Pelayanan
- Operasional
- SDM

Informasi historis indikator dapat ditampilkan melalui halaman detail dan grafik tren.

**7. Integrasi WebGIS**

Leaflet digunakan untuk menampilkan informasi geografis, lokasi pelanggan, zona pelayanan, sensor, dan fasilitas operasional.

**8. Kompatibilitas Endpoint Lama**

Sejumlah path PHP dan endpoint AJAX lama dipertahankan melalui alias atau route yang terhubung ke controller. Pendekatan ini mengurangi gangguan pada alur kerja yang masih menggunakan URL aplikasi sebelumnya.

## 5. Batasan

- Aplikasi bergantung pada ketersediaan dan konsistensi database operasional dan IoT.
- Akurasi monitoring SCADA bergantung pada ketersediaan sensor, transmisi data, dan infrastruktur IoT.
- Interval monitoring real-time bergantung pada mekanisme refresh yang dikonfigurasi dan waktu respons backend.
- Akurasi WebGIS bergantung pada kualitas koordinat pelanggan dan data referensi geografis.
- Kompatibilitas password lama memerlukan pemeriksaan keamanan dan strategi migrasi.
- Alias route lama merupakan solusi kompatibilitas sementara dan bukan pengganti standar API jangka panjang.
- Indikator kinerja membutuhkan sumber data yang akurat dan diperbarui secara berkala.
- Deployment produksi membutuhkan backup database, monitoring, pemeriksaan hak akses, dan konfigurasi environment yang aman.
- Layanan peta dan penyedia tile eksternal dapat memiliki batas penggunaan atau kendala ketersediaan.

## 6. Tiga Issue Pengembangan Berikutnya

- [ ] **Keandalan Data SCADA:** Meningkatkan validasi telemetri, monitoring koneksi, deteksi data kosong, dan pengelolaan data historis sensor.
- [ ] **Pelaporan Kinerja:** Menambahkan laporan berkala otomatis, ekspor Excel/PDF, serta perbandingan target dan realisasi kinerja.
- [ ] **Modernisasi Sistem Lama:** Mengganti alias endpoint lama secara bertahap dengan API terstandarisasi, meningkatkan automated testing, dan memperkuat migrasi autentikasi.

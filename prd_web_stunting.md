# Product Requirements Document
## StuntBot – Pemantauan dan Pencatatan Antropometri Balita

**Status dokumen:** update sesuai implementasi project saat ini
**Versi:** 2.0
**Tanggal:** 22 Desember 2026

Dokumen ini menjadi acuan kebutuhan dan perilaku aplikasi yang telah diimplementasikan pada source code proyek. Bagian “Di luar cakupan saat ini” membedakan fitur yang sudah tersedia dari pekerjaan lanjutan.

## 1. Ringkasan produk

StuntBot adalah aplikasi web berbasis Node.js dan Express untuk mencatat data antropometri balita, meninjau data terbaru, mengelola jadwal pemeriksaan, dan menghubungkan nomor HP pengguna dengan bot Telegram.

Sistem memiliki dua jenis pengguna:

- **Pengguna**: membuat dan menggunakan akun, melihat data terbaru dan jadwal, serta menghubungkan akun dengan Telegram.
- **Admin/petugas**: masuk menggunakan kredensial environment, mencatat pemeriksaan, mengelola jadwal, dan memulai proses pairing Telegram untuk nomor HP.

Data pemeriksaan disimpan ke Google Sheets melalui Google Apps Script. Jadwal disimpan lokal pada server, akun pengguna disimpan pada `users.json`, dan sesi login disimpan dalam memori proses server.

## 2. Tujuan produk

- Menyediakan akses terpisah untuk pengguna dan admin.
- Memudahkan petugas mencatat data identitas dan pengukuran balita.
- Menampilkan maksimal sepuluh catatan pemeriksaan terbaru.
- Menyediakan pengelolaan jadwal pemeriksaan puskesmas.
- Membantu pengguna menerima notifikasi pemeriksaan melalui bot Telegram setelah nomor diverifikasi.
- Menyediakan informasi edukasi tentang stunting dan batasan penggunaannya.

## 3. Pengguna dan wewenang

| Pengguna | Wewenang |
|---|---|
| Pengguna umum | Registrasi, login, logout, melihat data, melihat jadwal, dan memeriksa/membuka pairing Telegram |
| Admin/petugas | Login, logout, input pemeriksaan, melihat data, membuat/menghapus jadwal, dan membuat tautan pairing Telegram |

Fitur yang hanya tersedia untuk admin:

- `POST /submit`
- `POST /api/admin/schedules`
- `DELETE /api/admin/schedules/:id`
- `POST /api/telegram/link`
- Halaman input data `public/pages/form.html`

Data dan jadwal dapat dibaca oleh pengguna yang memiliki sesi aktif atau oleh admin.

## 4. Ruang lingkup fitur implementasi

### 4.1 Registrasi pengguna

Halaman login pengguna menyediakan mode **Masuk** dan **Buat akun**.

Registrasi menerima:

- Nama lengkap
- Gmail/email
- Nomor HP orang tua/wali
- Kata sandi
- Konfirmasi kata sandi

Aturan registrasi:

- Nama tidak boleh kosong.
- Email harus mengikuti format email yang valid.
- Email disimpan dalam huruf kecil dan harus unik.
- Kata sandi minimal delapan karakter.
- Kata sandi disimpan sebagai hash `scrypt` dengan salt acak, bukan teks biasa.
- Nomor HP dipastikan berisi 8–15 digit.

Data akun tersimpan pada `users.json`.

### 4.2 Login pengguna

Login pengguna memerlukan kombinasi:

- Email
- Kata sandi
- Nomor HP

Nomor HP diinput dan dicocokkan dengan nomor pada akun. Sesi pengguna dibuat dalam memori server dengan masa berlaku 12 jam dan dikirim sebagai cookie `HttpOnly`, `SameSite=Strict`.

Status sesi diperiksa melalui `GET /api/user/session`. Login pengguna belum mensyaratkan nomor sudah terhubung atau disetujui Telegram; verifikasi tersebut hanya diperlukan untuk fitur chat Telegram.

### 4.3 Login dan sesi admin

Admin masuk melalui `public/pages/admin.html` menggunakan `ADMIN_USERNAME` dan `ADMIN_PASSWORD` dari environment.

- Kredensial diperiksa dengan perbandingan aman `timingSafeEqual`.
- Sesi admin dibuat dalam memori server dengan masa berlaku delapan jam.
- Sesi dikirim sebagai cookie `HttpOnly`, `SameSite=Strict`.
- Logout menghapus sesi admin dari server dan cookie.
- Sesi hilang jika proses server dimulai ulang.
- Dalam lingkungan produksi, cookie ditandai `Secure`.

### 4.4 Dashboard pengguna

Dashboard pengguna menyediakan:

- Navigasi Home, Tentang Stunting, Tentang StuntBot, dan Bot Telegram.
- Tautan ke daftar data terbaru.
- Daftar jadwal pemeriksaan.
- Status dan tautan chatbot Telegram.
- Menu responsif untuk perangkat ponsel.
- Tombol logout.
- Informasi edukasi tentang stunting beserta disclaimer.

Dashboard harus memiliki sesi pengguna aktif. Namun, saat pengguna membuka halaman statis secara langsung, JavaScript memeriksa sesi dan mengarahkan ke halaman login jika belum masuk.

### 4.5 Dashboard admin

Dashboard admin menyediakan:

- Login admin.
- Tautan ke form input dan daftar data.
- Form penambahan jadwal.
- Daftar jadwal beserta tombol hapus.
- Status sesi admin aktif.
- Tombol logout.

Halaman memeriksa `GET /api/admin/session` saat dimuat dan menampilkan form login bila sesi tidak aktif.

### 4.6 Input data pemeriksaan

Halaman `public/pages/form.html` hanya dapat diakses sebagai alur dari sesi admin.

Data yang dikumpulkan:

| Field | Wajib | Aturan |
|---|---:|---|
| NIK | Ya | Tepat 16 digit |
| Nama lengkap | Ya | Tidak boleh kosong |
| Jenis kelamin | Ya | `L` atau `P` |
| Nomor HP wali | Ya | 8–15 digit |
| Tanggal lahir | Ya | Format `YYYY-MM-DD` |
| Tanggal ukur | Ya | Format valid dan tidak sebelum tanggal lahir |
| Tinggi/panjang | Ya | Angka lebih dari 0; maksimum UI 200 cm |
| Posisi ukur | Ya | `Berdiri` atau `Terlentang` |
| Status stunting | Tidak | Diisi oleh petugas melalui checkbox |

Status stunting tidak dihitung dari data antropometri. Nilai dikirim sebagai boolean dan berarti status yang ditentukan petugas.

Browser membuat tanggal ukur awal sebagai tanggal hari ini dan membatasi tanggal lahir serta tanggal ukur sesuai ketentuan tampilan.

### 4.7 Penyimpanan dan pengambilan data pemeriksaan

Alur penyimpanan:

1. Admin mengisi form.
2. Browser mengirim JSON ke `POST /submit`.
3. Server memvalidasi dan menormalkan payload melalui `models/childRecord.js`.
4. Server meneruskan payload ke `SHEETS_ENDPOINT`.
5. Google Apps Script menulis satu baris ke sheet `HasilPendataan`.
6. Apps Script mengirim respons status.
7. Jika berhasil, server menambahkan satu baris waktu UTC dan nama balita ke `data.log`.

Sembilan kolom yang ditulis ke Google Sheets:

1. NIK
2. Nama Lengkap
3. Jenis Kelamin
4. Tanggal Lahir
5. Tanggal Ukur
6. Tinggi (cm)
7. Posisi Pengukuran
8. Nomor HP
9. Stunted? (`TRUE/FALSE`)

Alur membaca data:

1. Pengguna atau admin memanggil `GET /api/records`.
2. Server menambahkan parameter `view=1` pada `SHEETS_ENDPOINT`.
3. Apps Script mengambil sepuluh baris terakhir dari sheet, membalik urutan, dan mengembalikan JSON.
4. Halaman memfilter dan mencari data pada sisi browser.

Halaman daftar menyediakan pencarian nama/posisi ukur, filter Semua/Ditandai/Tidak ditandai, muat ulang, loading, empty, dan error state. NIK serta nomor HP tidak ditampilkan pada tabel.

### 4.8 Jadwal pemeriksaan

Admin dapat menambah jadwal berisi:

- Tanggal: format `YYYY-MM-DD` dan valid
- Waktu: format `JJ:MM`, 24 jam
- Nama puskesmas: wajib
- Lokasi/alamat: opsional
- Catatan: opsional

Setiap jadwal memiliki ID acak berbasis `crypto.randomUUID()`. Jadwal disimpan pada `schedules.json`, diurutkan berdasarkan tanggal dan waktu, dan ditampilkan pada dashboard pengguna melalui `GET /api/schedules`.

Admin dapat melihat jadwal melalui `GET /api/admin/schedules` dan menghapusnya melalui endpoint DELETE.

### 4.9 Integrasi Telegram

Integrasi Telegram terdiri atas proses pairing admin-pengguna dan notifikasi saat data disimpan.

Proses:

1. Admin membuka form input dan menekan tombol Hubungkan dengan bot pada nomor HP.
2. Server mengirim action `create_telegram_pair` ke Apps Script.
3. Apps Script membuat pairing token selama sepuluh menit.
4. Pengguna membuka tautan Telegram atau menekan tombol pada dashboard.
5. Pengguna menjalankan `/start` dan membagikan kontak dengan tombol Telegram.
6. Apps Script mencocokkan nomor pada kontak dengan nomor yang telah disetujui.
7. Setelah cocok, nomor dan chat Telegram tersimpan dan pengguna akan menerima notifikasi saat data dengan nomor tersebut ditambahkan.

Status yang diperiksa:

- `approved`: nomor sudah disetujui atau sudah terhubung.
- `ready`: tautan pairing/chat tersedia.
- `connected`: chat Telegram sudah terhubung dengan nomor.
- `url`: tautan bot atau tautan pairing aktif.

Apps Script dapat mengirimkan tombol untuk melihat hasil pendataan pada Telegram. Ketika pengiriman notifikasi Telegram gagal, data pemeriksaan tetap dianggap berhasil tersimpan pada Google Sheets.

## 5. API aplikasi

| Method | Path | Fungsi | Akses |
|---|---|---|---|
| GET | `/` | Menyajikan halaman login pengguna | Publik |
| POST | `/api/user/register` | Membuat akun pengguna | Publik |
| POST | `/api/user/login` | Membuat sesi pengguna | Publik |
| GET | `/api/user/session` | Memeriksa sesi pengguna | Pengguna |
| POST | `/api/user/logout` | Mengakhiri sesi pengguna | Pengguna |
| POST | `/api/admin/login` | Membuat sesi admin | Publik |
| GET | `/api/admin/session` | Memeriksa sesi admin | Admin |
| POST | `/api/admin/logout` | Mengakhiri sesi admin | Admin |
| POST | `/submit` | Memvalidasi dan menyimpan data pemeriksaan | Admin |
| GET | `/api/records` | Mengambil maksimal sepuluh data terbaru | Pengguna/admin |
| POST | `/api/telegram/link` | Membuat pairing Telegram untuk nomor HP | Admin |
| POST | `/api/telegram/status` | Memeriksa status pairing Telegram | Pengguna |
| GET | `/api/schedules` | Melihat jadwal pemeriksaan | Pengguna/admin |
| GET | `/api/admin/schedules` | Melihat jadwal pada dashboard admin | Admin |
| POST | `/api/admin/schedules` | Menambah jadwal | Admin |
| DELETE | `/api/admin/schedules/:id` | Menghapus jadwal | Admin |
| GET | file pada `public/` | Menyajikan halaman dan aset statis | Publik |

Respons umum:

- `400`: payload atau data tidak valid.
- `401`: sesi atau kredensial tidak valid.
- `503`: konfigurasi server, seperti `SHEETS_ENDPOINT` atau kredensial admin, belum tersedia.
- `502`: integrasi Google Apps Script gagal atau mengembalikan respons yang tidak valid.

## 6. Arsitektur dan konfigurasi

- `app.js`: Express server, cookie session, middleware, file statis, dan route API.
- `controllers/formController.js`: validasi integrasi, komunikasi Apps Script, log, dan pairing Telegram.
- `models/childRecord.js`: normalisasi dan validasi data pemeriksaan.
- `models/userAccount.js`: registrasi, hashing kata sandi, dan autentikasi pengguna.
- `models/schedule.js`: penyimpanan dan validasi jadwal lokal.
- `public/`: halaman login, dashboard pengguna, dashboard admin, form, daftar data, CSS, dan aset.
- `Code.gs`: entry point Web App dan Telegram, penyimpanan sheet, serta status pairing.
- `Sheets.gs`: operasi Google Sheets dan normalisasi nomor HP.
- `Session.gs`: penyimpanan pairing, persetujuan nomor, dan chat Telegram melalui Script Properties.
- `Telegram.gs`: wrapper Telegram Bot API.
- `Chatbot.gs`: handler pesan Telegram, pembagian kontak, dan tombol hasil.
- `Config.gs`: konfigurasi Telegram dan script properties.
- `netlify.toml` dan `netlify/server/index.mjs`: konfigurasi deploy Netlify.

Environment yang digunakan:

```dotenv
PORT=3000
SHEETS_ENDPOINT=https://script.google.com/macros/s/ID_DEPLOYMENT/exec
ADMIN_USERNAME=admin
ADMIN_PASSWORD=ganti-dengan-kata-sandi-kuat
NODE_ENV=production
```

Script Properties Apps Script:

- `TELEGRAM_TOKEN`: token bot Telegram.
- `WEB_APP_URL`: URL deployment Web App yang berakhir `/exec`.
- Secret webhook internal: digunakan untuk memverifikasi update Telegram.

Deployment Apps Script harus menggunakan versi terbaru dari seluruh file GS agar route pairing, status, dan penyimpanan data bekerja dengan versi yang sama.

## 7. Penyimpanan dan persistensi

- Pemeriksaan: Google Sheets melalui Google Apps Script.
- Akun pengguna: `users.json`; kata sandi disimpan sebagai hash.
- Jadwal: `schedules.json`.
- Log submit: `data.log`.
- Sesi admin dan pengguna: memori server.
- Token/pairing/ikatan Telegram: Google Apps Script Script Properties.

Pada Netlify atau hosting stateless, sistem file perlu dukungan penyimpanan persisten agar `users.json` dan `schedules.json` tidak hilang saat deployment atau restart. Tanpa penyimpanan persisten, akun dan jadwal dapat hilang atau tidak konsisten antar-instance.

Sesi pengguna dan admin juga hilang saat proses server restart karena sesi disimpan di memori. Implementasi ini belum menyediakan sesi berbasis database atau penyimpanan terdistribusi.

## 8. Batasan dan pekerjaan lanjutan

- Belum ada perhitungan Z-score atau penilaian stunting otomatis.
- Status stunting sepenuhnya ditentukan dan dicentang oleh petugas.
- Belum ada verifikasi atau pemulihan kata sandi berbasis email.
- Belum ada sistem role atau manajemen akun admin yang tersimpan di database.
- Sesi berbasis memori belum cocok untuk multi-instance atau restart tanpa kehilangan login.
- API static pages tidak menerapkan autentikasi pada HTTP server; halaman dilindungi melalui pemeriksaan sesi pada browser dan endpoint data dilindungi pada server.
- Daftar pemeriksaan dibatasi sepuluh catatan terbaru dan belum memiliki pagination atau pencarian server.
- Tidak ada penghapusan atau pengubahan catatan pemeriksaan melalui UI.
- Jadwal belum memiliki validasi bahwa tanggal tidak jatuh pada masa lampau.
- Folder `public/components` dan halaman lama dapat berisi versi UI yang tidak digunakan oleh navigasi utama.
- Integrasi Telegram memerlukan deployment Apps Script aktif, webhook, token, dan URL Web App yang benar.
- Dependensi `@libsql/client` tercantum pada project, tetapi implementasi saat ini masih menggunakan `users.json` dan `schedules.json`, bukan libSQL.
- Kebutuhan Netlify tercatat sebagai Node.js 24 pada konfigurasi project.

## 9. Kebutuhan non-fungsional

- Antarmuka responsif untuk desktop dan ponsel.
- Bahasa utama antarmuka adalah Bahasa Indonesia.
- Loading, sukses, error, empty, dan no-match state tersedia pada alur utama.
- Font DM Sans dan Manrope dimuat dari Google Fonts dengan fallback sistem.
- Struktur MVC sederhana dipertahankan untuk model, controller, route, dan halaman statis.
- Koneksi luar wajib menggunakan HTTPS untuk deployment produksi.
- Admin harus menggunakan kata sandi kuat dan tidak menyimpannya pada repository.
- Aplikasi menyatakan informasi edukasi sebagai panduan, bukan diagnosis.

## 10. Kriteria penerimaan

1. Pengguna dapat membuat akun dengan data yang valid.
2. Pengguna dapat masuk dengan email, kata sandi, dan nomor HP yang sesuai.
3. Pengguna dapat melihat dashboard, data terbaru, dan jadwal setelah sesi aktif.
4. Admin dapat login hanya dengan kredensial environment.
5. Hanya admin yang dapat mengirim data pemeriksaan dan mengelola jadwal.
6. Payload pemeriksaan tervalidasi di server sebelum dikirim ke Apps Script.
7. Data berhasil tersimpan ke Google Sheets dan tercatat pada `data.log`.
8. Halaman data menampilkan maksimal sepuluh catatan terbaru.
9. Jadwal yang ditambahkan admin muncul pada dashboard pengguna.
10. Admin dapat membuat pairing Telegram untuk nomor yang valid.
11. Pengguna dapat memperbarui status pairing dan membuka tautan Telegram.
12. Nomor yang terhubung dapat menerima notifikasi penyimpanan data.

# Group 9 - Jejak Karbon Listrik Kos: Hitung, Bandingkan Unit & Per Kapita (SDG 7.3 & 13.3)

Final Project Web Development - HITLAB 26.2  
**Studi Kasus:** Jalur B — Pengelola kos membandingkan maksimal tiga unit pada bulan yang sama, serta menyertakan jumlah penghuni bila membandingkan emisi per kapita.

## Link Aplikasi (Kalian nanti edit sesuai dengan versi yang kalian buat) 
- **Live App deployment (Vercel):** `[Isi URL deploy Vercel]`
- **Initial Repo Check (GitHub Pages):** https://silolooo.github.io/group9-finpro-webdev/

## Tim & Pembagian Peran
- **[Anggota 1]** - **Frontend & Styling (HTML & Tailwind CSS)**  
  Membangun antarmuka web responsif: banner informasi mode latihan & SDG 7.3/13.3, dropdown faktor emisi, form input catatan unit kos (nama unit, bulan, kWh, jumlah penghuni), tabel riwayat CRUD, serta panel perbandingan maksimal 3 unit.
- **[Anggota 2]** - **Frontend Logic & Integrasi (JavaScript & Fetch API)**  
  Menghubungkan tampilan dengan Backend API, mengatur DOM Manipulation, validasi pilihan maksimal 3 unit pada bulan yang sama, perhitungan emisi total vs per kapita (`emisi ÷ jumlah penghuni`), state loading/empty/error, serta mekanisme fallback faktor emisi cadangan.
- **[Anggota 3]** - **Backend, API Contract & Deployment (Express.js & Vercel)**  
  Membangun server Express.js (`GET /api/faktor-emisi`, `POST /api/emisi`, CRUD `/api/readings`), validasi input (kWh tidak negatif, jumlah penghuni minimal 1), integrasi `storageAdapter.js`, deploy Vercel, serta mengelola Pull Request di GitHub.

## Konvensi Repositori
- **Struktur Folder:**
  - `/frontend` : Halaman antarmuka (HTML, Tailwind CSS, JavaScript)
  - `/backend` : Server API (Node.js, Express.js, dan `storageAdapter.js`)
  - `/data` : Snapshot data cadangan faktor emisi (`snapshot-faktor-emisi.json`)
- **Aturan Git:**
  - Dilarang push langsung ke `main` setelah setup awal selesai.
  - Gunakan format branch: `feat/nama-fitur` (contoh: `feat/form-unit-kos`, `feat/perbandingan-unit`).
  - Lakukan Pull Request untuk menggabungkan kode ke `main`.

## Batasan Demo & Mode Latihan
- Aplikasi ini menggunakan faktor emisi sintetis berlabel **"latihan"** (`0.87 kg CO2/kWh`) untuk tujuan pembelajaran dan simulasi; mode latihan menonaktifkan klaim jejak karbon nyata.
- Perhitungan menggunakan satuan `kg CO2` (`1 t CO2/MWh = 1 kg CO2/kWh`) dan tidak mencampurkan faktor emisi yang berbeda tanpa penjelasan.
- Aplikasi menyediakan **snapshot data cadangan berlabel** untuk daftar faktor emisi apabila server tidak terjangkau saat pengujian.

## Alur Penggunaan Aplikasi (User Flow)
1. **Edukasi & Faktor Emisi:** Pengelola kos membuka web, membaca penjelasan mode latihan (`0.87 kg CO2/kWh`) serta cakupan target SDG 7.3 & 13.3.
2. **Input Catatan Listrik per Unit (CRUD):** Pengelola kos mencatat pemakaian listrik tiap unit/kamar (nama unit, bulan/tahun, konsumsi `kWh`, dan jumlah penghuni $\ge 1$) serta dapat melihat, mengedit, atau menghapus catatan tersebut.
3. **Perbandingan Maksimal 3 Unit (Bulan yang Sama):** Pengelola kos memilih satu bulan tertentu lalu memilih **maksimal 3 unit** untuk membandingkan konsumsi dan estimasi emisinya secara berdampingan.
4. **Mode Perbandingan Per Kapita:** Pengelola kos dapat melihat perbandingan emisi per penghuni (`Emisi Total ÷ Jumlah Penghuni`) agar perbandingan antar kamar/unit dengan jumlah penghuni berbeda tetap adil dan sepadan.

## Alur Data & Arsitektur Sistem
- **Frontend (`index.html` + `app.js`)** ──(HTTP Fetch)──► **Backend Express**
- **Backend (`GET /api/faktor-emisi`)** ──(Baca)──► `/data/snapshot-faktor-emisi.json`
- **Backend (`POST /api/emisi`)** ──(Hitung)──► Estimasi emisi total (`kWh × 0.87`) & emisi per kapita
- **Backend (`CRUD /api/readings`)** ──(Simpan)──► `storageAdapter.js` (JSON)

## Daftar Endpoint API (Backend)
- `GET /api/faktor-emisi` — Mengambil daftar faktor emisi baca-saja berlabel sumber & tahun (`0.87 kg CO2/kWh`)
- `POST /api/emisi` — Menghitung estimasi emisi karbon total dan per kapita berdasarkan input `kWh` dan `occupants`
- `GET /api/readings` — Menampilkan seluruh riwayat catatan listrik unit kos
- `POST /api/readings` — Menambah catatan listrik unit baru (`unit`, `month`, `kwh`, `occupants`)
- `PUT /api/readings/:id` — Mengubah catatan listrik unit berdasarkan ID
- `DELETE /api/readings/:id` — Menghapus catatan listrik unit berdasarkan ID

## Tahapan Pengerjaan (Roadmap)
- **Tahap 1 (Setup & Git):** Accept collaborator, clone repo, isi nama anggota di `README.md` via Pull Request.
- **Tahap 2 (Frontend UI & Tabel Perbandingan Awal):** Buat layout responsif (HTML + Tailwind CSS) untuk form input unit kos, tabel riwayat, dan panel perbandingan maksimal 3 unit.
- **Tahap 3 (Backend & Integrasi API):** Buat server Express.js untuk endpoint faktor emisi, kalkulasi emisi per kapita, serta CRUD catatan unit via `storageAdapter.js`.
- **Tahap 4 (Deploy & Finalisasi):** Deploy full-stack ke Vercel, update link live demo di `README.md`, dan uji seluruh skenario (termasuk batas maksimal 3 unit & jumlah penghuni).

## Cara Menjalankan di Lokal
1. Clone repositori ini dengan command:
   `git clone https://github.com/SiLolooo/group9-finpro-webdev.git`
   *(Kamu bisa jalanin di terminal vscode nya langsung)*
2. Masuk ke folder backend dan install dependencies *(saat tahap Sesi 7–8)*:
   `cd backend && npm install && npm start`
3. Buka file antarmuka di folder `frontend/` menggunakan **Live Server** di VS Code.

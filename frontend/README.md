# AISeeU: Frontend (Streamlit)

Antarmuka web AISeeU. Frontend ini terhubung ke backend Flask sungguhan (login, kamera, ROI, log, video MJPEG), bukan prototype data dummy lagi.

## Cara menjalankan

Cara utama adalah Docker Compose dari root repository. Lihat bagian **Run with Docker** di [README utama](../README.md).

Pengaturan alamat backend lewat environment variable:

| Variabel | Fungsi | Default |
|---|---|---|
| `BACKEND_URL` | Dipakai server Streamlit untuk memanggil API | `http://localhost:5000` |
| `PUBLIC_BACKEND_URL` | Dipakai browser untuk memuat video MJPEG | `http://localhost:5000` |

Di setup Docker, `PUBLIC_BACKEND_URL` diatur di `docker-compose.yml` (`http://localhost:5001`).

## Struktur
frontend/
├── app.py # Login + halaman utama
├── pages/
│ ├── 1_Dashboard.py # Dashboard real time
│ ├── 2_Setup_ROI.py # Setup multi ROI (gambar poligon di snapshot)
│ ├── 3_Histori_Laporan.py # Histori, grafik, ekspor CSV
│ └── 4_Video_Source_Manager.py # Kelola kamera dan sumber video
├── utils/ # api.py, auth.py, style.py, zones.py
├── .streamlit/config.toml # Tema
└── requirements.txt


## Halaman

| Halaman | File |
|---|---|
| Login | `app.py` |
| Dashboard real time (video, hitungan per zona dan jenis kendaraan) | `pages/1_Dashboard.py` |
| Setup multi ROI | `pages/2_Setup_ROI.py` |
| Histori dan pelaporan (filter, grafik, ekspor CSV, hapus log khusus admin) | `pages/3_Histori_Laporan.py` |
| Video Source Manager (tambah/hapus kamera, ganti LIVE_CCTV / DEFAULT_LOOP) | `pages/4_Video_Source_Manager.py` |

Deteksi dan penghitungan dilakukan di backend (`backend/ml_engine`), frontend hanya menampilkan hasilnya.

## Catatan

- Login memakai akun dari backend (dibuat lewat `create_admin.py`).
- Angka dashboard diambil dari backend tiap 2 detik; video tampil langsung dari endpoint `/feed` backend ke browser.
- Waktu di backend UTC, frontend mengonversinya ke WIB.

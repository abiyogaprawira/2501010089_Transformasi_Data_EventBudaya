[README (2).md](https://github.com/user-attachments/files/35744475/README.2.md)
# Pertemuan 9 — Transformasi Data: Dataset Event Budaya Bali

Nama   : I Made Bagus Abiyoga Prawira

Nim    : 2501010089

Praktikum **BIFP-243 Akuisisi dan Manajemen Data** · Program Studi Informatika INSTIKI
Sub-CPMK: SubCPMK-243-06-17-03 — mentransformasi data (normalisasi kategori, parsing tanggal, text normalization, derived feature).

Proyek ini mentransformasi data tiket event budaya Bali yang sudah bersih (`data/interim`) menjadi data siap analisis (`data/processed`), lengkap dengan dokumentasi agar setiap transformasi dapat diulang.

> Seluruh data adalah **data contoh fiktif** untuk keperluan praktikum dan tidak memuat data pribadi.

## Struktur folder

```
Pertemuan09_Transformasi_Data_EventBudaya/
├── data/
│   ├── raw/                  # data mentah, read-only, tidak disentuh
│   ├── interim/              # masukan: event_budaya_bersih.csv (hasil Modul 8)
│   └── processed/            # keluaran: data hasil transformasi
├── docs/                     # dokumentasi transformasi (JSON)
├── reports/
│   └── figures/              # grafik hasil analisis
├── Pertemuan09_Transformasi_Data_EventBudaya.ipynb
└── README.md
```

Folder dibuat otomatis oleh notebook (Langkah 1). Jika `event_budaya_bersih.csv` belum ada di `data/interim`, notebook akan **menyalinnya** dari folder kerja atau `/content` (Google Colab); berkas asli tidak dipindahkan.

## Cara menjalankan

1. Letakkan `event_budaya_bersih.csv` di `data/interim/` (atau di folder yang sama dengan notebook).
2. Pasang pustaka: `pip install pandas numpy matplotlib` (opsional `pyarrow` untuk berkas Parquet).
3. Buka notebook dan jalankan **dari sel pertama sampai terakhir** (Run All).

Notebook dapat dijalankan dari folder proyek, dari subfolder `notebooks/`, atau dari folder kosong (misalnya Google Colab). Diuji dengan pandas 3.0.5 dan numpy 2.5.3.

## Dataset masukan

`data/interim/event_budaya_bersih.csv` — 150 baris, 10 kolom, periode 1 Maret–26 Agustus 2026.

| Kolom | Keterangan | Masalah yang ditangani |
|---|---|---|
| `id_tiket` | ID tiket | — |
| `tanggal_event` | Tanggal event | Dua format: `yyyy-mm-dd` (101 baris) dan `dd/mm/yyyy` (49 baris) |
| `nama_event`, `kabupaten` | Nama event dan lokasi | — |
| `jenis_tiket` | Jenis tiket | 8 ejaan untuk 3 jenis |
| `asal_pengunjung` | Asal pengunjung | 6 ejaan untuk 2 kelompok |
| `jumlah_tiket`, `harga_satuan`, `durasi_menit` | Numerik | — |
| `komentar` | Komentar bebas | Huruf kapital, tanda baca, emotikon, spasi berlebih |

## Langkah transformasi

| Langkah | Isi | Hasil |
|---|---|---|
| 1 | Persiapan pustaka dan folder | Struktur folder siap |
| 2 | Normalisasi kategori dengan **mapping eksplisit** | `jenis_tiket` → Reguler/VIP/Pelajar; `asal_pengunjung` → Domestik/Mancanegara; nilai tak dikenal diberi label `Tidak Diketahui` |
| 3 | Parsing tanggal dan komponen waktu | tahun, bulan, kuartal, hari, minggu_ke, akhir_pekan, high_season, hari_libur |
| 4 | Normalisasi teks komentar | komentar_bersih, komentar_token, jumlah_kata, emotikon_sedih, sentimen (kamus sederhana) |
| 5 | Fitur turunan | total_pendapatan, pendapatan_per_menit, durasi_jam, segmen_durasi, kelompok_pembelian, tiket_ma7, delta_tiket, selisih_hari_sebelumnya, pendapatan_kumulatif |
| 6 | Reshape wide ↔ long | tabel wide per event, tabel long, pivot pendapatan per jenis tiket |
| 7 | Scaling min-max dan z-score | pada `total_pendapatan`, plus demo data leakage |
| 8 | Cek risiko re-identifikasi | k-anonymity pada beberapa kombinasi quasi-identifier |
| 9 | Simpan hasil dan catatan | berkas di `data/processed` dan `docs` |

Total kolom bertambah dari 10 menjadi 38 (28 kolom baru, termasuk kolom `_raw` untuk audit).

## Keputusan dan asumsi penting

- **Format tanggal:** tanggal bergaris miring dibaca `dd/mm/yyyy`. Dasarnya: 31 tanggal punya bagian pertama lebih dari 12 (pasti hari) dan tidak ada yang bagian keduanya lebih dari 12. Ada 18 tanggal ambigu (hari ≤ 12) yang mengikuti asumsi ini.
- **Mapping tidak memakai `str.lower()` saja**, karena `Student` = `Pelajar` dan `lokal` = `Domestik` tidak bisa diselesaikan dengan huruf kecil. Kolom mentah disimpan (`jenis_tiket_raw`, `asal_pengunjung_raw`, `tanggal_event_raw`) agar bisa diaudit.
- **Hari libur** hanya memuat tanggal nasional yang tetap (1 Mei, 1 Juni, 17 Agustus). Nyepi, Galungan, Kuningan, dan hari raya bertanggal berubah **belum dimasukkan**; lengkapi dari kalender resmi bila diperlukan.
- **`tiket_ma7`** adalah rata-rata bergerak atas 7 transaksi terakhir, bukan 7 hari kalender.
- **Stopword:** kata "kurang" sengaja dipertahankan karena membalik makna; kata "tapi" dibuang sehingga kontras pada komentar campuran hilang.
- **Sentimen** memakai kamus kata sederhana hanya sebagai ilustrasi fitur turunan dari teks, bukan model yang divalidasi.
- **k-anonymity** tetap 1 pada semua skenario (data hanya 150 baris). Generalisasi ke bulan atau kabupaten menurunkan jumlah grup kecil, tetapi tidak menghilangkannya.
- **Scaling** linear tidak mengubah bentuk sebaran (skewness tetap 1,507); parameter pada pemodelan harus dihitung dari data latih saja.

## Keluaran

| Berkas | Isi |
|---|---|
| `data/processed/event_transformed.csv` / `.parquet` | Data lengkap hasil transformasi |
| `data/processed/tiket_event_long.csv` | Total tiket per (event, asal), format long |
| `data/processed/tiket_event_wide.csv` | Total tiket per event, format wide |
| `data/processed/pendapatan_event_jenis_tiket_wide.csv` | Pendapatan per event menurut jenis tiket |
| `docs/mapping_kategori.json` | Mapping kategori, pra-proses, dan penanganan nilai tak dikenal |
| `docs/scaler_params.json` | Parameter min, max, mean, std (seluruh data dan data latih 80%) |
| `docs/catatan_transformasi.json` | Waktu, sumber, jumlah baris/kolom, kolom baru, langkah, asumsi |
| `reports/figures/*.png` | Tren tiket (ma7), tiket per event menurut asal, perbandingan scaling |

Parquet hanya dibuat jika `pyarrow` terpasang.

## Ketentuan tugas

- Notebook dijalankan dari awal sampai akhir (tanpa output = belum dikerjakan).
- Tidak ada API key di notebook.
- `data/raw` tidak ditimpa.
- Keterlambatan −10% per hari kerja.

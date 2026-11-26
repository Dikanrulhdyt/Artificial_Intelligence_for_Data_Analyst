# Workshop AI untuk Analis Data: Prediksi Churn Pelanggan

Portofolio hasil praktik workshop **Penerapan AI untuk Proses Data** (3 hari, 6 unit kompetensi). Studi kasusnya adalah prediksi churn pelanggan memakai **data sintetis** di Google Colab, mulai dari memasukkan dan memvalidasi data, menghubungkan model ke fungsi prediksi dan antarmuka Gradio, sampai merencanakan dan menjalankan perawatan (monitoring) solusi AI.

> Dikerjakan mengikuti kit workshop. Data, batch, dan template berasal dari kit penyelenggara dan tidak disertakan di repositori ini.

## Isi repositori

| File | Hari | Isi |
|---|---|---|
| `Input_dan_validasi_data.ipynb` | 1 | Pemasukan data CSV dan validasi dengan 6 aturan, pemisahan data valid dan karantina |
| `Integrasi_dan_instalasi_solusi_AI.ipynb` | 2 | Pipeline model churn, penyimpanan artefak dan metadata, fungsi prediksi, antarmuka Gradio |
| `app_hari2.py` | 2 | Kode aplikasi Gradio yang dapat dijalankan mandiri |
| `Perawatan_dan_monitoring_solusi_AI.ipynb` | 3 | Rencana perawatan, pemeriksaan tiga batch, penanganan insiden |
| `requirements_hari3.txt` | 3 | Daftar library untuk notebook Hari 3 |

## Ringkasan hasil

| Hari | Fokus | Hasil utama |
|---|---|---|
| 1 | Pemasukan dan validasi data | 20 baris dan 5 kolom dibaca; divalidasi dengan 6 aturan: **9 baris valid** dan **11 baris karantina** (data bermasalah dikarantina, tidak dihapus) |
| 2 | Integrasi dan instalasi solusi AI | Pipeline regresi logistik pada 160 baris (128 latih, 32 uji), **akurasi uji 0,781**; model disimpan bersama metadata, dihubungkan ke fungsi `predict_churn`, dan dipasang di antarmuka Gradio |
| 3 | Perawatan dan monitoring | Rencana perawatan 7 area; tiga batch diperiksa dengan ambang yang sama: **HIJAU, MERAH, HIJAU**; insiden `INC-H3-001` dicatat dan ditutup lewat verifikasi batch perbaikan |

Satu temuan yang dipelajari: pada batch bermasalah, akurasi hanya turun 0,06 (di bawah ambang 0,10), tetapi masalah tetap terdeteksi lewat pemeriksaan kualitas data (missing 5%, invalid 25%, 6 kategori kontrak asing) dan perubahan proporsi prediksi risiko tinggi (naik 60,21 poin). Monitoring tidak boleh hanya bergantung pada satu metrik.

## Peta unit kompetensi

| UK | Nama unit | Hari | Bagian praktik |
|---|---|---|---|
| UK 1 | Melakukan Pemasukan Data | 1 | Langkah 1–5 |
| UK 2 | Memastikan Validitas Data | 1 | Langkah 6–11 |
| UK 3 | Mengintegrasikan Komponen Solusi AI | 2 | Bagian B–F |
| UK 4 | Memasang Solusi AI | 2 | Bagian A dan G |
| UK 5 | Merencanakan Perawatan Solusi AI | 3 | Bagian A, B, D, F |
| UK 6 | Merawat Solusi AI | 3 | Bagian C, E, G–M |

## Cara menjalankan

1. Siapkan file data dan batch dari kit workshop (tidak disertakan di sini).
2. Buka notebook di Google Colab dan jalankan berurutan: Hari 1, Hari 2, lalu Hari 3. Hari 3 memakai model dan metadata yang dihasilkan notebook Hari 2.
3. Pasang library sesuai hari:
   - Hari 2: `pip install "scikit-learn<2" "gradio<7" joblib`
   - Hari 3: `pip install -r requirements_hari3.txt`
4. Aplikasi Hari 2 dapat dijalankan mandiri dengan `python app_hari2.py` (letakkan file model hasil notebook Hari 2 di folder yang sama).

Lingkungan Hari 2 yang tercatat saat praktik: Python 3.13.18, pandas 2.2.3, scikit-learn 1.6.1, joblib 1.6.0, gradio 6.31.0.

## Keterbatasan

- Semua data **sintetis**; ini lingkungan pilot, bukan produksi.
- Akurasi 78,1% dihitung dari 32 data uji, jadi hanya memeriksa bahwa sistem berfungsi, bukan kelayakan produksi.
- Ambang monitoring (missing ≤2%, invalid ≤1%, pergeseran ≤20%, perubahan risiko tinggi ≤15 poin, penurunan akurasi ≤0,10) adalah aturan latihan, bukan standar industri.
- Tautan Gradio `share=True` bersifat publik dan sementara; jangan dipakai dengan data nyata.
- File model `.joblib` hanya boleh dimuat dari sumber yang dipercaya.

## Penulis

Dika Nurul Hidayat · linkedin.com/in/dikanurulhidayat/
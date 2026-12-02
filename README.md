# TK-Analisis-Parenting

Analisis dinamika diskusi gaya parenting di media sosial berbahasa Indonesia: pemetaan topik, sentimen, dan tren temporal.

Repo ini berisi seluruh pipeline penelitian:

- **TK 2 – Pengumpulan dan persiapan data**: pengambilan post dari X API v2 (Full-Archive Search, hanya *Posts: Read*), labeling relevansi, dan preprocessing teks.
- **TK 3 – Analisis data**: descriptive analytics, topic modeling (BERTopic), analisis sentimen, dan analisis temporal.

## Pertanyaan Penelitian

1. **RQ1** - Apa saja topik utama terkait gaya parenting dalam diskusi pengguna?
2. **RQ2** - Bagaimana sentimen pengguna pada topik-topik tersebut?
3. **RQ3** - Bagaimana topik dan sentimen berubah dari waktu ke waktu?

## Ringkasan Dataset

| Aspek | Keterangan |
|---|---|
| Platform | X (Twitter), X API v2 Full-Archive Search |
| Periode | 1 Oktober 2025 – 30 September 2026 (12 bulan) |
| Bahasa | `lang:id`, tanpa retweet |
| Post dikumpulkan | 8.400 (700 per bulan) |
| Lolos labeling relevansi | 8.068 |
| Korpus topik (RQ1 & RQ3) | 7.356 setelah preprocessing; 7.026 setelah language filtering |
| Data yang dibagikan | Hanya ID post (`data/post_ids_YYYY-MM.csv`) |

Sesuai ketentuan X, dataset lengkap (teks post) tidak dipublikasikan di repo ini. Notebook hanya menampilkan sebagian kecil kutipan post sebagai contoh untuk interpretasi. Dataset dapat dibangun ulang (*rehydrate*) dari daftar ID menggunakan X API.

## Struktur Repository

```
sowang/
├── data/
│   ├── raw/                       # data asli API (tidak di-commit)
│   ├── interim/                  
│   ├── labeling/                 
│   ├── processed/                 
│   ├── external/                  
│   └── post_ids_YYYY-MM.csv       
├── logs/                          
├── notebook/
│   ├── 01_prepare_data.ipynb      # TK 2
│   ├── 02_labeling.ipynb          # TK 2
│   ├── 03_preprocess_1_3.ipynb    # TK 2
│   ├── 03_preprocess_2.ipynb      # TK 2
│   ├── 04_descriptive.ipynb       # TK 3
│   ├── 05_topic_modeling.ipynb    # TK 3
│   ├── 06_sentiment_analysis.ipynb# TK 3
│   └── 07_temporal_analysis.ipynb # TK 3
├── outputs/                       # cuplikan hasil analisis TK 3          
├── script/
│   ├── config.py
│   └── collect_data.py
├── .gitignore
├── README.md
└── requirements.txt
```

## Persiapan

```bash
python -m venv .venv
.venv\Scripts\activate            
pip install -r requirements.txt
```

Untuk pengumpulan data, buat file `.env` di root repo yang berisi token X API:

```
X_BEARER_TOKEN=isi_token_anda
```

Jika `.env` tidak ada, script akan meminta token secara interaktif.

## Tahap 1: Pengumpulan Data (TK 2)

Jalankan dari root repo.

```bash
python script/collect_data.py --dry-run       # lihat rencana query dan sel, gratis
python script/collect_data.py --smoke-test    # uji token dan query, 10 post (~$0.05)
python script/collect_data.py                 # Oktober 2025, 700 post (default)
python script/collect_data.py --month 2025-11 # bulan lain (rentang 2025-10 s/d 2026-09)

# versi lengkap: sekaligus simpan log hasil run, tinggal ganti bulan & tahun
python -u script/collect_data.py --month 2025-10 --yes | tee logs/run_2025-10.txt  
```

Opsi lain: `--target N` (jumlah post), `--yes` (lewati konfirmasi `YA`).

Jika proses terhenti (error, budget habis, Ctrl+C), jalankan perintah yang **sama** lagi. Script melanjutkan dari checkpoint.

### Strategi Pengumpulan

| Aspek | Strategi |
|---|---|
| Target | 700 post unik per bulan, `lang:id`, tanpa retweet |
| Pembagian keyword | 6 kelompok dengan prioritas; kelompok berikutnya mengeksklusi frasa kelompok sebelumnya (`-"frasa"`) sehingga tidak ada post di dua kelompok |
| Sebaran waktu | Bulan dipotong menjadi irisan waktu; kuota dibagi rata, jam akhir sel kelompok Umum diacak (seed tetap) |
| Duplikasi | Dedup berdasarkan ID dan teks yang dinormalisasi (URL, mention, tanda baca dibuang) |
| Kekurangan kuota | Kelompok langka yang kurang diisi oleh Umum, lalu oleh sisa irisan waktu yang belum dicari |
| Rate limit | 1 request per detik, 300 request per 15 menit per app; saat 429 menunggu `Retry-After`, lalu `x-rate-limit-reset`, lalu exponential backoff dengan jitter |
| Biaya | $0,005 per post yang dikembalikan API; budget lokal `BUDGET_USD` di `script/config.py` dan konfirmasi `YA` sebelum request berbayar |
| Data minimal | Tanpa `expansions` (tidak ada tagihan user/media); tidak menyimpan author |

### Pembagian kuota per bulan

| Kelompok | Kuota | Keyword | Peran |
|---|---|---|---|
| Umum | 350 | pola asuh, parenting, tipe parenting | RQ1 |
| Gentle / positive | 98 | gentle parenting, positive parenting, respectful parenting, pola asuh lembut | RQ2 |
| Otoriter / strict | 70 | pola asuh otoriter, authoritarian parenting, strict parenting, voc parenting | RQ2 |
| Demokratis / authoritative | 70 | pola asuh demokratis, authoritative parenting | RQ2 |
| Permisif | 63 | pola asuh permisif, permissive parenting, terlalu memanjakan anak | RQ2 |
| Lain | 49 | helicopter parenting, attachment parenting, intensive parenting | RQ2 |

Realisasinya, kelompok gaya parenting spesifik tidak mencapai kuota karena volume post-nya kecil (misalnya demokratis hanya 31 post dalam 12 bulan), sehingga kekurangannya diisi oleh kelompok Umum. Rincian per kelompok ada di `outputs/descriptive/group_quota_vs_actual.csv`.

### Kolom Data (`posts_YYYY-MM.csv`)

| Kolom | Keterangan |
|---|---|
| `month` | Bulan pengambilan (YYYY-MM) |
| `group` | Kelompok keyword tempat post diambil |
| `keyword` | Keyword yang muncul di teks (dilabeli lokal, gratis) |
| `id` | ID post |
| `created_at` | Waktu pembuatan post (UTC) |
| `lang` | Bahasa post (`in`, kode lama untuk Indonesia) |
| `text` | Teks post |
| `conversation_id` | ID percakapan |
| `like_count`, `reply_count`, `repost_count` | Metrik publik saat pengambilan |
| `collected_at` | Waktu pengambilan data (UTC) |

## Tahap 2: Persiapan Data (TK 2)

| Notebook | Deskripsi | Output |
|---|---|---|
| `01_prepare_data.ipynb` | Menggabungkan data per bulan dan memeriksa struktur, duplikasi, serta kualitas data awal. | `data/interim/` |
| `02_labeling.ipynb` | Melabeli relevansi post terhadap topik parenting (spam, promosi, penggunaan *parenting* non-literal dikeluarkan), dilanjutkan labeling manual sampel sebagai acuan evaluasi. | `data/labeling/` |
| `03_preprocess_1_3.ipynb` | Preprocessing untuk topic modeling dan analisis temporal (RQ1 & RQ3): normalisasi slang, tokenisasi, stopword, stemming, bigram, serta penandaan korpus. | `data/processed/RQ1&3/` |
| `03_preprocess_2.ipynb` | Preprocessing untuk analisis sentimen (RQ2). | `data/processed/RQ2/` |

## Tahap 3: Analisis Data (TK 3)

| Notebook | Deskripsi | Input | Output |
|---|---|---|---|
| `04_descriptive.ipynb` | Validasi data, alur penyaringan, kuota vs realisasi per kelompok keyword, pola temporal (bulan, hari, jam WIB), karakteristik konten (panjang teks, istilah, hashtag), dan distribusi engagement. | `data/processed/RQ1&3/`, `logs/` | `outputs/descriptive/` |
| `05_topic_modeling.ipynb` | Topic modeling dengan BERTopic (RQ1): eksperimen parameter, evaluasi (NPMI, topic diversity, outlier ratio), language detection dan filtering, labeling topik manual, serta ekspor topik per post. | `data/processed/RQ1&3/` | `outputs/topic_modeling/` |
| `06_sentiment_analysis.ipynb` | Analisis sentimen dan evaluasinya (RQ2). | `data/processed/RQ2/`, `outputs/topic_modeling/final/` | `outputs/sentiment/` |
| `07_temporal_analysis.ipynb` | Perubahan topik dan sentimen dari waktu ke waktu (RQ3). | `outputs/topic_modeling/final/`, `outputs/sentiment/` | `data/outputs/temporal/` |

Jalankan notebook sesuai urutan nomor. Notebook 06 dan 07 memakai hasil topic modeling, jadi `05_topic_modeling.ipynb` harus dijalankan lebih dulu.

### Menjalankan notebook

Lokal: aktifkan virtual environment, lalu buka notebook dari folder `notebook/` (Jupyter atau VS Code). Path input dan output dideteksi otomatis relatif terhadap root repo. Notebook juga dapat dijalankan di Google Colab dengan menyesuaikan variabel `ROOT` pada sel konfigurasi path.

Notebook 05 membutuhkan paket tambahan (BERTopic, sentence-transformers, UMAP, HDBSCAN, fastText langdetect) yang dipasang di awal notebook, dan sebaiknya dijalankan dengan GPU.

Checkpoint model BERTopic dan embedding berukuran besar (±1 GB) dan tidak di-commit. Notebook 05 akan membuatnya ulang saat dijalankan.

### Dependencies dan konfigurasi

Notebook mengasumsikan struktur file berikut tersedia setelah tahap analisis sebelumnya:

- `data/outputs/topic_modeling/final/topic_assignments.csv` dan `topic_summary.csv`, dihasilkan oleh `05_topic_modeling.ipynb`.
- `data/outputs/sentiment/sentiment_predictions.csv`, dihasilkan oleh `06_sentiment_analysis.ipynb`; minimal memiliki kolom `id` dan `sentiment`. Kolom `group` dan `sentiment_method` bersifat opsional.
- `data/outputs/topic_modeling/final/topic_assignments_full.csv` bersifat opsional dan hanya dipakai untuk membuat contoh post internal.

Notebook mendeteksi root project dengan mencari `topic_assignments.csv` dari direktori kerja saat ini ke direktori induknya. Jalankan dari root project atau folder `notebook/`. Jika deteksi otomatis tidak sesuai, atur environment variable `RQ3_ROOT` ke path root project sebelum membuka kernel notebook. Pastikan folder dan nama file input mengikuti daftar di atas.

### Langkah menjalankan

1. Selesaikan preprocessing data (`03_preprocess_1_3.ipynb`), lalu jalankan `05_topic_modeling.ipynb` dan `06_sentiment_analysis.ipynb` sesuai kebutuhan hingga file input tersedia.
2. Aktifkan virtual environment, lalu buka `notebook/07_temporal_analysis.ipynb` dengan Jupyter atau VS Code.
3. Jalankan seluruh sel notebook secara berurutan dari atas ke bawah. Notebook membuat folder output secara otomatis.

Contoh membuka Jupyter dari root repo:

```bash
.venv\Scripts\activate       # Windows
# source .venv/bin/activate    # macOS/Linux
jupyter notebook notebook/07_temporal_analysis.ipynb
```

### Output utama

| File | Isi |
|---|---|
| `outputs/descriptive/descriptive_summary.json` | Angka ringkasan dataset yang dikutip di laporan |
| `outputs/descriptive/data_funnel.csv` | Jumlah post di setiap tahap penyaringan |
| `outputs/descriptive/group_quota_vs_actual.csv` | Kuota vs realisasi per kelompok keyword |
| `outputs/descriptive/figures/` | Grafik deskriptif (alur data, distribusi bulanan, heatmap jam posting, istilah, engagement) |
| `outputs/topic_modeling/final/topic_assignments.csv` | Topik setiap post (`id`, `month`, `topic_id`, `topic_label`, status), dipakai untuk integrasi RQ2 dan RQ3 |
| `outputs/topic_modeling/final/topic_summary.csv` | Daftar topik, kata kunci, label, dan proporsinya |
| `outputs/topic_modeling/figures/` | Grafik distribusi topik, kata kunci, intertopic distance map, dan heatmap kemiripan topik |
| `data/outputs/temporal/figures/` | Grafik tren dan distribusi topik, tema, sentimen, kelompok kata kunci, serta skor sentimen topik per kuartal |
| `data/outputs/temporal/tables/` | Tabel penjelasan tren dan distribusi data |

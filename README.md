# Statify

**Statistics Without the Complexity**

Statify adalah aplikasi statistika berbasis web yang ringan, bertampilan modern, dan terinspirasi dari [jamovi](https://www.jamovi.org/). Seluruh aplikasi hanya **satu file HTML**: tanpa instalasi, tanpa server, tanpa internet. Cukup klik dua kali file `statify.html`, lalu aplikasi terbuka di browser.

![Tampilan Statify](docs/screenshot.png)

## Daftar isi

- [Fitur](#fitur)
- [Cara memakai](#cara-memakai)
- [Menjalankan dan membagikan](#menjalankan-dan-membagikan)
- [Metode perhitungan](#metode-perhitungan)
- [Validasi](#validasi)
- [Batasan](#batasan)
- [Struktur repositori](#struktur-repositori)
- [Dokumentasi kode untuk pemula](#dokumentasi-kode-untuk-pemula)
- [Berkontribusi](#berkontribusi)
- [Lisensi](#lisensi)

## Fitur

**Data**
- Tabel data bergaya spreadsheet: ketik langsung, tempel dari Excel (`Ctrl/⌘+V`), tambah kolom dan baris, ganti nama kolom.
- **Impor Excel** (`.xlsx`) dan **Impor CSV**. Bisa juga dengan menyeret file ke jendela aplikasi.
- **Ekspor CSV** dan **Ekspor Excel** (`.xlsx` dengan sheet *Data* dan *Deskriptif*).

**Analisis**

| Menu | Isi |
|---|---|
| Deskriptif | n, total, rata-rata, median, modus, simpangan baku, varians, galat baku, min, maks, rentang, skewness, kurtosis, Q1, Q3, IQR, desil D1 sampai D9, histogram dengan kurva normal, dan box plot |
| Normalitas | Uji Shapiro-Wilk dan Jarque-Bera, serta grafik Q-Q |
| Uji-t | Dua sampel independen (Student dan Welch), satu sampel, dan berpasangan. Hasilnya t, df, p, selisih rata-rata, CI 95%, dan d Cohen |
| Korelasi | Matriks korelasi Pearson dengan nilai r, p, dan n |
| Z-score | Z-score tiap data dan P(Z ≤ z), serta tombol untuk menambahkannya sebagai kolom data |
| Probabilitas | Distribusi normal (empat jenis peluang, kurva berarsir, dan pencarian nilai x dari peluang) serta distribusi binomial |

**Tampilan**
- Warna dan huruf dirancang agar nyaman dibaca: kontras tinggi, tombol besar, dan tombol **Huruf** untuk memperbesar tulisan (Normal, Besar, Sangat besar).
- **Mode gelap** dan mode terang.
- Ukuran tabel bisa diatur: **geser pembatas** antara tabel dan hasil (klik dua kali untuk mengembalikan), atau pilih **Tabel penuh**, **Bagi dua**, dan **Hasil penuh**.
- Responsif: bisa dipakai di laptop, tablet, dan HP.

**Privasi:** semua perhitungan dilakukan di browser Anda. Data **tidak pernah dikirim ke server mana pun**.

## Cara memakai

1. Buka `statify.html` di browser.
2. Masukkan data dengan salah satu cara berikut:
   - klik **Impor Excel** atau **Impor CSV**;
   - salin sel dari Excel, klik satu sel di tabel (atau sel judul kolom), lalu tempel;
   - ketik langsung di tabel;
   - klik **Contoh data** untuk mencoba.
3. Pilih analisis di menu atas (Deskriptif, Normalitas, Uji-t, dan seterusnya).
4. Centang variabel yang ingin dianalisis. Hasil langsung diperbarui saat data diubah.
5. Simpan dengan **Ekspor Excel** atau **Ekspor CSV**.

**Tips**
- Kolom dibaca sebagai angka jika sedikitnya 70% isinya angka. Koma desimal (`3,5`) dan titik desimal (`3.5`) sama-sama dikenali.
- Untuk uji-t dua sampel independen, siapkan satu kolom angka dan satu kolom kelompok yang berisi **tepat dua** nilai berbeda (misalnya `A` dan `B`).
- Setelah impor, pilihan variabel dan kolom kelompok diatur otomatis. Anda tetap bisa mengubahnya.

## Metode perhitungan

| Hal | Metode |
|---|---|
| Kuartil, desil, persentil | Interpolasi linear (sama seperti `PERCENTILE.INC` di Excel dan *type 7* di R) |
| Simpangan baku dan varians | Ditampilkan versi **sampel** (pembagi n − 1). Versi populasi dipakai untuk skewness, kurtosis, dan kurva normal pada histogram |
| Skewness dan kurtosis | Momen populasi. Kurtosis dilaporkan sebagai *excess* (normal = 0) |
| Distribusi normal | Fungsi `erf` pendekatan Abramowitz-Stegun (galat sekitar 1,5 × 10⁻⁷). Kebalikannya dicari dengan bisection |
| Distribusi t | Fungsi beta tak lengkap terregularisasi (continued fraction). p-value dua arah |
| Uji-t independen | Student (varians digabung) dan Welch (df Welch-Satterthwaite). d Cohen memakai SD gabungan |
| Uji-t berpasangan | Uji-t satu sampel pada selisih pasangan data yang lengkap |
| Korelasi | Pearson, dengan penghapusan baris yang tidak lengkap per pasangan variabel (*pairwise*). p-value dari statistik t dengan df = n − 2 |
| Shapiro-Wilk | Algoritma Royston (AS R94), untuk 3 ≤ n ≤ 5000 |
| Jarque-Bera | JB = n/6 × (S² + K²/4), p = exp(−JB/2) |
| Z-score | (x − rata-rata) / SD sampel |
| Binomial | Dihitung lewat logaritma faktorial supaya stabil untuk n besar (maks. 2000) |

## Validasi

Hasil perhitungan dibandingkan dengan pustaka `scipy` (Python) pada data uji. Selisih terbesar ada di sekitar 10⁻⁵ atau lebih kecil untuk:

- uji-t satu sampel dan dua sampel independen (Student dan Welch), termasuk nilai p dan kuantil t,
- korelasi Pearson beserta p-value,
- Shapiro-Wilk untuk n = 3 sampai 500, pada data normal maupun miring.

Uji-t berpasangan memakai fungsi yang sama dengan uji-t satu sampel (pada selisih data), sehingga tidak diuji terpisah. Impor dan ekspor `.xlsx` diuji dengan file buatan `openpyxl`. Untuk keperluan riset atau publikasi, tetap disarankan memverifikasi hasil penting dengan perangkat lunak statistik lain.

## Batasan

- Format `.xls` (Excel lama) belum bisa diimpor. Buka di Excel, lalu **Simpan sebagai `.xlsx`**.
- Impor Excel hanya membaca **lembar pertama**. Tanggal terbaca sebagai angka serial Excel.
- Belum tersedia: ANOVA, regresi, chi-square, uji non-parametrik, dan korelasi Spearman.
- Ekspor Excel baru memuat data dan statistik deskriptif. Hasil uji-t dan korelasi belum ikut diekspor.
- Uji-t independen hanya menerima kolom kelompok dengan tepat dua nilai.
- Tabel dirancang untuk data hingga beberapa ratus baris. Untuk data yang sangat besar, aplikasi desktop akan lebih cocok.

## Struktur repositori

```
statify/
├── statify.html               
├── README.md               
├── LICENSE                   
└── docs/
    └── screenshot.png      
```

## Berkontribusi

Saran dan perbaikan sangat diterima.
Ide pengembangan berikutnya: ANOVA, regresi linear, chi-square, korelasi Spearman, ekspor hasil analisis ke Excel, dan dukungan impor `.xls`.

## Lisensi

Dirilis dengan lisensi [MIT](LICENSE). Statify adalah proyek independen dan tidak berafiliasi dengan jamovi.

# Penjelasan Fungsi Statify (untuk pemula)

Dokumen ini menjelaskan **isi file `index.html` bagian demi bagian**, dengan bahasa sederhana. Kamu tidak perlu sudah jago pemrograman. Cukup baca pelan-pelan, sambil membuka `index.html` di editor teks (misalnya VS Code) dan mencari nama fungsinya dengan `Ctrl+F`.

## Daftar isi

1. [Bekal dasar: istilah JavaScript yang dipakai](#1-bekal-dasar-istilah-javascript-yang-dipakai)
2. [Peta isi file](#2-peta-isi-file)
3. [Bagaimana aplikasi bekerja (alur besar)](#3-bagaimana-aplikasi-bekerja-alur-besar)
4. [Tiga variabel paling penting](#4-tiga-variabel-paling-penting)
5. [Fungsi bantu umum](#5-fungsi-bantu-umum)
6. [Fungsi matematika dan statistik](#6-fungsi-matematika-dan-statistik)
7. [Fungsi tabel data](#7-fungsi-tabel-data)
8. [Fungsi impor file](#8-fungsi-impor-file)
9. [Fungsi ekspor file](#9-fungsi-ekspor-file)
10. [Fungsi grafik](#10-fungsi-grafik)
11. [Fungsi analisis (yang menampilkan hasil)](#11-fungsi-analisis-yang-menampilkan-hasil)
12. [Fungsi probabilitas](#12-fungsi-probabilitas)
13. [Fungsi pengatur tampilan dan kendali](#13-fungsi-pengatur-tampilan-dan-kendali)
14. [Cara menambah analisis baru](#14-cara-menambah-analisis-baru)
15. [Glosarium statistik](#15-glosarium-statistik)
16. [Tips mencari kesalahan](#16-tips-mencari-kesalahan)

---

## 1. Bekal dasar: istilah JavaScript yang dipakai

| Istilah | Artinya | Contoh di Statify |
|---|---|---|
| **Fungsi** | Kumpulan perintah yang diberi nama, seperti resep. Dipanggil dengan menulis namanya diikuti tanda kurung. | `mean([1,2,3])` mengembalikan `2` |
| **Parameter / masukan** | Bahan yang diberikan ke fungsi. | `[1,2,3]` pada contoh di atas |
| **Mengembalikan (`return`)** | Hasil yang diberikan fungsi setelah selesai. | `mean` mengembalikan rata-rata |
| **`const` dan `let`** | Membuat "kotak" bernama untuk menyimpan nilai. `const` tidak boleh diganti isinya, `let` boleh. | `let A='d'` |
| **Array** | Daftar nilai berurutan, ditulis dengan `[ ]`. Nomor urut dimulai dari **0**. | `[72, 85, 90]` |
| **Objek** | Kumpulan data berlabel, ditulis dengan `{ }`. | `{n:'Skor', v:[]}` |
| **Set** | Daftar yang tidak boleh berisi nilai kembar. | `O.d` (variabel yang dicentang) |
| **Fungsi panah** | Cara singkat menulis fungsi: `x => x*2` artinya "ambil x, kembalikan x kali 2". | `const mean=a=>...` |
| **Template string** | Teks dalam tanda `` ` `` yang boleh menyisipkan nilai dengan `${ }`. Dipakai untuk membuat potongan HTML. | `` `<td>${f(x)}</td>` `` |
| **`.map(...)`** | Mengubah tiap elemen array menjadi sesuatu yang lain. | `[1,2,3].map(x=>x*2)` menjadi `[2,4,6]` |
| **`.filter(...)`** | Memilih elemen array yang memenuhi syarat. | `[1,2,3].filter(x=>x>1)` menjadi `[2,3]` |
| **`.reduce(...)`** | Menggabungkan semua elemen array menjadi satu nilai (misalnya dijumlahkan). | dipakai di `mean` |
| **DOM** | "Pohon" halaman web yang bisa diubah lewat JavaScript. | `$('#res').innerHTML = ...` mengganti isi kotak hasil |
| **Event** | Kejadian yang ditunggu, misalnya klik atau ketikan. | `onclick`, `onchange`, `oninput` |

Satu istilah lagi: **`$('#res')`** adalah singkatan buatan sendiri untuk "cari elemen di halaman yang `id`-nya `res`". Tanda `#` berarti mencari berdasarkan `id`.

---

## 2. Peta isi file

File `index.html` terdiri dari tiga lapis. Semuanya ada dalam satu file supaya mudah dibagikan.

| Bagian | Isinya | Tanda di file |
|---|---|---|
| **HTML** | Kerangka halaman: judul, menu, tombol, kotak tabel, kotak hasil | `<header>`, `<div class="bar">`, `<main>` |
| **CSS** | Gaya tampilan: warna, ukuran huruf, bentuk tombol | di dalam `<style> ... </style>` |
| **JavaScript** | Otak aplikasi: semua perhitungan dan perilaku | di dalam `<script> ... </script>` |

Di dalam bagian JavaScript, kode disusun berurutan dengan komentar pembatas `/* ---------- ... ---------- */`:

1. Pengaturan awal dan fungsi bantu
2. **Matematika** (statistik dan distribusi)
3. **Tabel data** (menggambar dan mengedit tabel)
4. **Ekspor** (CSV dan Excel)
5. **Grafik** (histogram, box plot)
6. **Analisis** (Deskriptif, Uji-t, Korelasi, Z-score)
7. **Normalitas** (Shapiro-Wilk, grafik Q-Q)
8. **Probabilitas** (normal dan binomial)
9. **Ukuran tabel** (pembatas geser dan tampilan penuh)
10. **Kendali tampilan** (menu, tema, ukuran huruf)

Bagian impor file berada tepat setelah bagian tabel data.

---

## 3. Bagaimana aplikasi bekerja (alur besar)

```
 Kamu mengetik / menempel / mengimpor data
                │
                ▼
   disimpan di variabel  C  (daftar kolom)
                │
                ▼
         refresh()  ──►  opts()  menggambar pilihan variabel
                │
                └──────►  res()   memanggil fungsi analisis yang aktif
                                   (rD, rN, rT, rR, rZ)
                                        │
                                        ▼
                             menyusun potongan HTML
                             (tabel hasil + grafik)
                                        │
                                        ▼
                         dipasang ke kotak  #res  di layar
```

Intinya: **data disimpan di satu tempat (`C`)**. Setiap kali data atau pilihan berubah, aplikasi menghitung ulang dan menggambar ulang hasilnya. Tidak ada tombol "Hitung" karena hasil selalu mengikuti data.

---

## 4. Tiga variabel paling penting

### `C` : isi tabel

`C` adalah daftar kolom. Setiap kolom berbentuk objek dengan nama (`n`) dan nilai-nilainya (`v`). **Semua nilai disimpan sebagai teks**, lalu diubah menjadi angka saat dihitung.

```js
C = [
  { n: 'Kelas',     v: ['A', 'B', 'A'] },
  { n: 'Nilai UTS', v: ['72', '85', '90'] },
]
```

Cara membaca: `C[1].n` adalah `'Nilai UTS'`, dan `C[1].v[0]` adalah `'72'` (baris pertama, kolom kedua). Ingat nomor urut dimulai dari 0.

### `A` : analisis yang sedang dibuka

Satu huruf: `'d'` Deskriptif, `'n'` Normalitas, `'t'` Uji-t, `'r'` Korelasi, `'z'` Z-score, `'p'` Probabilitas.

### `O` : pilihan pengguna di panel opsi

```js
O = {
  d: Set{...},   // kolom yang dicentang di Deskriptif
  n: Set{...},   // kolom yang dicentang di Normalitas
  r: Set{...},   // kolom yang dicentang di Korelasi
  t: { k:'i', y:0, g:1, y2:1, mu:'0' },  // pengaturan Uji-t
  z: 0           // kolom yang dipilih di Z-score
}
```

Angka di dalamnya adalah **nomor kolom** (indeks di `C`), bukan nama kolom. Pada `O.t`: `k` jenis uji (`i` independen, `s` satu sampel, `p` berpasangan), `y` variabel terikat, `g` kolom kelompok, `y2` variabel kedua (berpasangan), `mu` nilai uji μ₀.

---

## 5. Fungsi bantu umum

| Fungsi | Tugas | Contoh |
|---|---|---|
| `$(selektor)` | Mencari satu elemen di halaman. | `$('#msg')` |
| `esc(teks)` | Mengamankan teks sebelum dimasukkan ke HTML (mengganti `&`, `<`, `>`). Penting agar nama kolom seperti `a<b` tidak merusak tampilan. | `esc('a<b')` menjadi `a&lt;b` |
| `f(angka, desimal=4)` | Memformat angka dengan gaya Indonesia: koma sebagai desimal, titik sebagai pemisah ribuan, maksimal 4 desimal. Angka tidak valid (NaN) ditampilkan `–`. | `f(1234.5678)` menjadi `1.234,5678` |
| `fp(p)` | Memformat nilai p. Jika p < 0,001 ditulis `< 0,001`. | `fp(0.0004)` menjadi `< 0,001` |
| `num(teks)` | Mengubah teks menjadi angka. Koma desimal diterima. Kosong atau bukan angka menghasilkan `null`. | `num('3,5')` menjadi `3.5`, `num('abc')` menjadi `null` |
| `blank()` | Membuat tabel kosong awal: tiga kolom `V1`, `V2`, `V3`. | dipakai saat aplikasi dibuka dan saat **Hapus data** |
| `N(j)` | Mengambil **semua angka** dari kolom nomor `j` (sel kosong atau teks dilewati). | `N(1)` menjadi `[72,85,90]` |
| `isNum(j)` | Mengecek apakah kolom `j` dianggap kolom angka. Syaratnya: ada isi, dan minimal 70% isinya angka. | `isNum(0)` salah untuk kolom `Kelas` |
| `nr()` | Menghitung jumlah baris yang berisi data. | dipakai untuk ekspor dan pesan "Belum ada data" |

---

## 6. Fungsi matematika dan statistik

Bagian ini murni perhitungan, tidak menyentuh tampilan. Fungsi-fungsi di sini yang dipanggil oleh fungsi analisis.

### 6.1 Ukuran dasar

**`mean(a)`** : rata-rata. Menjumlahkan semua nilai lalu membagi dengan banyaknya.
`mean([2,4,6])` menjadi `4`.

**`vr(a)`** : varians **sampel**. Rumus: jumlah kuadrat selisih tiap nilai dari rata-rata, dibagi (n − 1).
`vr([2,4,6])` menjadi `4`.

**`pct(s, p)`** : persentil. `s` harus sudah **terurut naik**, `p` antara 0 dan 1 (0,25 untuk kuartil 1).
Cara kerja (interpolasi linear, sama seperti Excel dan R): hitung posisi `h = (n−1) × p`. Jika `h` jatuh di antara dua data, nilainya diambil proporsional di antara keduanya.
Contoh: data terurut `[10,20,30,40]`, `pct(s, .5)` = posisi 1,5 → di tengah antara 20 dan 30 → `25`.

**`stats(d)`** : fungsi "pabrik statistik". Menerima daftar angka `d`, mengembalikan satu objek berisi banyak hasil:

| Nama di objek | Arti |
|---|---|
| `n`, `sum`, `m` | banyak data, jumlah, rata-rata |
| `s` | data yang sudah diurutkan |
| `vs`, `sd`, `vp`, `sp` | varians sampel, SD sampel, varians populasi, SD populasi |
| `modus` | daftar nilai modus (kosong jika tidak ada nilai yang berulang) |
| `min`, `max`, `med` | minimum, maksimum, median |
| `q1`, `q3` | kuartil 1 dan 3 |
| `skew`, `kurt` | skewness dan kurtosis (excess) |
| `se` | galat baku rata-rata = SD / akar n |

Contoh pemakaian: `stats([72,85,90]).m` memberi rata-rata.

### 6.2 Distribusi normal

**`erf(x)`** : fungsi galat (*error function*), bahan dasar untuk menghitung peluang normal. Memakai pendekatan Abramowitz-Stegun yang akurat sekitar 7 desimal.

**`cdf(z)`** : peluang kumulatif normal baku, yaitu P(Z ≤ z). Rumus: `0,5 × (1 + erf(z / akar 2))`.
`cdf(1.96)` ≈ `0.975`.

**`pdf(z)`** : tinggi kurva lonceng normal baku di titik z. Dipakai untuk menggambar kurva.

**`inv(p)`** : kebalikan `cdf`. Diberi peluang `p`, mencari nilai z-nya. Caranya dengan *bisection*: menebak di tengah-tengah rentang, mempersempit rentang separuh demi separuh sampai ketemu.
`inv(0.95)` ≈ `1.6449`.

### 6.3 Distribusi t (untuk uji-t dan korelasi)

Distribusi t lebih rumit, jadi dibangun dari beberapa fungsi kecil:

| Fungsi | Tugas |
|---|---|
| `lg(x)` | Logaritma fungsi gamma (pendekatan Lanczos). Bahan baku untuk menghitung "faktorial" bilangan pecahan. |
| `bcf(a,b,x)` | Pecahan berlanjut (*continued fraction*) yang dipakai untuk menghitung fungsi beta tak lengkap. |
| `ibeta(x,a,b)` | Fungsi beta tak lengkap terregularisasi. Inilah mesin utama di balik peluang distribusi t. |
| `tcdf(t, df)` | Peluang kumulatif distribusi t, P(T ≤ t). |
| `tinv(df)` | Nilai t kritis untuk selang kepercayaan 95% (kuantil 97,5%), dicari dengan bisection. |

Kamu tidak perlu menghafal ini. Cukup tahu: **`ibeta` dipakai untuk menghitung nilai p dua arah** dengan rumus `p = ibeta(df / (df + t²), df/2, 0,5)`.

### 6.4 Uji statistik

**`rowT(nama, t, df, selisih, se, d)`** : menyusun **satu baris hasil uji-t** dari angka-angka yang sudah dihitung. Menghitung nilai p dan batas bawah/atas selang kepercayaan 95% (`selisih ± t kritis × se`). Mengembalikan objek `{name, t, df, p, diff, lo, hi, d}`.

**`one(a, mu)`** : uji-t **satu sampel**. Membandingkan rata-rata data `a` dengan nilai `mu`.
Rumus: `t = (rata-rata − mu) / (SD / akar n)`, `df = n − 1`, `d Cohen = (rata-rata − mu) / SD`.
Uji-t **berpasangan** memakai fungsi yang sama, hanya saja datanya adalah **selisih** pasangan data dan `mu = 0`.

**`indep(a, b)`** : uji-t **dua sampel independen**. Mengembalikan **dua baris**: Student dan Welch.

| | Student | Welch |
|---|---|---|
| Asumsi | varians kedua kelompok sama | varians boleh berbeda |
| Galat baku | `sp × akar(1/n1 + 1/n2)` dengan `sp` SD gabungan | `akar(s1²/n1 + s2²/n2)` |
| df | `n1 + n2 − 2` | rumus Welch-Satterthwaite (biasanya pecahan) |

Jika kedua baris memberi kesimpulan yang sama, tenang. Jika berbeda, lebih aman memakai **Welch**.

**`cor(x, y)`** : korelasi **Pearson** antara dua daftar angka yang sama panjang. Mengembalikan `{r, n, p}`.
Rumus: `r = jumlah((x − mx)(y − my)) / akar(jumlah((x − mx)²) × jumlah((y − my)²))`. Lalu `t = r × akar((n−2) / (1−r²))` dan p dihitung dari distribusi t dengan df = n − 2.
Nilai `r` di antara −1 dan +1: mendekati ±1 berarti hubungan linear kuat, mendekati 0 berarti lemah.

**`swilk(x)`** : uji normalitas **Shapiro-Wilk** (algoritma Royston AS R94). Mengembalikan `{w, p}` atau `null` jika data kurang dari 3 atau lebih dari 5000, atau semua nilainya sama.
Garis besar: data diurutkan, dibandingkan dengan nilai yang *diharapkan* jika data benar-benar normal. `W` mendekati 1 berarti data mirip normal. Lalu `W` diubah menjadi nilai p.

---

## 7. Fungsi tabel data

**`grid()`** : **menggambar ulang seluruh tabel** dari `C`. Membuat tabel HTML dengan sel yang bisa diedit (`contenteditable`). Minimal 30 baris selalu tampil.

**`put(baris, sel)`** : menaruh data hasil tempel (*paste*) ke dalam `C`, dimulai dari sel yang sedang diklik. Aturan khusus: jika kamu menempel ke **sel judul kolom** dan baris pertama data semuanya teks, baris itu dipakai sebagai **nama kolom**. Kolom baru dibuat otomatis jika data lebih lebar dari tabel.

**Penjaga kejadian pada tabel** (ditulis dengan `addEventListener`, bukan fungsi bernama):

| Kejadian | Yang terjadi |
|---|---|
| `paste` | Mengambil teks dari clipboard, memecahnya per baris dan per tab (format Excel), lalu memanggil `put`, `grid`, `refresh`. |
| `input` | Setiap kali kamu mengetik di sel, nilainya langsung disimpan ke `C`, lalu `schedule()` menjadwalkan perhitungan ulang. |
| `keydown` | Tombol **Enter** memindahkan kursor ke sel di bawahnya. |

**`setTable(baris)`** : **mengganti seluruh isi tabel** dengan data baru (dipakai saat impor). Langkah-langkahnya:
1. Membuang baris yang kosong.
2. Mengecek apakah baris pertama adalah judul (semua selnya teks). Jika ya, dipakai sebagai nama kolom. Jika tidak, kolom dinamai `V1`, `V2`, dan seterusnya.
3. Mengisi `C`.
4. Mengosongkan pilihan variabel lama, memanggil `autoPick()`, `grid()`, lalu `refresh()`.

**`autoPick()`** : memilih pengaturan awal yang masuk akal setelah data baru masuk.
- Kolom kelompok uji-t: kolom **bukan angka** yang punya tepat **dua** nilai berbeda (misalnya `A` dan `B`).
- Variabel terikat: kolom angka pertama yang bukan kolom kelompok.
- Variabel kedua (berpasangan): kolom angka berikutnya.
- Kolom Z-score: kolom angka pertama.

**Tombol toolbar** (ditulis sebagai `onclick`):

| Tombol | Yang dilakukan |
|---|---|
| Contoh data | Mengisi `C` dengan 4 kolom contoh (Kelas, Nilai UTS, Nilai UAS, Jam belajar). |
| + Kolom | Menambah satu kolom kosong di ujung kanan. |
| + Baris | Menambah 10 baris kosong. |
| Hapus data | Mengembalikan tabel ke kondisi kosong awal (`blank()`). |

---

## 8. Fungsi impor file

Impor **CSV** itu mudah karena isinya teks biasa. Impor **Excel (.xlsx)** lebih rumit karena `.xlsx` sebenarnya adalah **file ZIP berisi beberapa file XML**. Karena Statify tidak memakai pustaka luar, kita membaca ZIP-nya sendiri.

**`say(teks)`** : menampilkan pesan singkat di pojok kanan toolbar (misalnya "Excel dibaca: lembar ...").

**`inflate(data)`** : membuka kompresi data. Memakai `DecompressionStream('deflate-raw')`, kemampuan bawaan browser modern.

**`unzip(buffer)`** : membaca isi file ZIP.
1. Mencari "catatan akhir" ZIP (tanda `0x06054b50`) dari belakang file.
2. Dari sana membaca **daftar isi** ZIP (nama tiap file di dalamnya, ukuran, dan lokasinya).
3. Mengembalikan objek yang bisa dipanggil per nama file untuk mengeluarkan isinya (dibuka kompresinya hanya jika diperlukan).

**`readXlsx(buffer)`** : membaca file Excel menjadi tabel teks.
1. Membuka ZIP dengan `unzip`.
2. Membaca `workbook.xml` untuk mencari **lembar pertama** dan di file mana datanya disimpan.
3. Membaca `sharedStrings.xml`, yaitu "kamus" teks. Excel menyimpan teks yang berulang sekali saja di kamus, lalu sel hanya menyimpan nomor kamusnya.
4. Membaca setiap sel (`<c>`): alamat sel seperti `B3` diubah menjadi nomor kolom dan baris; isi sel diambil sesuai jenisnya (teks kamus, teks langsung, angka, benar/salah).
5. Angka dibulatkan ke 12 digit signifikan agar `0.30000000000000004` tampil sebagai `0.3`.
6. Mengembalikan `{ name, rows }`: nama lembar dan baris-barisnya.

**`imp(file)`** : pintu masuk semua impor.
- Berakhiran `.xlsx` atau `.xlsm`: `readXlsx` lalu `setTable`.
- Berakhiran `.xls` (format lama): menampilkan pesan agar disimpan ulang sebagai `.xlsx`.
- Lainnya (CSV/teks): mendeteksi pemisah otomatis (tab, titik koma, atau koma), memecah baris, lalu `setTable`.
- Jika gagal, menampilkan pesan error ramah, bukan layar kosong.

Tombol **Impor Excel** dan **Impor CSV** serta fitur **seret file ke jendela** semuanya berakhir di `imp`.

---

## 9. Fungsi ekspor file

**`dl(blob, namaFile)`** : memicu unduhan. Membuat tautan tersembunyi ke data, mengkliknya lewat kode, lalu membersihkannya.

**`dataRows()`** : mengubah isi tabel menjadi daftar baris (baris pertama = nama kolom). Sel yang berisi angka disimpan sebagai **angka asli**, bukan teks, supaya di Excel bisa dihitung.

**Ekspor CSV** (`#bx`) : menyusun teks CSV dengan **titik koma (;)** sebagai pemisah dan koma sebagai desimal, ditambah penanda BOM di awal. Pilihan ini membuat file langsung terbaca benar di Excel berbahasa Indonesia.

**`L(j)`** : mengubah nomor kolom menjadi huruf Excel: 0 menjadi `A`, 1 menjadi `B`, 26 menjadi `AA`.

**`crc(data)`** (dan tabel `T`) : menghitung **CRC-32**, semacam "sidik jari" data yang diwajibkan format ZIP agar isi file bisa diperiksa keutuhannya.

**`zip(daftarFile)`** : membuat file ZIP dari daftar `[nama, isi]`. Statify memakai mode **tanpa kompresi** (*stored*) supaya kodenya sederhana. Untuk data statistik berukuran kecil, perbedaannya tidak terasa.

**`sheet(baris)`** : mengubah daftar baris menjadi XML satu lembar Excel. Angka ditulis sebagai angka, teks sebagai teks.

**`DK`** : daftar pasangan `[nama statistik, cara menghitungnya]` yang dipakai di tabel Deskriptif **dan** di sheet *Deskriptif* hasil ekspor. Satu daftar untuk dua keperluan, jadi tabel di layar dan di Excel selalu sama.

**Ekspor Excel** (`#be`) : merakit file `.xlsx`. File `.xlsx` wajib memuat beberapa file XML kecil (daftar jenis isi, relasi, buku kerja, dan lembar-lembarnya). Fungsi ini menyusunnya satu per satu dengan `zip`. Hasilnya dua sheet: **Data** dan **Deskriptif**.

---

## 10. Fungsi grafik

Semua grafik digambar sebagai **SVG** (gambar berbasis kode), bukan gambar bitmap, jadi tajam di ukuran apa pun dan tidak butuh pustaka grafik.

**`axis(...)`** : menggambar sumbu: angka-angka di bawah (sumbu x), garis bantu dan angka di kiri (sumbu y).

**`plot(a)`** : menggambar **histogram + kurva normal + box plot** untuk daftar angka `a`.
1. Menentukan jumlah kelas dengan **aturan Sturges**: `1 + log₂(n)` (minimal 4, maksimal 30).
2. Menghitung berapa data jatuh di tiap kelas, lalu menggambar batang.
3. Menggambar **kurva normal** dengan rata-rata dan SD data, diskalakan ke "jumlah data" supaya sebanding dengan tinggi batang.
4. Menggambar **box plot** di bawahnya: kotak dari Q1 ke Q3, garis kuning di median, "kumis" sampai data terjauh yang masih dalam 1,5 × IQR, dan lingkaran untuk **outlier** di luar kumis.

**`qq(a)`** : menggambar **grafik Q-Q** (*quantile-quantile*). Setiap titik membandingkan nilai data yang terurut dengan nilai yang diharapkan jika data normal. **Jika titik-titik mengikuti garis lurus, data mendekati normal.** Titik yang melengkung atau menjauh di ujung menandakan data miring atau berekor panjang.

---

## 11. Fungsi analisis (yang menampilkan hasil)

Fungsi berawalan **`r`** (singkatan *result*) menyusun hasil dalam bentuk HTML. Fungsi `res()` memilih mana yang dipanggil berdasarkan `A`.

### Pembangun tampilan

| Fungsi | Tugas |
|---|---|
| `tb(judulKolom, baris)` | Membuat **tabel hasil** HTML dari daftar judul dan daftar baris. |
| `bx(judul, isi)` | Membungkus isi dalam **kartu** putih bergaris dengan judul. |
| `msg(teks)` | Kartu berisi satu pesan (misalnya "Pilih minimal satu variabel numerik"). |
| `chips(k)` | Membuat deretan **kotak centang** nama kolom angka untuk analisis `k`. |
| `sel(k, semua)` | Membuat **menu pilihan** (dropdown) nama kolom. Jika `semua` benar, kolom teks ikut ditampilkan. |
| `opts()` | Menggambar **panel opsi** di atas hasil, sesuai analisis yang aktif. |
| `res()` | Memilih fungsi analisis yang cocok, menjalankannya, dan memasang hasilnya. Jika belum ada data, menampilkan pesan "Belum ada data". Jika perhitungan gagal (data kurang), menampilkan pesan ramah, bukan error. |

### `rD()` : Deskriptif

Mengambil kolom yang dicentang, menghitung `stats()` untuk masing-masing, lalu menyusun tabel dengan **satu baris per statistik** dan **satu kolom per variabel** (mirip jamovi). Baris-barisnya berasal dari daftar `DK`. Jika kotak **Grafik** dicentang, di bawahnya ditambahkan `plot()` untuk tiap variabel.

### `rN()` : Normalitas

Untuk tiap variabel (minimal 3 data): menghitung `swilk()` dan **Jarque-Bera**.

Jarque-Bera: `JB = n/6 × (skewness² + kurtosis²/4)`. Nilai p-nya `exp(−JB/2)`.

Kesimpulan di kolom terakhir:
- p ≥ 0,05 → **Normal** (tidak ada bukti data menyimpang dari normal).
- p < 0,05 → **Tidak normal**.

Kesimpulan memakai Shapiro-Wilk sebagai uji utama. Jika kotak **Grafik Q-Q** dicentang, `qq()` ditambahkan per variabel.

### `rT()` : Uji-t

Bercabang menurut `O.t.k`:

| Jenis | Data yang dipakai | Fungsi hitung |
|---|---|---|
| Satu sampel (`s`) | satu kolom, dibandingkan dengan μ₀ | `one(a, mu)` |
| Berpasangan (`p`) | dua kolom; hanya baris yang **kedua selnya terisi** yang dipakai; dihitung selisihnya | `one(selisih, 0)` |
| Independen (`i`) | satu kolom angka + satu kolom kelompok; data dipisah per kelompok | `indep(a, b)` |

Untuk jenis independen, kolom kelompok harus punya **tepat dua** nilai berbeda; jika tidak, muncul pesan penjelasan. Di bawah tabel ada kalimat kesimpulan otomatis (signifikan atau tidak pada α = 0,05), lalu kartu statistik deskriptif tiap kelompok.

### `rR()` : Korelasi

Untuk setiap pasangan variabel yang dicentang, mengumpulkan baris yang **kedua nilainya ada** (*pairwise*), lalu memanggil `cor()`. Hasilnya matriks: tiap sel memuat `r`, `p`, dan `n`. Sel yang signifikan diberi warna tebal. Diagonal (variabel dengan dirinya sendiri) diisi `—`.

### `zs()`, `rZ()`, `addZ()` : Z-score

- `zs()` menghitung rata-rata, SD sampel, dan z untuk kolom terpilih. **Z-score** = `(nilai − rata-rata) / SD`: menyatakan seberapa jauh sebuah nilai dari rata-rata, dihitung dalam satuan SD.
- `rZ()` menampilkan tabel No, Nilai, Z-score, dan P(Z ≤ z). Nilai dengan |z| > 2 diberi warna kuning sebagai tanda "tidak biasa".
- `addZ()` membuat **kolom baru** `Z_namaKolom` di tabel data berisi z-score tiap baris (sel kosong tetap kosong).

---

## 12. Fungsi probabilitas

Bagian ini berbeda dari analisis lain: kotaknya **dibuat sekali saja** dan tidak ikut digambar ulang saat data berubah, supaya angka yang sedang kamu ketik tidak hilang.

**`initP()`** : membangun kotak kalkulator (normal dan binomial) dan memasang penjaga ketikan.

**`V(id)`** : membaca isian dengan `id` tertentu dan mengubahnya menjadi angka (koma desimal diterima).

**`drawP()`** : kalkulator **distribusi normal**.
1. Membaca μ (rata-rata), σ (simpangan baku), serta a dan b.
2. Mengubah ke z: `z = (x − μ) / σ`.
3. Menghitung peluang menurut jenis yang dipilih:

| Jenis | Rumus |
|---|---|
| P(X ≤ a) | `cdf(za)` |
| P(X ≥ a) | `1 − cdf(za)` |
| P(a ≤ X ≤ b) | `cdf(zb) − cdf(za)` |
| P(X ≤ a atau X ≥ b) | `cdf(za) + 1 − cdf(zb)` |

4. Menggambar kurva lonceng dengan **area berarsir** sesuai peluang tersebut.
5. Menghitung kebalikannya: **nilai x untuk peluang tertentu** (`x = μ + inv(p) × σ`).

Tombol **Ambil dari kolom data** mengisi μ dan σ dari kolom yang dipilih di menu Z-score.

**`bino()`** : kalkulator **distribusi binomial**, yaitu peluang mendapat tepat `k` keberhasilan dalam `n` percobaan dengan peluang berhasil `p` per percobaan.
Rumus: `P(X = k) = C(n,k) × p^k × (1−p)^(n−k)`.
Karena `C(n,k)` bisa sangat besar, penghitungan dilakukan **lewat logaritma** supaya tidak meluap. Hasilnya: P(X = k), P(X ≤ k), P(X ≥ k), rata-rata `np`, dan SD `akar(np(1−p))`. Batas n adalah 2000.

---

## 13. Fungsi pengatur tampilan dan kendali

**`fixSel()`** : menjaga pilihan variabel tetap valid. Dipanggil setiap data berubah.
- Membuang pilihan kolom yang sudah tidak ada atau bukan angka lagi.
- Jika pilihan Deskriptif, Normalitas, atau Korelasi kosong, **memilih semua kolom angka**.
- Memastikan pengaturan Uji-t dan Z-score menunjuk kolom yang ada.

**`refresh()`** : "tombol segarkan". Menjalankan `fixSel()`, `opts()`, dan `res()`, lalu memperbarui teks "n kolom · n baris".

**`schedule()`** : menunda `refresh()` selama 0,3 detik sejak ketikan terakhir. Tanpa ini, setiap huruf yang diketik langsung memicu perhitungan penuh dan terasa berat. Dengan penundaan, perhitungan hanya jalan saat kamu berhenti mengetik sejenak. Teknik ini disebut *debounce*.

**`nav(a)`** : berpindah menu analisis: mengubah `A`, menyorot tab yang aktif, memperbarui panel opsi dan hasil, dan (khusus Probabilitas) menampilkan kotak kalkulator.

**Penjaga panel opsi** (`$('#opt').onchange`): saat kamu mencentang variabel atau mengganti menu pilihan, perubahan dicatat ke `O` lalu hasil digambar ulang. Jika kamu mengganti **jenis uji-t**, panel opsi ikut digambar ulang karena isinya berbeda.

**Ukuran tabel dan hasil**
- `setView(v)` mengatur tampilan: `'table'` (tabel penuh), `'split'` (bagi dua), `'result'` (hasil penuh). Caranya menambah atau mencabut kelas CSS pada `<main>`.
- **Pembatas geser** (`#split`): saat kamu menahan dan menggeser, posisi pointer dibaca dan disimpan sebagai variabel CSS `--gw` (lebar tabel) atau `--gh` (tinggi tabel pada layar sempit). Klik dua kali mengembalikan ke ukuran awal. Tombol panah keyboard juga bisa dipakai (pembatas bisa difokus dengan `Tab`).

**Tema dan ukuran huruf**
- Tombol **Mode gelap/terang** mengubah atribut `data-theme` pada halaman. Semua warna diatur lewat variabel CSS (`--bg`, `--tx`, `--ac`, dan seterusnya), jadi mengganti tema cukup mengganti nilai variabel.
- Tombol **Huruf** berputar antara 17, 19, dan 22 piksel dengan mengubah variabel `--fs`. Semua ukuran di CSS memakai satuan `rem`/`em`, jadi seluruh tampilan ikut membesar.

---

## 14. Cara menambah analisis baru

Misalnya kamu ingin menambah menu **Median** yang menampilkan median tiap variabel. Ada **tiga tempat** yang perlu diubah:

**1. Daftarkan menu** di `NAV`:

```js
const NAV=[['d','Deskriptif'],['m','Median'],['n','Normalitas'], ... ];
```

**2. Tentukan panel opsi** di dalam objek pada fungsi `opts()` (tambahkan satu baris; di sini kita pinjam pilihan variabel milik Deskriptif):

```js
m:`<div class="opts"><b>Variabel</b>${chips('d')}</div>`,
```

**3. Buat fungsi hasil** dan daftarkan di `res()`:

```js
function rM(){
  const v=[...O.d].filter(j=>C[j]&&N(j).length);
  if(!v.length) return msg('Pilih minimal satu variabel numerik.');
  return bx('Median', tb(['Variabel','Median'],
    v.map(j=>[esc(C[j].n), f(stats(N(j)).med)])));
}
```

Lalu di `res()`, ubah `{d:rD,n:rN,t:rT,r:rR,z:rZ}` menjadi `{d:rD,m:rM,n:rN,t:rT,r:rR,z:rZ}`.

Simpan, muat ulang halaman, dan menu **Median** akan muncul. Pola yang sama dipakai untuk analisis lain: **menu → opsi → fungsi hasil**.

---

## 15. Glosarium statistik

| Istilah | Penjelasan singkat |
|---|---|
| **Rata-rata (mean)** | Jumlah semua nilai dibagi banyak data. |
| **Median** | Nilai tengah setelah data diurutkan. Tidak terpengaruh nilai ekstrem. |
| **Modus** | Nilai yang paling sering muncul. |
| **Simpangan baku (SD)** | Seberapa jauh data umumnya menyebar dari rata-rata. Makin besar, makin tersebar. |
| **Varians** | SD dikuadratkan. |
| **Sampel vs populasi** | Sampel = sebagian data yang diambil dari kelompok besar (pembagi n − 1). Populasi = seluruh data yang ada (pembagi n). |
| **Galat baku (SE)** | Seberapa tepat rata-rata sampel menaksir rata-rata sebenarnya. SD / akar n. |
| **Kuartil (Q1, Q2, Q3)** | Membagi data terurut menjadi 4 bagian sama banyak. Q2 = median. |
| **Desil (D1 sampai D9)** | Membagi data menjadi 10 bagian sama banyak. |
| **Persentil** | Membagi data menjadi 100 bagian. Persentil ke-90 berarti 90% data ada di bawahnya. |
| **IQR** | Q3 − Q1: lebar "separuh tengah" data. |
| **Outlier** | Nilai yang sangat jauh dari kebanyakan data. Di box plot: di luar 1,5 × IQR dari kotak. |
| **Skewness** | Kemiringan. 0 = simetris, positif = ekor panjang ke kanan, negatif = ke kiri. |
| **Kurtosis (excess)** | Keruncingan relatif terhadap lonceng normal. 0 = seperti normal. |
| **Distribusi normal** | Bentuk lonceng simetris. Banyak uji statistik mengandalkan asumsi ini. |
| **Z-score** | Posisi nilai dalam satuan SD dari rata-rata. +2 berarti 2 SD di atas rata-rata. |
| **Hipotesis nol (H₀)** | Anggapan awal "tidak ada perbedaan/hubungan/penyimpangan" yang diuji. |
| **Nilai p** | Peluang mendapat hasil sekuat ini (atau lebih) **jika H₀ benar**. p kecil berarti data sulit dijelaskan oleh H₀. |
| **α (alfa)** | Batas keputusan, umumnya 0,05. Jika p < α, hasilnya disebut **signifikan** dan H₀ ditolak. |
| **df (derajat bebas)** | Banyaknya nilai yang bebas bervariasi. Menentukan bentuk distribusi t. |
| **Selang kepercayaan 95% (CI)** | Rentang yang dengan keyakinan 95% memuat nilai sebenarnya. Jika selang selisih tidak memuat 0, hasilnya signifikan. |
| **d Cohen** | Ukuran efek: selisih rata-rata dalam satuan SD. Pedoman kasar: 0,2 kecil, 0,5 sedang, 0,8 besar. |
| **Korelasi (r)** | Kekuatan hubungan linear dua variabel, −1 sampai +1. Korelasi tidak membuktikan sebab-akibat. |
| **Uji-t** | Membandingkan rata-rata: dengan nilai tertentu (satu sampel), antar dua kelompok (independen), atau sebelum dan sesudah pada subjek yang sama (berpasangan). |
| **Shapiro-Wilk** | Uji normalitas yang umum dipakai, terutama untuk sampel kecil sampai sedang. |
| **Grafik Q-Q** | Grafik pemeriksa normalitas: titik di sepanjang garis lurus berarti normal. |
| **Binomial** | Distribusi jumlah "berhasil" dari beberapa percobaan yang masing-masing hanya punya dua kemungkinan (ya atau tidak). |

---

## 16. Tips mencari kesalahan

- **Buka konsol browser**: tekan `F12` (di Mac: `⌘ + Option + I`), pilih tab **Console**. Pesan error merah akan menunjukkan baris yang bermasalah.
- **Hasil kosong atau "Data belum cukup"**: biasanya ada kolom yang bukan angka, atau jumlah data terlalu sedikit (uji-t butuh minimal 2 data per kelompok, Normalitas minimal 3).
- **Angka tidak terbaca**: pastikan tidak ada spasi atau huruf di dalam angka. `1.234,5` (pemisah ribuan) belum didukung, tulis `1234,5`.
- **Mau mencoba fungsi sendiri**: di Console, ketik langsung contoh seperti `mean([2,4,6])` atau `cdf(1.96)` lalu tekan Enter. Semua fungsi di dokumen ini bisa dipanggil begitu.
- **Selalu simpan cadangan** `index.html` sebelum mengubah kode. Dengan Git, ini otomatis lewat `git commit`.

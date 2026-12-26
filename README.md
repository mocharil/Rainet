# Rainet

Jaringan yang merasakan hujan sebelum hujan memutusnya. MVP untuk TITAN by Telkomsel, use case **Network**.

Rainet membaca pelemahan sinyal link gelombang mikro antar-menara, mengubahnya menjadi peta hujan,
memprediksi link mana yang akan terganggu dalam 10 dan 30 menit ke depan beserta alasannya, dan menyarankan jalur pengalihan trafiknya.

## Menjalankan

```bash
python -m venv .venv
.venv/Scripts/python -m pip install numpy pandas xarray netCDF4 scikit-learn scipy shapely

# 1. Unduh OpenMRG.zip (318 MB) dari https://zenodo.org/records/7107689 lalu ekstrak folder cml/
# 2. Ringkas data 10 detik menjadi pelemahan per menit per link (sekitar 2 menit)
.venv/Scripts/python pipeline/prepare.py <cml.nc> <cml_metadata.csv> data/processed/att_1min.npz
# Batas gangguan tiap link sudah ada di data/processed/limits.json. Cara menghitungnya: "Batas gangguan tiap link"
# 3. Hitung hujan dan risiko dengan model gabungan, tulis data dashboard (sekitar 1 menit). Tanpa berkas model, model dilatih dari data Swedia saja
.venv/Scripts/python pipeline/build.py data/processed/att_1min.npz web/data/rainet.json data/processed/august.npz data/processed/model_gabungan.joblib
# 4. Hitung jalur pengalihan dan dampaknya (sekitar setengah menit)
.venv/Scripts/python pipeline/reroute.py web/data/rainet.json data/processed/august.npz web/data/reroute.json
# 5. Hitung data halaman Potensi Indonesia (beberapa detik)
.venv/Scripts/python pipeline/potensi_indonesia.py web/data/indonesia.json
# 6. Opsional, untuk demo Italia: jalankan langkah di bagian "Seberapa jauh tanpa data operator", lalu
.venv/Scripts/python pipeline/build_italy.py <folder kerja> web/data/italia.json data/processed/italy_2022.npz data/processed/model_gabungan.joblib
.venv/Scripts/python pipeline/reroute.py web/data/italia.json data/processed/italy_2022.npz web/data/italia_reroute.json 15
.venv/Scripts/python pipeline/countries.py web/data
# Peringatan 30 menit, New York, dan peta tersimpan: lihat bagian masing-masing di bawah
# 7. Buka dashboard
.venv/Scripts/python serve.py
```

Lalu buka http://127.0.0.1:8765. Spasi = putar/jeda, panah kiri/kanan = maju/mundur satu menit, N dan P = peringatan besar berikutnya dan sebelumnya, / = cari link, R = ringkasan badai.
Kunjungan pertama dibuka dengan cerita berpandu untuk orang awam. `/#cerita` selalu membuka cerita, `/#dasbor` langsung ke dasbor.
Menu **Pilih negara** di bagian atas mengganti negara tanpa memuat ulang halaman. `/?negara=italia` langsung membuka Italia, `/?negara=newyork` membuka New York, `/?negara=indonesia-simulasi` membuka simulasi Jakarta.
Menu tanggal di panel jam mengganti badai. `/?negara=italia&badai=2` langsung membuka badai kedua, dan `#ringkasan` di belakangnya membuka ringkasannya.
`/indonesia.html` membuka halaman Potensi Indonesia.
Tombol **Presentasi** atau `/#presentasi` menjalankan presentasi otomatis. App tidak butuh internet setelah `web/data/` ada.
Isi `web/data/` sudah ada di repo, jadi langkah 1–6 hanya perlu untuk membangun ulang.

## Film interaktif

Buka http://127.0.0.1:8765/film.html, atau klik dua kali `web/film.html` (tidak perlu internet). Panjangnya 2 menit 36 detik, dengan suara bahasa Indonesia dan teks. Gambarnya 3D dan dibuat langsung oleh kartu grafis, jadi butuh Chrome atau Edge dengan akselerasi hardware. Di komputer yang lambat, ketajamannya turun sendiri supaya tetap lancar.

| Cara menonton | Yang terjadi |
|---|---|
| Putar film | Berjalan tanpa henti, cocok untuk direkam layar. Tekan F untuk layar penuh |
| Putar sambil mencoba | Berhenti di akhir tujuh babak pertama supaya penonton bisa mencoba |
| Menyentuh kontrol kapan saja | Film dijeda. "Lanjutkan" meneruskan dari tempat yang sama |

Tombol: Spasi untuk jeda, panah untuk maju atau mundur 5 detik, M untuk suara, F untuk layar penuh.

| Babak | Yang bisa dicoba | Status |
|---|---|---|
| Masalah | Lebat hujan | Ilustrasi: foto Jakarta sungguhan, menara dan hujannya ditambahkan. Pelemahannya dihitung dengan rumus ITU-R P.838 untuk 23 GHz, 5 km, cadangan 10 dB |
| Indonesia | Tujuh kota | Rumus yang sama dengan halaman Potensi Indonesia, tetapi untuk cadangan 10 dB. Halamannya sekarang mulai dari 25 dB |
| Ide, Peringatan | Sambungan di peta, waktu per menit | Data nyata Italia, 18 Agustus 2022, di atas relief asli yang ditinggikan 4 kali. Ambang gangguan simulasi |
| Aplikasi | Lima bagian dasbor, dan "Coba app aslinya" (hanya lewat server) | Tangkapan layar asli dari app ini. Ruang kendalinya ilustrasi |
| Pindahkan | Tanpa dan dengan Rainet | Sambungan 242. Jalur cadangan dan ketergantungan 39 menara simulasi |
| Bukti | Tiga negara, 10 dan 30 menit | Hasil uji **dengan batas lama 10 dB** (78%, 78%, 79%). Film belum diperbarui ke batas tiap link |

Naskah ada di `web/film/naskah.js`, urutan dan angkanya di `web/film/film.js`, tempat-tempat 3D-nya di `web/film/dunia*.js`. Gambar mengikuti panjang suara, jadi keduanya bisa diganti:

```bash
# Data film, dari data dasbor Italia
.venv/Scripts/python pipeline/film.py data
# Suara komputer. Unduh id_ID-news_tts-medium.onnx dan .onnx.json dari https://huggingface.co/rhasspy/piper-voices ke satu folder sebagai id.onnx dan id.onnx.json
.venv/Scripts/python -m pip install piper-tts lameenc
.venv/Scripts/python pipeline/film.py suara <folder suara>
# Tangkapan layar app di dalam film. Jalankan lagi setiap tampilan dasbor berubah (server harus menyala, butuh Node dan Chrome)
node pipeline/film_layar.mjs
# Peta satelit, relief, foto, dan cahaya, dari data/raw/film
.venv/Scripts/python -m pip install pillow
.venv/Scripts/python pipeline/film_aset.py
```

**Sumber gambar film** (juga tertulis di akhir film):

| Bahan | Sumber | Lisensi |
|---|---|---|
| Lampu kota dari angkasa | NASA Black Marble 2016, lewat NASA GIBS | Domain publik |
| Awan di bumi | NOAA-20 VIIRS, 28 Januari 2024, lewat NASA GIBS | Domain publik |
| Citra Italia | EOxCloudless (https://cloudless.eox.at) oleh EOX IT Services GmbH, berisi data Copernicus Sentinel 2016 yang diubah | CC BY 4.0 |
| Relief Italia | Terrain Tiles di AWS (EU-DEM, SRTM, dan lainnya) | Terbuka, dengan atribusi |
| Foto Jakarta malam | "City activity Jakarta", Bagus Ghufron, Wikimedia Commons. Warna diubah, satu nama hotel dikaburkan | CC0 |
| Cahaya, kayu, lampu meja | Poly Haven | CC0 |
| Mesin 3D | three.js r188 | MIT |

**Memakai suara sendiri:** rekam tiap baris sebagai mp3 dengan nama yang sama di `web/film/suara/` (20 berkas, `1a.mp3` sampai `7b.mp3`, termasuk `a1` sampai `a3`). Lisensi suara komputernya melarang pemakaian komersial.

## Fitur dasbor

| Fitur | Cara kerja |
|---|---|
| Tiga badai per negara | Menu tanggal di panel jam. Badai dipilih hanya dari jumlah gangguannya, lihat "Badai yang bisa diputar" |
| Ringkasan badai | Satu halaman untuk rapat atau laporan: angka utama, menara terputus dengan dan tanpa Rainet, menit saat Rainet justru lebih buruk, link paling berdampak, hitungan pelanggan (angka per menaranya contoh), dan perbandingan antar-badai. Bisa dicetak satu halaman A4, disimpan sebagai PDF, atau diunduh sebagai CSV |
| Peringatan besar | Peringatan untuk link dengan 5 menara atau lebih. Muncul sebagai pesan di peta saat badai diputar, ditandai di linimasa, dan bisa dilompati dengan tombol di samping tombol putar. Bunyinya mati sampai dinyalakan |
| Urutan peringatan | Dampak (menara terbanyak) atau risiko (persentase tertinggi) |
| Batas tiap link | Panel link menulis batasnya dan apakah link itu lemah atau kuat dibanding link lain di jaringannya. Sebaran semua batas ada di "Cara kerja" |
| Cari link | Tombol kaca pembesar di peta. Tanpa nomor, daftarnya berisi link dengan menara terbanyak, atau link yang paling lemah |
| Coba sendiri | Penggeser batas peringatan di "Kinerja model": makin peka, makin banyak gangguan tertangkap dan makin banyak peringatan meleset. Tidak mengubah dasbor |
| Peringatan 10 menit | Link yang diprediksi terganggu, saran jalur, dan jumlah menara yang bergantung padanya |
| Waspada 30 menit | Tab kedua di "Peringatan dini", untuk bersiap. Garis putus-putus halus di peta |
| Kenapa diperingatkan | Paling banyak tiga alasan per peringatan, diurutkan dari yang paling menaikkan risiko (nilai Shapley atas empat kelompok data: sinyal link itu, link tetangga, hujan di seluruh jaringan, dan ketahanan link) |
| Arah hujan | Dihitung dari pergeseran pola hujan antar-link dalam 30 menit terakhir |
| Tandai ditangani / Abaikan | Status tiap peringatan. Disimpan selama halaman terbuka saja, hilang kalau halaman dimuat ulang |
| Unduh laporan (CSV) | Semua peringatan sampai menit yang sedang ditampilkan, tindakannya, dan gangguan yang tidak diperingatkan. Bisa dibuka di Excel |
| Presentasi | Sepuluh adegan dengan teks narasi, sekitar 2 menit. Spasi = jeda, panah = pindah adegan, Esc = keluar |
| Peta tersimpan | Peta dasar dibaca dari `web/data/peta_*.json`, bukan dari internet |

### Badai yang bisa diputar

Aturannya sama untuk semua negara: lima jam dengan gangguan terbanyak di masa uji, ditambah 45 menit sebelum dan 15 menit sesudahnya, tiga kali, berjarak minimal satu hari. Hasil Rainet tidak ikut dipertimbangkan, jadi badai yang hasilnya lemah juga tampil. Simulasi Jakarta hanya punya satu badai.

| Badai | Gangguan | Diperingatkan minimal 3 menit sebelumnya | Diperingatkan kapan pun | Terputus, dipindah setelah putus | Terputus, dengan Rainet | Dipangkas |
|---|---|---|---|---|---|---|
| Swedia, 27 Agustus 2015 | 111 | 25% | 59% | 7,2 jam | 6,2 jam | 13% |
| Swedia, 25 Agustus 2015 | 37 | 38% | 70% | 2,5 jam | 1,9 jam | 24% |
| Swedia, 4 Agustus 2015 | 12 | 33% | 83% | 0,5 jam | 0,3 jam | 34% |
| Italia, 18 Agustus 2022 | 94 | 45% | 84% | 14 jam | 12 jam | 14% |
| Italia, 17 September 2022 | 65 | 77% | 95% | 9,2 jam | 6,5 jam | 30% |
| Italia, 15 September 2022 | 62 | 63% | 92% | 7,3 jam | 4,5 jam | 39% |
| New York, 26 Juni 2024 | 21 | 43% | 43% | 4,9 jam | 3,1 jam | 36% |
| New York, 13 Juli 2024 | 17 | 82% | 88% | 6,2 jam | 3,2 jam | 49% |
| New York, 23 Maret 2024 | 17 | 53% | 59% | 5,7 jam | 1,2 jam | 78% |

Jumlah gangguan di satu badai sedikit, jadi persentasenya mudah berubah. Di New York kadang ada link yang datanya tidak masuk padahal tidak hujan. Di layar ditulis "Tanpa data", bukan "Terganggu".

`build.py`, `build_italy.py`, dan `build_newyork.py replay` menulis ketiganya sekaligus: yang pertama di tempat biasa, sisanya di `web/data/badai/`. Langkah berikutnya diulang untuk badai 2 dan 3:

```bash
# Argumen terakhir reroute.py adalah berkas badai pertama. Angka seluruh masa uji disalin dari situ
.venv/Scripts/python pipeline/reroute.py web/data/badai/swedia_2.json data/processed/august.npz web/data/badai/swedia_2_reroute.json 8 web/data/reroute.json
.venv/Scripts/python pipeline/reroute.py web/data/badai/italia_2.json data/processed/italy_2022.npz web/data/badai/italia_2_reroute.json 15 web/data/italia_reroute.json
.venv/Scripts/python pipeline/reroute.py web/data/badai/newyork_2.json data/processed/newyork_test.npz web/data/badai/newyork_2_reroute.json 2 web/data/newyork_reroute.json
.venv/Scripts/python pipeline/early.py replay <folder kerja> swedia 2        # juga untuk italia
.venv/Scripts/python pipeline/build_newyork.py why <folder kerja> web/data/badai/newyork_2.json web/data/badai/newyork_2_awal.json
.venv/Scripts/python pipeline/countries.py web/data
```

## Memasukkan data operator

Format berkasnya dijelaskan di `FORMAT_DATA_OPERATOR.md`, yang bisa langsung dikirim ke operator. `contoh_data_operator/` berisi contoh yang bisa dicoba: 24 link dari OpenMRG.

```bash
.venv/Scripts/python pipeline/data_operator.py check contoh_data_operator       # hanya memeriksa
.venv/Scripts/python pipeline/data_operator.py install contoh_data_operator     # menambahkan ke menu "Pilih negara"
.venv/Scripts/python pipeline/data_operator.py remove contoh-format             # mengeluarkannya lagi
.venv/Scripts/python pipeline/test_data_operator.py                             # 48 uji format
```

- **Taruh data asli di `data/operator/<nama>/`.** Folder itu dan hasilnya (`web/data/operator/`) tidak ikut masuk repo. `web/data/countries.json` ikut, dan memuat nama jaringan beserta angka hasilnya. Jalankan `remove` sebelum commit kalau itu rahasia.
- **Sudah dibuktikan dengan data Swedia.** Agustus 2015 sebulan penuh ditulis ulang ke format ini (356 link, jam WIB, dengan `margin_db`) lalu dimasukkan lewat jalur operator. Untuk 255 link di dasbor, semua angka pelemahan, hujan, dan risiko, batas tiap link, serta ke-111 kejadian badai demonya sama persis. Hasil sebulan juga sama dengan "Hasil model": 434 gangguan, 26% diperingatkan minimal 3 menit sebelumnya, aturan sederhana 20%, 28% menit peringatan tepat.
- **Model tidak dilatih ulang.** Model gabungan dipakai apa adanya. `margin_db` menjadi batas gangguan link itu. Kalau kosong, batasnya diperkirakan dari daya terima saat cerah, dengan anggapan radionya 128-QAM.
- **Kapasitas:** paling banyak 60 juta menit-link sekali jalan, kira-kira 450 link selama 3 bulan. 354 link selama 4 hari butuh sekitar 1 menit, selama 1 bulan (berkas 1 GB) sekitar 3 menit. Ukuran yang lebih besar belum dicoba.
- **Peta:** untuk Jabodetabek, peta jalannya sudah ada dan dipakai otomatis. Untuk wilayah Indonesia lain, peta tersimpannya hanya berisi garis pantai. Peta jalan per kota bisa dibuat dengan `pipeline/basemap.py`, lalu namanya ditulis di `info.json` (`"map": "peta_bandung.json"`).

## Batas gangguan tiap link

Dulu semua link dianggap terganggu pada pelemahan 10 dB. Sekarang tiap link punya batasnya sendiri (`pipeline/limits.py`, hasilnya di `data/processed/limits.json`):

> batas = daya terima saat cerah + daya pancar yang masih bisa ditambah − daya terkecil yang masih bisa dibaca radionya

| | Link | Batas terendah–tertinggi | Tengah | Dari mana |
|---|---|---|---|---|
| Swedia | 356 | 14,4–35,8 dB | 24 dB | Daya sinyal nyata Juni–Juli 2015. Jenis radio **dianggap** 128-QAM, kanal 28 MHz |
| Italia | 140 | 11–48,5 dB | 29 dB | Daya sinyal nyata 2021. Anggapan radionya sama |
| New York | 14 | 9–29 dB | 15 dB | Daya sinyal nyata, dan sinyal terakhir sebelum radio benar-benar hilang saat hujan (−74 dBm di 60 GHz, −85 dBm di 24 GHz) |
| Jakarta (simulasi) | 182 | 29,1–32,5 dB | 31 dB | Dihitung dari daya pancar 20 dBm, antena 0,3–0,6 m, dan jarak |

- **Kebutuhan radio** dari lembar data Cambium PTP 820G. Kalau sisanya kurang dari 10 dB, link dianggap memakai modulasi yang lebih lambat, seperti yang dilakukan perencana jaringan.
- **Hanya bulan latih yang dipakai**, jadi masa uji tidak ikut menentukan batasnya sendiri.
- **Di New York sebagian gangguannya nyata.** Link juga dihitung terganggu kalau sinyalnya benar-benar hilang saat hujan, berapa pun pelemahan sebelumnya.
- **Akibatnya gangguan jauh lebih jarang dan lebih mendadak.** Di Swedia tinggal 434 gangguan selama Agustus 2015 (dulu 2.935), di Italia 2.086 selama 2022 (dulu 6.805). Lima menit sebelum putus, link di tengah-tengah baru memakai 19% cadangannya (data latih). Karena itu ukuran utamanya sekarang **diperingatkan minimal 3 menit sebelumnya**, waktu yang cukup untuk memindahkan trafik. Ukuran ini ditetapkan setelah melihat data latih, sebelum model akhirnya dinilai.
- **Yang masih anggapan:** jenis radio di Swedia dan Italia. Hasil dengan 64-QAM dan 256-QAM ada di "Seberapa bisa dipercaya". Operator bisa mengirim batas yang sebenarnya lewat kolom `margin_db`.

```bash
.venv/Scripts/python pipeline/limits.py swedia      # lalu italia dan newyork. Butuh data mentahnya
```

## Yang nyata dan yang disimulasikan

| Bagian | Status |
|---|---|
| Pelemahan sinyal 364 link, Juni–Agustus 2015 | Data nyata (OpenMRG, Gothenburg) |
| Pelemahan sinyal 140 link, 2021–2022 | Data nyata (OpenRainER, Emilia-Romagna, Italia) |
| Pelemahan sinyal 14 link New York, 2023–2024 | Data nyata (OpenMesh, jaringan komunitas NYC Mesh, bukan operator) |
| Letak 336 link lain di New York | Data nyata. Hampir semuanya 5–6 GHz yang tahan hujan, jadi digambar tetapi tidak dinilai |
| Batas gangguan tiap link | **Perkiraan** dari daya sinyal nyata. Jenis radionya anggapan di Swedia dan Italia, terukur di New York. OpenMRG dan OpenRainER tidak memuat catatan gangguan. Di New York, sinyal yang sungguh hilang saat hujan ditampilkan sebagai "Sinyal hilang" |
| Curah hujan per link | Rumus pendekatan (hukum pangkat ITU-R), dikoreksi untuk antena basah dengan penakar hujan. Lihat "Koreksi hujan" |
| Jalur cadangan untuk pengalihan trafik | **Disimulasikan**. Link di OpenMRG tidak punya jalur alternatif sama sekali, di OpenRainER dan OpenMesh hanya ada satu |
| Menara pusat tiap kelompok | Anggapan: menara dengan link terbanyak |
| Halaman Potensi Indonesia | **Perkiraan** dari statistik hujan (ITU-R), tanpa data jaringan dan belum diuji di Indonesia |
| "Indonesia (simulasi)": titik menara Jakarta | Data nyata (OpenStreetMap, diisi sukarelawan, jadi belum tentu lengkap) |
| "Indonesia (simulasi)": hujan | Data nyata per menit, tetapi dari Kototabang di Sumatra Barat, bukan Jakarta |
| "Indonesia (simulasi)": sambungan antar-menara, frekuensi, sinyal | **Disimulasikan**. Lihat "Indonesia (simulasi)" |
| Data jaringan Indonesia | Belum ada |

## Hasil model

Dasbor memakai **satu model untuk semua negara** (`data/processed/model_gabungan.joblib`). Model ini dilatih pada Swedia Juni–Juli 2015, Italia 2021, dan New York Oktober 2023–Februari 2024, lalu diuji pada masa sesudahnya.

| | Swedia, Agustus 2015 | Italia, 2022 | New York, Maret–Juli 2024 |
|---|---|---|---|
| **Diperingatkan minimal 3 menit sebelumnya** | **112 dari 434 (26%)** | **997 dari 2.086 (48%)** | **152 dari 302 (50%)** |
| Aturan sederhana, jumlah peringatan sama | 85 (20%) | 587 (28%) | 132 (44%) |
| Diperingatkan kapan pun | 281 (65%) | 1.566 (75%) | 166 (55%) |
| Aturan sederhana, kapan pun | 278 (64%) | 1.396 (67%) | 150 (50%) |
| Menit peringatan yang diikuti gangguan dalam 10 menit | 28% | 32% | 35% |
| Median jeda peringatan (aturan sederhana) | 2 menit (1 menit) | 4 menit (2 menit) | 9 menit (6 menit) |

Aturan sederhana di sini: peringatkan link yang paling banyak memakai cadangannya (pelemahan dibagi batasnya). Itu lebih kuat daripada ambang dB yang sama untuk semua link.
New York hanya 14 link, jadi angkanya paling kasar.

## Peringatan 30 menit

Model kedua (`data/processed/model_30menit.joblib`) memprediksi gangguan sampai 30 menit ke depan, dan juga membaca arah gerak hujan. Dilatih pada Swedia Juni–Juli 2015
dan Italia 2021. Semua cara diberi jumlah menit peringatan yang sama. "Lebih awal" berarti peringatannya muncul 10–30 menit sebelum link terganggu.

| | Swedia, Agustus 2015: lebih awal | menit peringatan yang tepat | median jeda | Italia, 2022: lebih awal | menit peringatan yang tepat | median jeda |
|---|---|---|---|---|---|---|
| **Rainet 30 menit** | **17%** | 35% | 6 menit | **22%** | 38% | 5 menit |
| Tanpa arah gerak hujan | 11% | 28% | 4 menit | 21% | 37% | 5 menit |
| Model 10 menit, batas dilonggarkan | 11% | 33% | 2 menit | 23% | 43% | 4 menit |
| Aturan sederhana | 11% | 31% | 1 menit | 13% | 36% | 2 menit |

- **Lebih baik dari aturan sederhana di Italia** (rentang 95% selisihnya +5 sampai +12 poin). Di Swedia angkanya lebih tinggi tetapi belum pasti (0 sampai +8 poin), karena gangguannya hanya 434.
- **Setara dengan model 10 menit yang batasnya dilonggarkan** (0 sampai +8 poin di Swedia, −4 sampai +1 poin di Italia).
- **Arah gerak hujan belum terbukti membantu** (0 sampai +8 poin di Swedia, −1 sampai +2 poin di Italia). Dengan batas 10 dB dulu, bantuannya jelas di Swedia.
- **Risiko yang tampil sudah disesuaikan.** Nilai mentah modelnya terlalu yakin, jadi diterjemahkan ke bagian yang benar-benar terganggu pada hari latih yang belum dilihat model. Urutan dan daftar waspadanya tidak berubah.
- Risiko 10 dan 30 menit datang dari dua model terpisah. Di layar, risiko 30 menit ditulis paling sedikit sebesar risiko 10 menit. Daftar waspada dan angka di tabel ini memakai nilai asli model 30 menit.
- **Tidak ditampilkan di New York.** Di sana 19% gangguan diperingatkan 10–30 menit sebelumnya, aturan sederhana 19%, jadi belum berguna (`data/processed/newyork_early.json`).
- Aturan penilaiannya ditetapkan sebelum hasil uji dilihat, dan tertulis di awal `pipeline/early.py`.

```bash
# Folder kerja sama dengan validate.py. Tahap signal, rows, dan score dijalankan untuk swedia dan italia
.venv/Scripts/python pipeline/early.py signal|rows|score|judge|replay <folder kerja> swedia     # urutan: signal, rows, train, score, judge, replay
.venv/Scripts/python pipeline/early.py train <folder kerja>                                     # hasilnya early_full.joblib = data/processed/model_30menit.joblib
```

Angkanya tersimpan di `data/processed/early_results.json`.

## Peta tersimpan

Peta dasar Swedia, Italia, New York, dan Jakarta dibuat dari OpenStreetMap, peta Indonesia dari Natural Earth. Hanya perlu diulang kalau wilayahnya diubah.

```bash
# Kirim pipeline/peta_swedia.ql, peta_italia.ql, peta_newyork.ql, dan peta_jakarta.ql ke https://overpass-api.de/api/interpreter, simpan jawabannya sebagai .json
.venv/Scripts/python pipeline/basemap.py <swedia.json> 56.80,10.00,58.70,14.10 0.0004 web/data/peta_swedia.json
.venv/Scripts/python pipeline/basemap.py <italia.json> 40.40,5.00,48.60,16.60 0.0015 web/data/peta_italia.json trunk
.venv/Scripts/python pipeline/basemap.py <newyork.json> 40.25,-74.75,41.20,-73.10 0.0002 web/data/peta_newyork.json
.venv/Scripts/python pipeline/basemap.py <jakarta.json> -7.10,105.90,-5.60,107.80 0.0003 web/data/peta_jakarta.json
.venv/Scripts/python pipeline/basemap.py indonesia <folder berisi land.json, islands.json, border.json> web/data/peta_indonesia.json
```

## Uji di luar Swedia (Emilia-Romagna, Italia, 2021–2022)

140 link sekitar 25 GHz dari dataset OpenRainER. **Uji pertama ini masih memakai batas 10 dB untuk semua link** dan model khusus tiap negara, dari sebelum model gabungan dipasang di dasbor. Hasil dengan batas tiap link ada di "Hasil model". Dilatih pada 2021, diuji pada 2022.

| Sepanjang 2022, 6.805 gangguan | Diperingatkan | Menit peringatan yang tepat | Median jeda |
|---|---|---|---|
| Model Gothenburg tanpa diubah | 80% | 16% | 9 menit |
| Aturan ambang, jumlah peringatan sama dengan baris di atas | 83% | 18% | 6 menit |
| **Model dilatih ulang dengan data Italia** | **78%** | **45%** | **4 menit** |
| Aturan ambang, jumlah peringatan sama dengan baris di atas | 64% | 39% | 2 menit |

Metodenya berlaku di negara lain, tetapi satu model Swedia saja tidak cukup. Karena itu dasbor sekarang memakai model gabungan (lihat "Hasil model").

Curah hujan dari sinyal juga dibandingkan dengan penakar hujan, lihat "Koreksi hujan untuk antena basah".

### Jalur pengalihan di tiap negara

Total waktu menara terputus kalau pemindahan trafik butuh 1 menit. Jalur cadangan simulasi paling jauh 8 km di Gothenburg, 15 km di Italia, dan 2 km di New York,
mengikuti panjang link aslinya (90% di bawah 4,5 km di Gothenburg, 14,9 km di Italia, dan 2 km di New York).

| | Tanpa jalur cadangan | Dipindah setelah putus | Dipindah lebih dulu (Rainet) | Dipangkas Rainet |
|---|---|---|---|---|
| Badai Gothenburg, 27 Agustus 2015 | 16 jam | 7,2 jam | 6,2 jam | 13% |
| Badai Italia, 18 Agustus 2022 | 54 jam | 14 jam | 12 jam | 14% |
| Badai New York, 26 Juni 2024 | 70 jam | 4,9 jam | 3,1 jam | 36% |
| Gothenburg, Agustus 2015 | 30 jam | 14 jam | 11 jam | 24% |
| Italia, 2022 | 3.706 jam | 417 jam | 320 jam | 23% |
| New York, Maret–Juli 2024 | 1.049 jam | 113 jam | 70 jam | 38% |

Penurunan terbesar datang dari adanya jalur cadangan, bukan dari Rainet. Kapasitas jalur cadangan dianggap cukup, padahal di Italia satu link bisa menanggung sampai 40 menara.

## Seberapa bisa dipercaya

Uji yang sama dijalankan di tiga negara dengan `pipeline/validate.py`, memakai model gabungan yang juga dipakai di dasbor. Untuk uji wilayah dan masa, model gabungan dilatih ulang tanpa bagian yang diuji. Untuk uji jenis radio, model yang sama diberi batas yang lain.
Tiap sel: gangguan yang diperingatkan Rainet minimal 3 menit sebelumnya / aturan sederhana dengan jumlah menit peringatan yang sama. "Lebih baik" hanya ditulis kalau
rentang 95% selisihnya (hari-hari uji diacak ulang 1.000 kali) seluruhnya di atas nol.

| Uji | Swedia | Italia | New York |
|---|---|---|---|
| Waktu yang belum pernah dilihat (uji utama) | 26% / 20%, lebih baik | 48% / 28%, lebih baik | 50% / 44%, lebih baik |
| Wilayah yang belum pernah dilihat | 22% / 20%, setara | 49% / 30%, lebih baik | 44% / 41%, setara |
| Bulan atau tahun lain | 33% / 18%, lebih baik | 52% / 34%, lebih baik | 59% / 59%, setara |
| Hanya belajar dari dua negara lain | 10% / 12%, setara | 27% / 31%, lebih buruk | 56% / 43%, lebih baik |
| Radio lebih tahan hujan (64-QAM, batas +3,5 dB) | 22% / 16%, setara | 47% / 28%, lebih baik | 35% / 29%, lebih baik |
| Radio lebih cepat (256-QAM, batas −3 dB) | 33% / 24%, lebih baik | 49% / 30%, lebih baik | 50% / 43%, setara |
| Semua link putus pada 10 dB (anggapan lama) | 54% / 36%, lebih baik | 65% / 46%, lebih baik | 53% / 42%, lebih baik |

Dari 21 uji: lebih baik di 14, setara di 6, lebih buruk di 1.

- **Tanpa data setempat, Rainet belum bisa diandalkan.** Model yang tidak pernah belajar dari Italia kalah dari aturan sederhana di sana. Dengan ambangnya sendiri, hanya 10% menit peringatannya yang tepat, dibanding 32% kalau data Italia ikut dipelajari. Untuk Indonesia, artinya data operator dibutuhkan untuk melatih, bukan hanya untuk menguji.
- **Menit peringatan yang tepat.** 28% di Swedia, 32% di Italia, dan 35% di New York. Jadi sekitar dua dari tiga menit peringatan tidak diikuti gangguan. Ambangnya sengaja dibuat peka, karena memindahkan trafik tanpa perlu lebih murah daripada menara yang terputus.
- **Dibanding model khusus tiap negara.** Dengan jumlah peringatan yang sama: 15% dibanding 18% di Swedia, 51% dibanding 52% di Italia, 50% dibanding 46% di New York.
- **Risiko yang ditampilkan.** Saat Rainet bilang sekitar 45%, yang benar-benar terganggu 44% di Swedia, 42% di Italia, 47% di New York. Saat bilang sekitar 64%: 49% di Swedia, 63% di Italia, 48% di New York.
- **Sinyal yang sungguh hilang (New York, Maret–Juli 2024).** 422 kali sinyal hilang saat hujan. 75% sudah diperingatkan atau sudah melewati batasnya dalam 15 menit sebelumnya, dibanding 30% pada saat hujan acak. Hanya dihitung peringatannya saja: 65% dibanding 29%. Banyak kejadian berasal dari badai yang sama.
- **Hujan dibanding penakar hujan.** Median korelasi per jam 0,86 (Swedia), 0,69 (Italia), 0,61 (New York). Jumlahnya dibahas di bagian "Koreksi hujan".
- **Peringatan tanpa hujan.** 0,4%, 4,4%, 5,0% menit peringatan (Swedia, Italia, New York) muncul saat semua penakar hujan di sekitarnya kering.

```bash
# New York: openmesh_links.nc, openmesh_asos.nc, links_metadata.csv dari https://zenodo.org/records/23283445 ke data/raw/openmesh
.venv/Scripts/python pipeline/prepare_newyork.py links data/raw/openmesh data/processed/newyork.npz
.venv/Scripts/python pipeline/prepare_newyork.py rain data/raw/openmesh data/processed/newyork_rain.npz
# Untuk tiap negara (swedia, italia, newyork). Folder kerja sama dengan test_italy.py
.venv/Scripts/python pipeline/validate.py rows <folder kerja> <negara>
.venv/Scripts/python pipeline/validate.py train <folder kerja>                                    # gabungan_main.joblib = data/processed/model_gabungan.joblib
.venv/Scripts/python pipeline/validate.py score <folder kerja> <negara> main,areas,periods,radios
.venv/Scripts/python pipeline/validate.py cross <folder kerja>
.venv/Scripts/python pipeline/validate.py rain <folder kerja> <negara>
.venv/Scripts/python pipeline/validate.py outage <folder kerja>
.venv/Scripts/python pipeline/validate.py merge <folder kerja>      # lalu salin validation.json ke data/processed/
# Belanda: CMLs_20120530_20120901 dari https://data.4tu.nl/datasets/7a692e36-c32f-4916-813b-c62d2566e8d8
.venv/Scripts/python pipeline/test_netherlands.py <berkas .dat> data/processed/netherlands_results.json
```

Angkanya tersimpan di `data/processed/validation.json` dan `data/processed/netherlands_results.json`.

## New York di menu "Pilih negara"

Badai demonya mulai 26 Juni 2024, 23.43–05.42 UTC. Aturan pemilihannya sama dengan negara lain, lihat "Badai yang bisa diputar".

- **Sedikit link.** 14 link dipantau, sebagian besar 60–69 GHz. 334 link lain yang aktif saat badai demo digambar tipis dan bisa dilewati trafik, tetapi tidak dinilai.
- **Bukan operator seluler.** Datanya dari NYC Mesh, jaringan internet milik komunitas warga. "Menara" di sini adalah antena di atap gedung.
- **Sinyal yang sungguh hilang.** Kalau sinyal hilang saat hujan ada di sekitarnya, link ditulis "Sinyal hilang" dan menara di belakangnya dianggap terputus. Kejadian ini ikut dalam 302 gangguan yang dihitung.
- **Sebagian gangguannya mungkin bukan karena hujan.** 63 dari 302 adalah sinyal yang hilang padahal dalam 15 menit sebelumnya tidak ada link yang melemah 5 dB, sering di beberapa link pada menit yang sama. Aturan yang ditetapkan sebelum uji pertama cukup longgar (2 dB di link terdekat), jadi semuanya tetap dihitung. Tanpa kejadian itu, Rainet memperingatkan 64% minimal 3 menit sebelumnya dan aturan sederhana 56%, dibanding 50% dan 44% di tabel.
- **Hanya peringatan 10 menit.** Lihat "Peringatan 30 menit".

```bash
# Setelah prepare_newyork.py dan validate.py di atas. "replay" berhenti kalau angkanya tidak sama dengan validation.json
.venv/Scripts/python pipeline/build_newyork.py gauges
.venv/Scripts/python pipeline/build_newyork.py replay data/raw/openmesh web/data/newyork.json data/processed/newyork_test.npz
.venv/Scripts/python pipeline/reroute.py web/data/newyork.json data/processed/newyork_test.npz web/data/newyork_reroute.json 2
.venv/Scripts/python pipeline/build_newyork.py early <folder kerja>
.venv/Scripts/python pipeline/build_newyork.py why <folder kerja> web/data/newyork.json web/data/awal_newyork.json
.venv/Scripts/python pipeline/countries.py web/data
```

## Indonesia (simulasi) di menu "Pilih negara"

Data sinyal menara di Indonesia belum ada. Bagian ini menunjukkan seperti apa Rainet di Jakarta, dan **bukan bukti bahwa Rainet akurat di Indonesia**. Di layar selalu ada label "Simulasi".

| Bagian | Asal |
|---|---|
| Titik menara | Nyata. 214 menara, dipilih dari 723 titik di OpenStreetMap supaya jaraknya paling dekat 1,2 km |
| Hujan | Nyata. Diukur tiap menit di Kototabang, Sumatra Barat, 25–27 November 2025, saat Siklon Tropis Senyar. Tertinggi 134 mm/jam |
| Gerak hujan di atas Jakarta | Asumsi. Seluruh pola bergerak ke tenggara 30 km/jam, sesuai arah angin di Kototabang. Tiap tempat mendapat hujan per menit yang sama, hanya waktunya bergeser |
| Sambungan dan frekuensi | Asumsi. 182 sambungan pendek (1,2–4,7 km) menuju 32 menara pusat. 23 GHz sampai 2 km, 18 GHz sampai 4 km, 15 GHz di atasnya |
| Sinyal | Dihitung dari hujan itu dengan rumus ITU-R P.838-3, ditambah air di antena dan gangguan kecil alat ukur |
| Batas gangguan | Dihitung dari daya pancar 20 dBm, antena 0,3–0,6 m, jarak, dan kebutuhan radio 128-QAM |
| Model peringatan | Sama dengan negara lain, tidak dilatih ulang |

- **Gangguannya sedikit.** Dengan batas tiap link (tengah 31 dB) hanya ada 20 gangguan simulasi. Rainet memperingatkan 4 di antaranya minimal 3 menit sebelumnya, aturan sederhana 2. Kapan pun: 11 dan 15. 18% menit peringatannya tepat. Jumlah sekecil itu tidak bisa dipakai untuk menilai apa pun. Angkanya ada di "Kinerja model" sebagai satu kalimat, dan tidak masuk perbandingan antarnegara.
- **Waktu terputus** di badai demo: 26 menit kalau trafik dipindah setelah putus, 15 menit dengan Rainet.
- **Bergantung pada asumsi.** Dengan kecepatan hujan 15 atau 45 km/jam dan bentuk hujan yang lebih lurus atau lebih bengkok, ada 18–28 gangguan. Yang diperingatkan minimal 3 menit sebelumnya 1–4 oleh Rainet dan 0–10 oleh aturan sederhana. Saat hujannya lambat (15 km/jam), aturan sederhana jauh lebih baik: 10 dibanding 4. Pemangkasan waktu terputus 37%–86%.
- **Curah hujan di peta 30% lebih rendah dari yang dimasukkan.** Lebih dari separuh selisihnya muncul karena hujan turun hampir tanpa henti, sehingga sinyal saat kering sulit dikenali. Kalau sinyal keringnya diketahui persis, selisihnya tinggal 13%.
- **Satu koreksi setelah melihat hasil pertama.** Pola hujannya semula tidak bergerak utuh ke satu arah. Setelah diperbaiki, model membaca kecepatannya 34 km/jam (yang dimasukkan 30). Asumsi lain ditetapkan sebelum model dijalankan dan tidak diubah.

```bash
# Kirim pipeline/menara_jakarta.ql ke https://overpass-api.de/api/interpreter -> data/raw/osm/menara_jakarta.json
# Unduh Parsivel-Kototabang.zip dari https://zenodo.org/records/20823115 -> data/raw/kototabang
.venv/Scripts/python pipeline/simulasi_indonesia.py build
.venv/Scripts/python pipeline/simulasi_indonesia.py vary      # hasil dengan asumsi lain, hanya angka
.venv/Scripts/python pipeline/countries.py web/data
```

Kalau data operator datang, pasang lewat "Memasukkan data operator". Nama "Indonesia" masih bebas dipakai, dan simulasi ini bisa dikeluarkan dengan menghapus barisnya di `pipeline/countries.py`.

## Koreksi hujan untuk antena basah

Air yang menempel di antena melemahkan sinyal beberapa dB, berapa pun panjang link-nya. Dulu Rainet mengurangi 1 dB untuk semua link, sehingga link pendek
menunjukkan hujan yang terlalu lebat. Sekarang pengurangannya 1,5 dB untuk link panjang dan mendekati 3 dB untuk link yang sangat pendek (`wet_loss` di `pipeline/build.py`).
Nilainya dipilih dengan penakar hujan pada Juni–Juli 2015 (Swedia) dan Mei–Oktober 2021 (Italia), lalu diuji pada bulan lain:

| Jumlah hujan dibanding penakar (1 = tepat) | Swedia, Agustus 2015: sebelum | sesudah | Italia, Mei–Oktober 2022: sebelum | sesudah |
|---|---|---|---|---|
| Link di bawah 1 km | 3,02 | 0,93 | 4,38 | 1,90 (hanya 4 link) |
| Link 1–3 km | 1,42 | 0,93 | 1,82 | 1,20 |
| Link di atas 3 km | 1,05 | 0,85 | 1,06 | 0,87 |
| **Peta hujan** | 1,54 | **0,96** | 1,35 | **1,12** |
| Selisih per jam di peta, dibanding total hujan | 0,74 | 0,45 | 0,92 | 0,81 |

- **Harganya:** link di atas 3 km kini sedikit terlalu rendah, dan hujan ringan (0,5–2 mm per jam) terlihat di peta pada 74% jamnya di Swedia (dulu 90%) dan 78% di Italia (dulu 85%).
- **Percobaan pertama dibuang.** Satu koreksi 3 dB untuk semua panjang membuat link di atas 3 km hanya menunjukkan sekitar 0,6 kali hujan sebenarnya. Hasil ujinya sudah terlihat sebelum cara ini diganti, jadi bulan uji tidak sepenuhnya "belum pernah dilihat".
- **Tidak berlaku untuk New York.** Link di sana sekitar 60 GHz, dan dengan koreksi ini hujannya hanya 0,32 kali penakar (dulu 0,53). Peta New York memakai rumus ITU-R lengkap dengan pengurangan tetap 1,25 dB, dipilih pada November 2023. Pada April–Juli 2024 jumlah hujannya 0,63 kali penakar (9 link, penakar 6–12 km jauhnya), jadi **hujan di peta New York terlalu rendah**. Angkanya di `data/processed/rain_newyork.json`.
- Link di bawah 0,5 km tetap memakai hujan dari link tetangganya. Peringatan dan risiko tidak memakai angka hujan, jadi tidak berubah.

```bash
.venv/Scripts/python pipeline/calibrate_rain.py prepare <folder kerja> swedia      # lalu italia
.venv/Scripts/python pipeline/calibrate_rain.py tables <folder kerja> swedia       # lalu italia
.venv/Scripts/python pipeline/calibrate_rain.py fit <folder kerja> data/processed/rain_calibration.json
```

## Seberapa jauh tanpa data operator

**Peringatan dini, hanya dari hujan.** Italia, Juni–September 2022, 3.393 gangguan dengan batas lama 10 dB untuk semua link. Semua cara mendapat jumlah menit peringatan yang sama.

| Sumber | Diperingatkan | Menit peringatan yang tepat | Median jeda |
|---|---|---|---|
| Sinyal menara (Rainet) | 80% | 36% | 6 menit |
| Aturan ambang pada sinyal menara | 78% | 32% | 2 menit |
| Radar tiap 5 menit, terlambat 5 menit | 54% | 31% | 10 menit |
| Radar tiap 10 menit, terlambat 10 menit | 38% | 20% | 9 menit |
| Penakar hujan tiap 15 menit | 11% | 10% | 11 menit |

**Peta kerawanan, hanya dari statistik hujan (ITU-R P.530).** Urutan link paling rawan cocok dengan gangguan terukur di Italia (korelasi peringkat 0,85),
tetapi jumlah jamnya hanya sekitar separuh dari yang terukur (10 dibanding 21 jam per tahun). Itu untuk batas 10 dB. Dengan batas tiap link, kecocokan urutannya turun ke 0,64 dan yang terukur hampir 4 kali perkiraan (5,9 dibanding 1,6 jam per tahun).
Di Belanda (2.696 sambungan searah di sekitar 1.700 jalur, 95 hari pada musim panas 2012) korelasi peringkatnya 0,83. Panjang link saja sudah memberi 0,78.
Untuk link 23 GHz sepanjang 5 km dengan cadangan 25 dB (kira-kira link tengah di Swedia dan Italia), perkiraannya 1,7–5,0 jam per tahun di 39 kota Indonesia (Palu terendah, Bogor tertinggi, Jakarta 3,8 jam), dibanding 8 menit di Gothenburg. Dengan cadangan 10 dB: Jakarta 24 jam, Gothenburg 2,3 jam.
Halaman Potensi Indonesia menghitungnya untuk kota, frekuensi, panjang link, dan cadangan sinyal lain.

Belum ada satu pun hasil di atas yang diuji dengan link di Indonesia.

```bash
# Unduh CML.tar, AWS.tar, dan RADref.tar (Juni-September) dari https://zenodo.org/records/22829808, ekstrak ke data/raw/openrainer/{cml,aws,radref}
.venv/Scripts/python pipeline/prepare_italy.py data/raw/openrainer data/processed/italy.npz
.venv/Scripts/python pipeline/radar_italy.py data/raw/openrainer/radref data/processed/italy.npz data/processed/italy_radar.npz <folder sementara>
.venv/Scripts/python pipeline/test_italy.py <tahap> <folder kerja>   # tahap berurutan: gothenburg, blocks, transfer, amount, rainonly
.venv/Scripts/python pipeline/potensi_indonesia.py
```

Angkanya tersimpan di `data/processed/italy_results.json`.

## Lisensi data

Suara film: model Piper news_tts, dari data suara CC BY-NC-SA 4.0 (nonkomersial), https://github.com/s-sakti/data_indsp_news_tts.
OpenMRG: CC BY-SA 4.0, SMHI dan Ericsson, https://doi.org/10.5281/zenodo.7107689.
OpenRainER: CC BY 4.0, Covi dan Roversi (ARPAE-SIMC, CNR-ISAC, Lepida ScpA), https://doi.org/10.5281/zenodo.10593848.
OpenMesh 2.0.0: CC BY 4.0, Columbia University, NYC Mesh, dan Tel Aviv University, https://doi.org/10.5281/zenodo.23283444. Penakar hujan ASOS: NOAA, domain publik.
Link Belanda 2012: CC BY 4.0, Aart Overeem, 4TU.ResearchData, https://doi.org/10.4121/7a692e36-c32f-4916-813b-c62d2566e8d8.
Hujan Kototabang 2025: CC BY 4.0, BRIN dan RISH Universitas Kyoto, https://zenodo.org/records/20823115.
Peta dasar Swedia, Italia, New York, dan Jakarta, serta titik menara Jakarta: © OpenStreetMap contributors, Open Database License (ODbL). Peta dasar Indonesia: Natural Earth, domain publik.
Font: Barlow Condensed dan Inter (SIL Open Font License 1.1), disimpan di `web/vendor/fonts/`.
#   R a i n e t  
 #   R a i n e t  
 
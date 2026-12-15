# Portofolio Praktikum Computer Vision — SIMUTEH (2330511031)

Repositori dan portofolio praktikum mata kuliah **Computer Vision** pada studi kasus **SIMUTEH (Sistem Pemeriksaan Mutu Daun Teh)** untuk kelompok tani teh rakyat Kabupaten Sukabumi.

## Identitas Mahasiswa
- **Nama:** Nazwa Syafiya Mirzal
- **NIM:** 2330511031
- **Kelas / Semester:** TI-7A / Semester 7
- **SEED Dataset Sintetis:** `1031` (4 digit terakhir NIM)
- **Dosen Pengampu:** Asriyanik, M.T.
- **Program Studi:** Teknik Informatika, Fakultas Sains dan Teknologi, Universitas Muhammadiyah Sukabumi (UMMI)
- **Tahun Akademik:** 2026/2027
- **Tautan Repository GitHub:** https://github.com/nazwasm/simuteh-2330511031

## Daftar Tag Rilis Repository
| Tag Rilis | Cakupan Pertemuan | Ringkasan Luaran |
| :--- | :--- | :--- |
| `v0.1-praproses` | P1–P4 | Akuisisi, pemilihan Kanal R, CLAHE kanal V (`2.0`, `8x8`), penapis Median `5x5`, `src/praproses.py`, `hasil/param_praproses.json` |
| `v0.2-tepi` | P5 | Deteksi tepi (Sobel, Prewitt, LoG, Canny) pada Kanal R |
| `v0.3-morfologi` | P6 | Operasi morfologi & analisis komponen terhubung (penghitungan luas dan jumlah bercak) |
| `v0.4-segmentasi` | P7 | Segmentasi daun & bercak serta penyetelan parameter (`jarak_min`, `se_tutup_daun`) dengan evaluasi IoU |
| `v0.5-fitur` | P9 | Ekstraksi fitur warna, bentuk, luas bercak, uji stabilitas cahaya, serta detektor titik kunci (ORB vs SIFT) |
| `v0.6-geometri` | P10 | Pelurusan perspektif nampan dan registrasi homografi (ORB + RANSAC) untuk pemantauan lintas waktu |
| `v0.7-klasifikasi` | P11 | Klasifikasi mutu daun teh berbasis fitur (SVM RBF, 5-fold CV) & evaluasi matriks kekeliruan |
| `v0.8-cnn` | P12 | Klasifikasi berbasis CNN (*transfer learning*: pelatihan kepala klasifikasi vs *fine-tuning*) |

## Struktur Folder Portofolio
```text
Portofolio_CV_2330511031_NazwaSyafiyaMirzal/
├── README.md
├── P1-P4/
│   ├── Laporan_EvalP1-4_2330511031_NazwaSyafiyaMirzal.pdf
│   ├── Slide_EvalP1-4_2330511031.pptx
│   └── Kode_EvalP1-4_2330511031.zip
├── P5-P6/
│   ├── Laporan_P5-P6_2330511031_Nazwa_Syafiya_Mirzal.pdf
│   ├── Slide_P5-P6_2330511031.pptx
│   └── Kode_P5-P6_2330511031.zip
└── P7-P12/
    ├── Kode_P7_2330511031.zip
    ├── Kode_P9_2330511031.zip
    ├── Kode_P10_2330511031.zip
    ├── Kode_P11_2330511031.zip
    └── Kode_P12_2330511031.zip
```

## Parameter Praproses Final (`v0.1-praproses`)
Tersimpan di `hasil/param_praproses.json` dengan kanal analisis utama **Kanal R** (indeks BGR `= 2`):
```json
{
  "lebar": 640,
  "gamma": 1.0,
  "clahe_clip": 2.0,
  "clahe_tile": 8,
  "penapis": "median",
  "kernel": 5,
  "sigma": 1.0,
  "tajam_k": 0.0
}
```

## Cara Menjalankan Ulang (Reprodusibilitas)
1. Pasang pustaka yang dibutuhkan:
   ```bash
   pip install -r requirements.txt
   ```
2. Bangkitkan dataset sintetis (60 citra, 3 kelas, 5 kondisi cahaya) dengan `SEED = 1031`:
   ```bash
   python src/buat_dataset_sintetis.py
   ```
3. Jalankan seluruh notebook di folder `notebook/` secara berurutan (mulai dari `B1`–`B5`, P5–P6, hingga P7–P12) menggunakan **Restart & Run All** (Google Colab atau Jupyter lokal).

## Ringkasan Hasil Utama (P1–P12, `SEED = 1031`)

### P1–P4 (`v0.1-praproses`) — Akuisisi & Praproses Citra
- **Kanal Warna Terpilih:** Kanal R unggul di seluruh kondisi cahaya (rerata kontras bercak kelas berat `7,03` dan kelas ringan `6,05`).
- **Kinerja Praproses Final:** Menaikkan rerata kontras bercak Kanal R sebesar **+43,4%** (`6,54` menjadi `9,38`) pada 40 citra berbercak di kelima kondisi cahaya.
- **Uji Bercak Palsu (20 Citra Sehat):** Menurunkan simpangan baku intensitas Kanal R sebesar **-22,6%** (`11,05` menjadi `8,55`) dengan `0` bercak palsu.
- **Standar Akuisisi Lapangan:** Jarak kamera tegak lurus `<= 22 cm` (`228,6 mm`) untuk lebar kerja `640 px` agar bercak `5 mm` tetap `>= 10 piksel`.

### P5 (`v0.2-tepi`) — Deteksi Tepi
- **Operator Terbaik:** **Canny** pada Kanal R hasil praproses unggul konsisten di seluruh 5 kondisi cahaya dengan rentang F1 `0,975–0,988`.
- **Konfigurasi Optimal:** Canny `sigma = 1`, ambang `100/200` menghasilkan **F1 Total `0,988`** (Recall Bercak Ringan `0,891`), sementara ambang `50/150` mencapai F1 Total `0,984` dengan Recall Bercak Ringan lebih tinggi (`0,914`).

### P6 (`v0.3-morfologi`) — Morfologi & Komponen Terhubung
- **Penekanan Galat Komponen:** Elemen struktur persegi `7×7` menekan galat jumlah komponen (`0,15` berat, `0,95` ringan, `0,15` sehat), sedangkan penyaringan `Luas + Kebulatan + Rasio` menghasilkan galat `1,25` (berat), `0,90` (ringan), dan `1,20` (sehat).
- **Akurasi Kelas Mutu `v0.3`:** Mencapai `0,92` pada kondisi normal dan kontras rendah, serta `0,83` pada kondisi gelap, terang, dan bayangan.

### P7 (`v0.4-segmentasi`) — Segmentasi Daun & Bercak
- **Penyetelan & Evaluasi:** Penyetelan pada 30 citra ganjil memilih `jarak_min = 5` dan `se_tutup_daun = 21`. Pada 30 citra genap (uji), alur segmentasi meraih **akurasi `1,0000` (100%)**, `IoU_daun = 0,9953`, `IoU_bercak = 0,8233`, `galat_persen = 0,1709`, dan `galat_jumlah = 0,0333`.

### P9 (`v0.5-fitur`) — Ekstraksi Fitur & Titik Kunci
- **Fitur Paling Diskriminatif & Tahan Cahaya** (`F_kelas >= 1`, `F_kelas / F_kondisi >= 5`): `persen_bercak` (`F_kelas = 18,996`), `rerata_luas_bercak` (`14,647`), `hue02` (`12,880`), `jumlah_bercak` (`11,118`), dan `persen_kuning` (`7,593`).
- **Detektor Titik Kunci (`teh_041` praproses):** **ORB** jauh lebih cepat (`3,0 ms`, `463` keypoint, `96%` di sekitar bercak) dibandingkan **SIFT** (`51,8 ms`, `250` keypoint, `42%` di sekitar bercak).

### P10 (`v0.6-geometri`) — Transformasi Geometri & Registrasi
- **Pelurusan Perspektif Nampan:** Akurat pada kondisi `normal` (`IoU 0,993`, galat `1,93 px`), `terang` (`IoU 0,994`, `2,33 px`), `kontras_rendah` (`IoU 0,991`, `2,21 px`), dan `gelap` (`IoU 0,937`), sementara kondisi `bayangan` paling menantang (`IoU 0,347`).
- **Registrasi Homografi (ORB + RANSAC):** Berhasil mendeteksi `3` dari `3` bercak baru pada pemantauan lintas waktu (`inlier 35/40`, galat `5,90 px`).

### P11 (`v0.7-klasifikasi`) — Klasifikasi Mutu Berbasis Fitur
- **Model Terbaik:** **SVM RBF** (*grid search* 40 kombinasi × 5-fold CV; `C = 1`, `gamma = 1`, `kernel = 'rbf'`) meraih `F1 makro CV = 0,992` serta **akurasi `0,983`** dan **F1 makro `0,983`** pada uji 60 citra (F1 kelas berat `1,000`, sehat `0,976`, ringan `0,974`).

### P12 (`v0.8-cnn`) — Klasifikasi Berbasis CNN / Transfer Learning
- **Perbandingan Strategi:** Pelatihan kepala klasifikasi saja (`15 epoch`, `28 detik`) meraih **akurasi validasi terbaik `0,950`** (`F1 makro 0,950`), lebih stabil dibandingkan *fine-tuning* (`5 epoch`, `49 detik`, akurasi validasi `0,917`, `F1 makro 0,918`) pada ukuran dataset terbatas.

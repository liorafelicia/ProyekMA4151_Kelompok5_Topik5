# Tugas Besar Kriptografi - Kelompok 5
# Topik 5: Pollard p−1 Dua Tahap dan Analisis Kehalusan

Program ini digunakan untuk memfaktorkan bilangan dengan metode Pollard p−1 (tahap 1 dan tahap 2), menguji kehalusan p−1 terhadap fungsi Dickman, menguji serangan pada modulus RSA, dan mengurai bilangan secara bertahap.

> **Keterangan:** Seluruh kode program, pengujian, dan pembuatan grafik dimuat dalam satu notebook, `Program_Topik5.ipynb`. Tidak ada folder `src/`, `tests/`, atau `data/`, dan tidak ada skrip terpisah. Berkas data dan grafik dihasilkan saat notebook dijalankan.

## Kebutuhan

- Google Colab, atau Python 3 dengan Jupyter Notebook (program dijalankan dengan versi 3.13)
- `matplotlib` untuk pembuatan grafik (tercantum di `requirements.txt`)

Fungsi teori bilangan dibuat secara mandiri.

## Isi Program

| Bagian notebook | Isi |
|---|---|
| Fungsi Umum | gcd, pangkat modular, saringan prima, Miller-Rabin 12 basis |
| Tahap 1 | Pollard p−1 tahap 1 (W5.1, W5.2, Q5.1, Q5.2) |
| Tahap 2 dan Implementasi Tahap 2 | Pollard p−1 tahap 2 dan eksperimennya (W5.3, Q5.3) |
| Algoritma P 5.3 dan Uji P 5.3 | Miller-Rabin 13 basis, *perfect power*, pengurai bertahap |
| Kehalusan dan Fungsi Dickman | Fraksi p−1 yang halus (W5.4, Q5.4) |
| Uji pada Modulus RSA | Uji pada prima biasa dan prima aman (W5.5, Q5.7) |
| Eksperimen P5.3 dan Integrasi | Uji integrasi, eksperimen pengurai, kesimpulan |
| Lingkungan eksekusi | Menampilkan spesifikasi mesin |

## Instalasi dan Menjalankan

### Google Colab

1. Buka [Google Colab](https://colab.research.google.com).
2. Unggah `Program_Topik5.ipynb`.
3. Pilih **Runtime → Run all**.

### Jupyter di Komputer Sendiri

1. Pasang Python 3.
2. Buka terminal di folder program, lalu pasang pustaka:

   ```bash
   pip install -r requirements.txt notebook
   ```

3. Jalankan Jupyter:

   ```bash
   jupyter notebook Program_Topik5.ipynb
   ```

4. Pilih **Run → Run All Cells**.

Jalankan sel berurutan dari atas ke bawah karena sel bawah memakai fungsi dari sel atas.

## Waktu Eksekusi

Waktu eksekusi bergantung pada device yang dipakai. Percobaan ini memakan waktu sekitar 15 menit dengan spesifikasi sebagai berikut.

| Komponen | Keterangan |
|---|---|
| Sistem operasi | Windows 11 (build 26300) |
| CPU | AMD Ryzen 5 7500F (6 inti, 12 *thread*) |
| RAM | 31,6 GB |
| GPU | NVIDIA GeForce RTX 4070 Ti SUPER (tidak dipakai) |
| Python | 3.13.3 |

Seluruh perhitungan hanya memakai CPU.

## Membuat Ulang Grafik

Semua grafik dibuat otomatis saat seluruh sel dijalankan.

| Grafik | Berkas |
|---|---|
| Tabel selisih dan pemangkatan langsung | hanya tampil di notebook |
| Fraksi p−1 yang halus dan fungsi Dickman | `gambar1_fraksi_halus_vs_B.png` |
| Tahap terberat pengurai per kategori | `gambar3_pengurai_tahap.png` |
| Pengaruh B1 pada pengurai | `gambar4_pengurai_B1.png` |

## Berkas Data

| Berkas | Isi |
|---|---|
| `exp3_biaya_B2.csv` | Biaya tahap 2 untuk berbagai B2 |
| `exp3_strategi.csv` | Perbandingan strategi B1 dan B2 |
| `exp3_blok_gcd.csv` | Pengaruh ukuran blok gcd |
| `exp4_rincian.csv` | Hasil pengurai per bilangan |
| `exp4_kategori.csv` | Ringkasan keberhasilan per kategori |
| `exp4_tahap.csv` | Tahap terberat per kategori |
| `exp4_B1_acak.csv` | Pengaruh B1 pada bilangan acak |

Grafik dan data tersimpan di folder kerja. Di Colab, unduh berkas melalui panel **Files**.

## Reproduksi Hasil

Bilangan acak memakai *seed* tetap, sehingga hasil selain waktu sama di setiap percobaan.

| Bagian | Seed |
|---|---|
| W5.3 dan W5.5 | 4151 |
| W5.4 | 54 |
| Eksperimen P5.3 | 5300 |
| Basis acak Miller-Rabin | 2026 |

# Kalkulator Nilai Ujian

Aplikasi web sederhana dan responsif untuk menghitung nilai akhir ujian dengan jumlah soal serta bobot pengali yang dapat diatur secara dinamis. Berjalan sepenuhnya di browser (*client-side*) sehingga aman, ringan, dan dapat digunakan secara *offline*.

## Tautan Web (GitHub Pages)
Buka kalkulator langsung melalui tautan berikut *(ganti `username-kamu` dengan username GitHub kamu)*:

```text
https://github.com/TimothyBaron/kalkulator-nilai/tree/main
```

## Fitur Utama
- **Jumlah Soal & Pengali Dinamis:** Default `25` soal (×1), `10` soal (×2), dan `5` soal (×3) yang dapat diubah sesuai kebutuhan ujian.
- **Poin Tambahan:** Mendukung input poin bonus untuk Romawi II (`B1`) dan Romawi III (`C1`).
- **Pembulatan Otomatis:** Menampilkan nilai akhir asli (desimal) sekaligus nilai yang sudah dibulatkan ke satuan terdekat (`Math.round`).
- **Validasi Real-time:** Peringatan otomatis jika input melebihi batas jumlah soal, bernilai negatif, bukan bilangan bulat, atau pembagi bernilai nol.
- **Simpan Pengaturan Otomatis:** Konfigurasi jumlah soal, pengali, dan pilihan tema tersimpan di `localStorage` browser sehingga tidak hilang saat halaman di-*refresh*.
- **Mode Gelap (Dark Mode):** Mendukung tema terang/gelap yang otomatis mengikuti pengaturan perangkat dan dapat diubah manual.
- **100% Offline:** Dibangun dengan HTML, CSS, dan JavaScript murni dalam satu file tanpa dependensi eksternal.

## Rumus Perhitungan
```text
Nilai Akhir = (((A × bobotA + B × bobotB + C × bobotC) / Total Maks) × 100) + B1 + C1
```

**Keterangan:**
- `A`, `B`, `C`: Jumlah jawaban benar pada Romawi I, II, dan III.
- `bobotA`, `bobotB`, `bobotC`: Pengali untuk masing-masing romawi (default `1`, `2`, `3`).
- `B1`, `C1`: Poin tambahan Romawi II dan III.
- `Total Maks`: `(Jumlah Soal A × bobotA) + (Jumlah Soal B × bobotB) + (Jumlah Soal C × bobotC)`.

*Pada pengaturan default (`25`, `10`, `5` dengan pengali `1`, `2`, `3`), nilai `Total Maks` adalah `60`. Jika semua soal benar tanpa poin tambahan, nilai akhir tepat **100**.*

## Cara Penggunaan
1. Atur **Jumlah Soal** dan **Pengali** tiap romawi (atau gunakan nilai default).
2. Masukkan jumlah jawaban benar siswa dan poin tambahan (jika ada).
3. Nilai akhir asli, nilai dibulatkan, rincian skor, dan rumus aktual akan langsung dihitung otomatis.
4. Klik **Reset Nilai** untuk mengosongkan input siswa dan melanjutkan ke siswa berikutnya (kursor otomatis kembali ke kolom Romawi I).
5. Klik **Uji Benar Semua** untuk memastikan konfigurasi menghasilkan nilai **100**.
6. Klik **Reset Default** jika ingin mengembalikan jumlah soal dan pengali ke pengaturan awal.

## Cara Menjalankan secara Lokal
1. Unduh file `index.html`.
2. Klik dua kali file tersebut untuk membukanya langsung di browser (Chrome, Edge, Safari, atau Firefox) tanpa perlu server atau koneksi internet.

## Teknologi yang Digunakan
- HTML5
- CSS3 (CSS Variables & Flexbox/Grid)
- JavaScript (Vanilla JS)

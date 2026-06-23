# Manipulasi Citra Digital Menggunakan OpenCV

Proyek ini merupakan tugas individu untuk mata kuliah **Pengolahan Sinyal Digital**. Proyek ini mendemonstrasikan implementasi operasi matematis dasar dan transformasi non-linear pada citra digital menggunakan pustaka OpenCV, NumPy, dan Matplotlib di lingkungan Python.

## 👤 Identitas Mahasiswa
* **Nama:** Brucad Al Magribi
* **NIM:** [Masukkan NIM Anda]
* **Program Studi:** Teknik Informatika
* **Universitas:** Universitas Darussalam Gontor

---

## 📝 Deskripsi Singkat Project
Project ini berfokus pada eksperimen manipulasi citra digital untuk memahami bagaimana operasi matematis sederhana dapat mengubah karakteristik visual suatu gambar. Eksperimen meliputi pembacaan citra, konversi ruang warna, penyesuaian dimensi, penggabungan linear dua citra, hingga penerapan transformasi intensitas (*Point Processing*) seperti citra negatif, transformasi logaritmik, dan koreksi gamma. 

Analisis difokuskan pada perubahan nilai pixel, visualisasi histogram, pengaruhnya terhadap *brightness*, kontras, serta detail spasial objek.

---

## 🖼️ Citra yang Digunakan
Eksperimen ini menggunakan dua buah citra dengan karakteristik pencahayaan yang kontras untuk mempermudah analisis efek transformasi:
1. **Citra 1 (`image1.png`):** Sebuah foto interior ruangan dengan pencahayaan minim (*low-light/underexposed*) yang menampilkan jam dinding tua dan lampu meja (dominan pixel gelap/kontras rendah).
2. **Citra 2 (`image2.png`):** Sebuah foto area konservasi kebun botani yang terang menderang (*well-lit/vibrant*) di bawah kubah kaca (dominan pixel terang/kontras tinggi).

---

## 📚 Library yang Digunakan
Proyek ini dibangun menggunakan ekosistem Python 3.12 dengan pustaka standar pemrosesan citra berikut:
* `opencv-python` (OpenCV) - Untuk operasi pembacaan, konversi warna, pencampuran, dan pengubahan ukuran citra.
* `numpy` - Untuk manipulasi array matriks numerik citra secara efisien dan komputasi non-linear.
* `matplotlib` - Untuk plotting citra, visualisasi multi-plot, dan pembuatan analisis histogram warna.

---

## 🚀 Cara Menjalankan Notebook
### 1. Kloning Repositori
```bash
git clone [https://github.com/](https://github.com/)[Username-GitHub-Anda]/manipulasi-citra-digital.git
cd manipulasi-citra-digital
# Pengolahan Citra Digital: Kecerahan dan Histogram (Python)

Repository ini berisi source code **pengolahan citra digital** menggunakan bahasa pemrograman **Python**. Program ini bertujuan untuk mempelajari manipulasi **kecerahan citra** serta analisis **histogram grayscale dan RGB**, termasuk penerapan **Histogram Stretching, Histogram Equalization, dan CLAHE**.

## Deskripsi Program
Program membaca sebuah citra digital, kemudian melakukan:
1. Penyesuaian kecerahan (gelap dan terang)
2. Visualisasi citra asli dan hasil manipulasi
3. Analisis histogram grayscale dan RGB
4. Peningkatan kualitas citra menggunakan teknik histogram

Program dijalankan pada lingkungan **Google Colab** dengan fitur upload file secara langsung.

## Fitur
- Upload citra secara interaktif
- Penyesuaian kecerahan citra (brightness adjustment)
- Konversi citra ke grayscale
- Visualisasi histogram grayscale
- Visualisasi histogram RGB
- Histogram Stretching
- Histogram Equalization
- Contrast Limited Adaptive Histogram Equalization (CLAHE)

## Teknologi yang Digunakan
- Python
- OpenCV (cv2)
- NumPy
- Matplotlib
- Google Colab

## Alur Kerja Program
1. Pengguna mengunggah citra.
2. Citra dibaca dan dikonversi ke format RGB.
3. Kecerahan citra diubah menjadi lebih gelap dan lebih terang.
4. Citra ditampilkan berdampingan (asli, gelap, terang).
5. Histogram grayscale dan RGB ditampilkan untuk masing-masing citra.
6. Dilakukan operasi:
   - Histogram Stretching
   - Histogram Equalization
   - CLAHE
7. Hasil dan histogram dari setiap metode divisualisasikan.

## Metode Pengolahan Citra
- **Brightness Adjustment**  
  Mengalikan nilai piksel dengan faktor tertentu.

- **Histogram Stretching**  
  Normalisasi nilai piksel agar tersebar merata pada rentang 0–255.

- **Histogram Equalization**  
  Meningkatkan kontras citra secara global.

- **CLAHE**  
  Meningkatkan kontras citra secara adaptif dengan membatasi amplifikasi noise.

## Contoh Analisis
- Citra gelap menghasilkan histogram yang terkonsentrasi pada nilai rendah.
- Citra terang menghasilkan histogram yang bergeser ke nilai tinggi.
- CLAHE memberikan hasil kontras yang lebih seimbang dibanding equalization biasa.

## Tujuan Pembelajaran
- Memahami konsep dasar pengolahan citra digital
- Menganalisis distribusi intensitas piksel menggunakan histogram
- Menerapkan teknik peningkatan kualitas citra
- Melatih penggunaan library OpenCV dan Matplotlib

## Cara Menjalankan Program
1. Buka Google Colab.
2. Upload file `.ipynb` dari repository ini.
3. Jalankan seluruh cell secara berurutan.
4. Unggah citra saat diminta oleh program.

## Lisensi
Proyek ini dibuat untuk keperluan pembelajaran dan akademik.  
Bebas digunakan sebagai referensi dengan mencantumkan sumber.

# Pengolahan Citra Digital

Repository ini digunakan sebagai wadah tugas, praktikum, dan eksperimen pada mata kuliah **Pengolahan Citra Digital**.  
Seluruh notebook, kode program, dan contoh citra di sini bertujuan untuk mendukung pemahaman konsep dasar hingga penerapan pengolahan citra secara praktis.

---

## 🎯 Tujuan Mata Kuliah

Secara umum, mata kuliah Pengolahan Citra Digital bertujuan agar mahasiswa mampu:

- Memahami representasi citra digital (spatial domain & frequency domain).
- Melakukan **pra-pemrosesan citra**: peningkatan kualitas (enhancement), peredaman derau (denoising), dan transformasi dasar.
- Menerapkan berbagai **filter spasial** dan **filter frekuensi**.
- Melakukan **restorasi citra** yang terdegradasi oleh noise atau blur.
- Melakukan **segmentasi citra** untuk memisahkan objek dari latar belakang.
- Menyiapkan citra untuk proses lanjutan seperti ekstraksi fitur dan pengenalan pola.

---

## 🧠 Topik Utama yang Dibahas

Topik yang biasanya muncul dalam perkuliahan/praktikum antara lain:

1. **Dasar-dasar Citra Digital**
   - Representasi citra (grayscale, RGB, binary).
   - Sampling, quantization, dan histogram citra.

2. **Peningkatan Kualitas Citra (*Image Enhancement*)**
   - Transformasi intensitas (kontras, brightening, stretching).
   - Histogram equalization.
   - Filter spasial linier & non-linier (mean, median, dll.).

3. **Restorasi Citra (*Image Restoration*)**
   - Model degradasi citra.
   - Penanganan derau (salt & pepper, Gaussian, dsb.).
   - Penerapan filter untuk pemulihan kualitas citra.

4. **Transformasi Frekuensi**
   - Transformasi Fourier 2D secara konsep.
   - Penerapan filter low-pass / high-pass di domain frekuensi (secara teori atau praktikum sederhana).

5. **Segmentasi Citra**
   - Thresholding global dan lokal.
   - Pendekatan berbasis *discontinuity* (deteksi tepi).
   - Pendekatan berbasis *similarity* (region growing, clustering, dll. – jika dibahas).

6. **Tahap Lanjutan (opsional)**
   - Ekstraksi fitur sederhana.
   - Pengenalan objek (pattern recognition) dasar.

Tidak semua topik harus muncul di satu semester; repository ini bisa berkembang seiring tugas yang dikerjakan.

---

## 📁 Struktur Repository

Struktur dapat berkembang, namun secara umum diarahkan seperti berikut:

```text
Pengolahan-Citra/
├── Segmentasi_Citra.ipynb     # Praktikum/tugas: segmentasi berbasis deteksi tepi
├── README.md                  # Dokumentasi utama (berkas ini)
└── (opsional, ke depan)
    ├── Enhancement/           # Notebook terkait peningkatan kualitas citra
    ├── Restoration/           # Notebook terkait restorasi citra ber-noise
    ├── Data/                  # Citra uji (landscape, portrait, dsb.)
    └── Results/               # Hasil pemrosesan yang diekspor

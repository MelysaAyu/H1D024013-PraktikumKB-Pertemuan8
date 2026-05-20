# H1D024013-PraktikumKB-Pertemuan8: Implementasi Convolutional 
---

## 📝 Penjelasan Kode Per Langkah

* **Langkah 1 (Ekstraksi Data):** Menggunakan modul `zipfile` untuk mengekstrak berkas `rockpaperscissors.zip` dan secara otomatis merapikan struktur foldernya agar sesuai dengan kebutuhan *pipeline* model
* **Langkah 2 (Import Library):** Memanggil semua pustaka utama seperti `tensorflow` dan `keras` untuk membangun jaringan saraf, serta `numpy` dan `pandas` untuk pemrosesan data
* **Langkah 3 (Prapemrosesan Gambar):** Mengonfigurasi `ImageDataGenerator` untuk mengubah skala nilai piksel menjadi rentang `0-1` (*rescale*) serta membagi data secara otomatis menjadi **80% data latih (Training)** dan **20% data validasi (Validation)**]
* **Langkah 4 (Arsitektur Model CNN):** Membangun struktur jaringan `Sequential` yang terdiri dari 3 lapis `Conv2D` untuk ekstraksi fitur spasial, 3 lapis `MaxPooling2D` untuk reduksi dimensi, `Flatten` untuk meratakan matriks menjadi vektor tunggal, dan `Dense` sebagai pengklasifikasi 
* **Langkah 5 (Kompilasi Model):** Menentukan parameter latih menggunakan fungsi `compile()` dengan *loss function* `categorical_crossentropy` (klasifikasi multi-kelas) dan *optimizer* `adam`
* **Langkah 6 (Pelatihan Model):** Melakukan proses *fitting* atau pelatihan model menggunakan fungsi `model.fit()` sebanyak 10 *epochs* memanfaatkan otomatisasi pelabelan dari generator
* **Langkah 7 (Evaluasi Performa):** Mengukur kinerja final model terhadap data validasi menggunakan `model.evaluate()` untuk mendapatkan nilai *Loss* dan Akurasi akhir
* **Langkah 8 (Prediksi):** Memanggil fungsi `model.predict()` untuk menghasilkan matriks nilai distribusi probabilitas prediksi dari tiap kelas gambar

---

## 🛠️ Detail Arsitektur Model 
Model CNN yang dibangun memiliki susunan layer sebagai berikut
1. **Conv2D Layer 1:** 32 filters, kernel (3,3), aktivasi `ReLU`, input shape (150, 150, 3)
2. **MaxPooling2D 1:** Ukuran filter (2,2)[cite: 175].
3. **Conv2D Layer 2:** 64 filters, kernel (3,3), aktivasi `ReLU`
4. **MaxPooling2D 2:** Ukuran filter (2,2)
5. **Conv2D Layer 3:** 128 filters, kernel (3,3), aktivasi `ReLU`
6. **MaxPooling2D 3:** Ukuran filter (2,2)
7. **Flatten Layer:** Mengubah output map menjadi satu dimensi vektor
8. **Dense Layer (Hidden):** 512 neuron dengan fungsi aktivasi `ReLU`
9. **Dense Layer (Output):** 3 neuron dengan fungsi aktivasi `Softmax` (Representasi kelas: *Rock*, *Paper*, *Scissors*)

---
## 📊 Hasil Akhir
* Model berhasil dilatih secara stabil sepanjang 10 epoch
* Fungsi pelabelan otomatis berbasis direktori (`ImageDataGenerator`) sukses membedakan setiap kelas gambar tanpa perlu pelabelan manual
---

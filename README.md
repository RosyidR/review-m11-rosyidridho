# Review Paper dan GitHub: Analisis Sentimen Bahasa Indonesia dengan IndoBERT (IndoNLU)

**Nama:** Rosyid Ridho  
**NPM:** 1052600049  
**Mata kuliah:** The Implementation of Artificial Intelligence (Pertemuan 11)

## 1. Deskripsi permasalahan

Klinik menerima ulasan pasien dalam bentuk teks. Kalau dibaca satu per satu secara manual, jumlahnya terlalu banyak dan memakan waktu.

Analisis sentimen membantu dengan mengelompokkan teks secara otomatis. Input-nya berupa kalimat bahasa Indonesia, dan output-nya salah satu dari tiga label: positive, neutral, atau negative. Contohnya, "Dokternya ramah, tapi antrenya hampir dua jam." termasuk negative.

Menurut Wilie dkk. (2020), bahasa Indonesia banyak dipakai di internet, tetapi riset NLP-nya berjalan lambat karena sumber dayanya terbatas. Selain itu, bahasa Indonesia sulit bagi komputer karena banyak singkatan dan bahasa gaul, seperti "gak" dan "bgt", serta campuran bahasa Inggris atau daerah.

Saya memilih topik ini karena saya bekerja di bidang kesehatan.

## 2. Ringkasan metode

Metode yang dipakai adalah Deep Learning dengan IndoBERT, yaitu model BERT yang dilatih khusus untuk bahasa Indonesia. Model ini berbasis Transformer, sehingga makna sebuah kata dibaca berdasarkan kata-kata di sekitarnya.

Prosesnya terdiri dari dua tahap. Pada tahap pre-training, model dilatih dengan Indo4B, kumpulan sekitar 4 miliar kata dari media sosial, blog, berita, dan situs web. Pada tahap fine-tuning, model dilatih lagi dengan 11.000 kalimat SmSA yang sudah berlabel. Perbedaannya, pre-training belajar bahasa umum, sedangkan fine-tuning belajar tugas khusus.

Model tidak dilatih dari nol karena butuh data yang sangat besar dan waktu GPU yang lama.

## 3. Alur proses

### 3.1 Pra-pemrosesan

Dataset SmSA terdiri dari 11.000 data latih, 1.260 data validasi, dan 500 data uji. Setiap kalimat dipecah menjadi token oleh tokenizer IndoBERT, lalu diubah menjadi angka, karena komputer hanya bisa menghitung angka. Panjang kalimat dalam satu batch disamakan dengan padding, maksimum 512 token. Attention mask dipakai supaya model mengabaikan token kosong.

### 3.2 Pemodelan

Model yang dipakai adalah `indobert-base-p1`, dengan 12 lapisan dan sekitar 124 juta parameter. Di atasnya ada lapisan klasifikasi dengan 3 output. Model dilatih dengan optimizer Adam, learning rate 3e-6, dan batch 32. Learning rate-nya kecil supaya pengetahuan dari pre-training tidak rusak.

### 3.3 Evaluasi

Model dievaluasi pada data validasi dengan akurasi, F1, recall, dan precision. Ketiga metrik terakhir memakai rata-rata macro. Akurasi saja tidak cukup karena model yang selalu menebak "positif" bisa terlihat bagus, padahal tidak menemukan satu pun keluhan. Label data uji disamarkan, jadi hasil yang saya laporkan berasal dari data validasi.

## 4. Kelebihan dan keterbatasan

### Kelebihan

- Training cepat: 1 epoch selesai dalam 2 menit 41 detik di GPU T4, dengan akurasi validasi 0,93 dan F1 0,90. Menurut saya, ini berguna karena mahasiswa bisa melatih model tanpa GPU sendiri.
- Dataset, kode, dan model tersedia terbuka, sehingga hasilnya bisa dicoba ulang oleh orang lain.

### Keterbatasan

- Label tidak seimbang: hanya 1.148 dari 11.000 data latih berlabel netral. Akibatnya, model kemungkinan lebih sering salah menebak kalimat netral.
- Data latihnya bukan khusus ulasan klinik. Kalau dipakai untuk ulasan pasien, akurasinya mungkin turun karena istilahnya berbeda, jadi perlu diuji dulu dengan ulasan klinik.
- Training membutuhkan GPU. Di runtime tanpa GPU, notebook langsung error.
- Kode perlu disesuaikan: `num_workers` terlalu besar untuk Colab, dan parameter `lowercase=True` di notebook ternyata tidak dipakai oleh kelas dataset-nya.

## 5. Insight

Sebelum fine-tuning, keyakinan model pada tiga kalimat contoh hanya sekitar 35-38%, hampir sama dengan menebak acak. Setelah 1 epoch, naik menjadi 90-98%. Dari sini saya memahami bahwa model tetap perlu dilatih untuk tugas khusus.

Dari error CUDA, saya belajar untuk memeriksa runtime sebelum menjalankan kode.

Untuk mini project, saya ingin menerapkan pendekatan ini pada ulasan klinik. Langkah pertamanya adalah menguji model ini pada beberapa ulasan klinik buatan sendiri.

## 6. Uji coba di Google Colab

Notebook: [finetune_smsa.ipynb](https://colab.research.google.com/github/IndoNLP/indonlu/blob/master/examples/finetune_smsa.ipynb)

**Hasil validasi setelah 1 epoch**

![Hasil validasi di Google Colab](images/hasil-validasi.png)

**Prediksi tiga kalimat contoh setelah fine-tuning**

![Prediksi kalimat contoh di Google Colab](images/hasil-kalimat.png)

**Perubahan dari notebook asli**

Saya menjalankan notebook di Google Colab dengan GPU T4. Saya menambahkan perintah `git clone` karena folder `utils` dan `dataset` tidak ikut terbuka di Colab. Jumlah epoch saya ubah dari 5 menjadi 1 karena hanya untuk uji coba dan menghemat waktu GPU. Nilai `num_workers` saya ubah dari 16 menjadi 2 karena Colab menyarankan maksimum 2 proses. Kalau lebih, pemuatan data bisa lambat atau macet.

**Kendala**

Awalnya muncul error `Torch not compiled with CUDA enabled` pada baris `model.cuda()`. Penyebabnya, runtime awal belum memakai GPU, sedangkan perintah itu membutuhkan GPU NVIDIA. Saya mengatasinya dengan mengganti runtime ke T4 GPU, lalu menjalankan ulang semua sel dari awal karena pergantian runtime menghapus file dan variabel.

**Hasil**

Setelah 1 epoch, akurasi validasi mencapai 0,93 dan F1 0,90.

| Kalimat | Sebelum fine-tuning | Sesudah fine-tuning |
|---|---|---|
| Bahagia hatiku melihat pernikahan putri sulungku yang cantik jelita | neutral (37,8%) | positive (96,6%) |
| Budi pergi ke pondok indah mall membeli cakwe | neutral (35,1%) | neutral (90,0%) |
| Dasar anak sialan!! Kurang ajar!! | negative (38,5%) | negative (98,5%) |

Menurut saya, ini menunjukkan bahwa setelah fine-tuning model sudah bisa membedakan sentimen kalimat.

## 7. Sumber

- **Paper:** Wilie, B., dkk. (2020). *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding*. AACL-IJCNLP 2020. [arXiv:2009.05387](https://arxiv.org/abs/2009.05387) · [ACL Anthology](https://www.aclweb.org/anthology/2020.aacl-main.85.pdf)
- **Repositori acuan:** [IndoNLP/indonlu](https://github.com/IndoNLP/indonlu)
- **Dataset:** [SmSA](https://github.com/IndoNLP/indonlu/tree/master/dataset/smsa_doc-sentiment-prosa)
- **Model:** [indobenchmark/indobert-base-p1](https://huggingface.co/indobenchmark/indobert-base-p1)

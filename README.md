# Review Paper dan GitHub: Analisis Sentimen Bahasa Indonesia dengan IndoBERT (IndoNLU)

**Nama:** Rosyid Ridho  
**NPM:** 1052600049  
**Mata kuliah:** The Implementation of Artificial Intelligence (Pertemuan 11)

<!-- Teks di dalam tanda komentar ini tidak tampil di GitHub. Hapus setelah bagiannya selesai ditulis. -->

## 1. Deskripsi permasalahan

<!--
- Masalah nyata apa yang diselesaikan, dan siapa yang membutuhkannya?
- Apa input dan output-nya? (teks -> positive / neutral / negative)
- Mengapa bahasa Indonesia menjadi tantangan tersendiri?
-->

_Belum diisi._

## 2. Ringkasan metode

<!--
- Apa itu IndoBERT, dan data apa yang dipakai untuk pre-training?
- Apa bedanya pre-training dan fine-tuning?
- Mengapa memakai model pre-trained, bukan melatih dari nol?
-->

_Belum diisi._

## 3. Alur proses

### 3.1 Pra-pemrosesan

<!-- Lihat sel "Prepare Dataset": pembagian data, tokenisasi, padding, attention mask. -->

_Belum diisi._

### 3.2 Pemodelan

<!-- Lihat sel "Load Model" dan "Fine Tuning": model, optimizer, learning rate, epoch, batch size. -->

_Belum diisi._

### 3.3 Evaluasi

<!-- Metrik apa yang dipakai? Mengapa akurasi saja tidak cukup kalau jumlah tiap label tidak seimbang? -->

_Belum diisi._

## 4. Kelebihan dan keterbatasan

### Kelebihan

_Belum diisi._

### Keterbatasan

<!-- Pikirkan: keseimbangan label, kebutuhan GPU, bahasa gaul, sarkasme, umur kode. -->

_Belum diisi._

## 5. Insight

<!-- Apa yang baru Anda pahami? Apa yang akan Anda pakai atau ubah untuk mini project? -->

_Belum diisi._

## 6. Uji coba di Google Colab

Notebook: [finetune_smsa.ipynb](https://colab.research.google.com/github/IndoNLP/indonlu/blob/master/examples/finetune_smsa.ipynb)

**Hasil validasi setelah 1 epoch**

![Hasil validasi di Google Colab](images/hasil-validasi.png)

**Prediksi tiga kalimat contoh setelah fine-tuning**

![Prediksi kalimat contoh di Google Colab](images/hasil-kalimat.png)

<!--
Tulis dengan kata-kata sendiri:
- Apa yang diubah dari notebook asli (epoch, num_workers) dan alasannya?
- Error apa yang muncul dan bagaimana mengatasinya?
- Apa arti hasilnya?
-->

_Penjelasan belum diisi._

## 7. Sumber

- **Paper:** Wilie, B., dkk. (2020). *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding*. AACL-IJCNLP 2020. [arXiv:2009.05387](https://arxiv.org/abs/2009.05387) · [ACL Anthology](https://www.aclweb.org/anthology/2020.aacl-main.85.pdf)
- **Repositori acuan:** [IndoNLP/indonlu](https://github.com/IndoNLP/indonlu)
- **Dataset:** [SmSA](https://github.com/IndoNLP/indonlu/tree/master/dataset/smsa_doc-sentiment-prosa)
- **Model:** [indobenchmark/indobert-base-p1](https://huggingface.co/indobenchmark/indobert-base-p1)

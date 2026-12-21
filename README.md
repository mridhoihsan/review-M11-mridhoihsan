# Review Paper dan GitHub: Klasifikasi Otomatis Dokumen Hukum Menggunakan Legal-BERT

**Nama:** M. Ridho Ihsan<br>
**NPM:** 1052600029<br>
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan
Lembaga hukum menangani ribuan dokumen setiap harinya seperti berkas perkara, surat permohonan, putusan, dan perjanjian. Pengelompokan atau disposisi dokumen secara manual memakan waktu lama, rentan terhadap *human error*, dan menghambat efisiensi administrasi internal. Dengan model pemrosesan bahasa alami (*Natural Language Processing*), sistem IT dapat mengklasifikasikan kategori dokumen hukum secara otomatis dan cepat.
**Jenis data:** teks (dokumen/artikel hukum)

## 2. Referensi
| | |
|---|---|
| **Judul paper** | LEGAL-BERT: The Muppets straight out of Law School |
| **Penulis & tahun** | Ilias Chalkidis, Manos Fergadiotis, Prodromos Malakasiotis, Nikolaos Aletras, Ion Androutsopoulos (2020) |
| **Jurnal / konferensi** | Findings of the Association for Computational Linguistics: EMNLP 2020 |
| **DOI / link paper** | https://doi.org/10.18653/v1/2020.findings-emnlp.261 |
| **Repositori GitHub** | https://github.com/coastalcph/lex-glue |

## 3. Metode
Paper ini menggunakan **Deep Learning berbasis Transformer** dengan arsitektur **BERT (*Bidirectional Encoder Representations from Transformers*)** yang dilatih ulang (*pre-trained*) khusus menggunakan korpus teks hukum, yaitu **Legal-BERT**. Model ini dipilih karena mampu memahami konteks istilah hukum yang spesifik (misalnya perbedaan arti kata "putusan", "gugatan", atau "perkara" dibanding bahasa sehari-hari) jauh lebih baik daripada model umum atau Machine Learning klasik.

## 4. Alur Proses
1. **Data:** korpus dokumen hukum yang terdiri dari berbagai kategori (misalnya pada eksperimen ini disimulasikan dengan kategori: Perdata, Pidana, Tata Usaha Negara, dan Kontrak/Perjanjian).
2. **Pra-pemrosesan:** pembersihan teks (*text cleaning*), tokenisasi, serta konversi teks menjadi representasi angka (*embedding* atau TF-IDF sebagai pembanding).
3. **Pemodelan:** melatih model klasifikasi teks untuk memprediksi kategori dokumen. Pada uji coba Colab, dilakukan eksperimen baseline menggunakan `TF-IDF + Logistic Regression` sebelum membandingkannya dengan pendekatan berbasis Transformer.
4. **Evaluasi:** mengukur performa model menggunakan metrik **Accuracy**, **Precision**, **Recall**, dan **F1-Score** beserta *Confusion Matrix*.

## 5. Kelebihan
- Memahami terminologi dan struktur kalimat hukum jauh lebih akurat dibandingkan model bahasa umum.
- Mempercepat proses administrasi dan disposisi dokumen di lingkungan IT lembaga hukum.
- Model *pre-trained* tersedia secara terbuka (Hugging Face) sehingga bisa di-*fine-tune* sesuai kebutuhan lokal.

## 6. Keterbatasan
- Membutuhkan spesifikasi komputasi (GPU) yang cukup besar untuk melatih atau *fine-tune* dokumen hukum yang sangat panjang.
- Model asli dilatih menggunakan bahasa Inggris (hukum Eropa/AS), sehingga untuk dokumen hukum Indonesia perlu penyesuaian dataset atau model lokal (*IndoBERT* / *IndoLegalBERT*).
- Keterbatasan panjang token (umumnya 512 token per input) sehingga berkas perkara puluhan halaman harus dipotong atau diringkas terlebih dahulu.

## 7. Insight
Untuk implementasi nyata di lembaga hukum di Indonesia, kita tidak harus langsung menggunakan model besar yang berat. Pendekatan terbaik adalah memulai dari *baseline* yang ringan dan cepat (seperti TF-IDF + Logistic Regression) untuk validasi alur sistem, lalu meningkatkannya secara bertahap menggunakan *IndoBERT* yang di-*fine-tune* dengan arsip dokumen internal yang sudah dianonimkan.

## 8. Uji Coba di Google Colab
**Notebook yang dicoba:** (https://colab.research.google.com/drive/1n1SUC3es-KdQDbhOY1mI_lwGTYTZB8kR?usp=sharing)

Pada uji coba di Google Colab, dibuat simulasi **Klasifikasi Dokumen Hukum Indonesia** menjadi 4 kategori (*Pidana, Perdata, Tata Usaha Negara, dan Kontrak/Perjanjian*) menggunakan pipeline Python (`scikit-learn` dan visualisasi `seaborn`). Model menghasilkan evaluasi metrik dan *Confusion Matrix*.

* <img width="940" height="871" alt="image" src="https://github.com/user-attachments/assets/e87900ad-8087-41d2-bc1d-89a695ddb8e6" />

* <img width="859" height="406" alt="image" src="https://github.com/user-attachments/assets/87a07b4c-943c-4bbd-88ec-e949374ec545" />

**Catatan kendala/error:**
> Jika terjadi *mismatch* atau peringatan *library* saat menjalankan notebook, pastikan seluruh sel dijalankan berurutan dari atas dan *package* seperti `scikit-learn` serta `seaborn` sudah terpasang.

## 9. Sumber
- Chalkidis, I., Fergadiotis, M., Malakasiotis, P., Aletras, N., & Androutsopoulos, I. (2020). *LEGAL-BERT: The Muppets straight out of Law School*. Findings of the Association for Computational Linguistics: EMNLP 2020. [https://doi.org/10.18653/v1/2020.findings-emnlp.261](https://doi.org/10.18653/v1/2020.findings-emnlp.261)
- Repositori GitHub LexGLUE (Coastal NLP): [https://github.com/coastalcph/lex-glue](https://github.com/coastalcph/lex-glue)
- Notebook Google Colab Uji Coba: [Klasifikasi Dokumen Hukum Indonesia](https://colab.research.google.com/drive/1n1SUC3es-KdQDbhOY1mI_lwGTYTZB8kR?usp=sharing)

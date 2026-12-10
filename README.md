[README.md](https://github.com/user-attachments/files/36161817/README.md)
# INOVASI-AI-IN-SOCIAL-NETWORKING# Deteksi Emosi pada Komentar Media Sosial Berbahasa Indonesia

Proyek UAS Pengantar Kecerdasan Buatan (tema: AI di social network).

## Deskripsi
Klasifikasi emosi (angry, fear, happy, love, sad) dari teks komentar
menggunakan TF-IDF dengan Naive Bayes, Logistic Regression, dan SVM.

## Cara Menjalankan
```bash
python -m venv venv
venv\Scripts\pip install -r requirements.txt
venv\Scripts\activate          # Mac/Linux: source venv/bin/activate
cd src                     # melatih model
python train.py            # melatih model
cd..                       # demo
streamlit run app.py       # demo
```

## Dataset
Dataset utamaa tersimpan pada `data/deteksi emosi.csv` yang terdiri dari kumpulan teks/komentar media sosial berbahasa Indonesia beserta 5 kategori label emosi (`angry`, `fear`, `happy`, `love`, `sad`).

**Sumber & Pembuatan Data:**
- Generasi Awal (Sintetis): Sebagian besar data awal dihasilkan menggunakan bantuan AI (Claude AI) untuk mencakup berbagai variasi ekspresi emosi.
- Pengayaan Manual: Dataset kemudian ditambahkan dan disesuaikan secara manual dengan kosakata, gaya bahasa sehari-hari, serta ungkapan populer berbahasa Indonesia agar model lebih akurat mengenali konteks percakapan lokal.

## Hasil
(isi tabel perbandingan model dan confusion matrix  di sini)

## Etika
Model hanya memperkirakan emosi dari teks, bukan membaca perasaan asli seseorang.

## Anggota Kelompok
Adistya Trias Romadhona (21108052610001) 
Amel Galuh Lukhita (21108052610012) 
Aziz Sugiyantoro Putro (21108052610022) 
Chelsea Novita Aulia (21108052610029)

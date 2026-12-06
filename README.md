
# GRAF UAS KELOMPOK 9

## Judul Proyek

**Prediksi Tanda Hubungan Pertemanan Siswa Sekolah Menengah dengan Graph Neural Network: Pengaruh Atribut Siswa pada Graf Jejaring Sosial**

## Deskripsi

Proyek ini membahas analisis hubungan pertemanan antarsiswa sekolah menengah menggunakan pendekatan Graph Neural Network (GNN). Penelitian berfokus pada prediksi tanda dan intensitas hubungan sosial berdasarkan struktur graf serta atribut siswa.

## Tujuan Penelitian

Menganalisis kemampuan Graph Neural Network dalam memprediksi hubungan sosial antarsiswa serta mengevaluasi kontribusi atribut siswa terhadap hasil prediksi.

## Dataset

Dataset yang digunakan berasal dari Zenodo:

https://zenodo.org/records/7647000

Dataset terdiri dari 13 jaringan sosial dengan total 26 file CSV, yaitu:

- 13 file Nodes
- 13 file Edges

Triadic influence as a proxy for compatibility
in social relationships.

Source: https://zenodo.org/records/7647000
DOI: 10.5281/zenodo.7647000
License: CC BY 4.0

### Atribut Nodes

- ID
- Curso
- Grupo
- Sexo
- prosocial
- crttotal

### Atribut Edges

- from
- to
- weight

Bobot hubungan terdiri dari -2, -1, +1, dan +2.

Catatan: atribut usia belum ditemukan dalam file CSV yang tersedia dan perlu diverifikasi sebelum digunakan dalam pemodelan.

## Analisis Data

Tahapan analisis awal meliputi:

1. Pemeriksaan struktur dataset.
2. Analisis sparsity graf.
3. Analisis ketidakseimbangan kelas (imbalance).
4. Pemeriksaan missing value.
5. Deteksi outlier.
6. Visualisasi jejaring sosial.

## Struktur Repository

```text
GRAF-UAS-KELOMPOK-9/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── EDA_Graf_Kelompok_9.ipynb
│
├── docs/
│   └── EDA_Graf.pdf
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── .gitignore
└── README.md
```

## Cara Menjalankan

1. Buka notebook pada folder `notebooks`.
2. Jalankan menggunakan Google Colab atau Jupyter Notebook.
3. Jalankan seluruh cell secara berurutan.
4. Dataset akan diunduh secara otomatis dari Zenodo melalui kode pada notebook.

## Anggota Kelompok

M. Shidqi Sharrim A.R (24031554201)
Rebriane Atitha Ginting (24031554039)
Nabilah Hilmi Rosanti (240315554053)
Kekila Akmal Nifcky (24031554144)


## Tools

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- NetworkX
- GitHub

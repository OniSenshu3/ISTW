# README – Artificial Intelligence Algorithms

Repository ini berisi tiga contoh penerapan algoritma Artificial Intelligence (AI) menggunakan Python.

## 1. Breadth-First Search (BFS)

**Deskripsi:**  
BFS digunakan untuk mencari jalur dari titik awal A menuju titik tujuan G dengan menelusuri node secara berurutan berdasarkan level.

**Cara Menjalankan:**
```bash
python bfs.py
```

**Hasil:**
```text
Jalur ditemukan: A -> B -> E -> G
```

## 2. Genetic Algorithm (GA)

**Deskripsi:**  
Genetic Algorithm digunakan untuk mengoptimalkan enam atribut Spheal (Speed, Attack, Defense, Sp.Atk, HP, dan Sp.Def) dengan total 300 poin.

**Cara Menjalankan:**

Install library yang dibutuhkan:
```bash
pip install numpy matplotlib
```

Jalankan program:
```bash
python genetic_algorithm.py
```

**Hasil:**
- Menampilkan perkembangan fitness selama 100 generasi.
- Menghasilkan Spheal dengan kombinasi atribut terbaik.
- Menghitung skor Speed Test, Battle Test, dan Survival Test.
- Menyimpan hasil dalam folder `results`, berupa:
  - `fitness_history.csv`
  - `best_spheal.csv`
  - `fitness_progress.png`
  - `best_attributes.png`
  - `challenge_scores.png`

## 3. Fuzzy Logic (Sugeno)

**Deskripsi:**  
Fuzzy Logic digunakan untuk mengontrol sudut tutup tempat sampah otomatis berdasarkan jarak objek dan kapasitas tempat sampah menggunakan metode Sugeno Orde-0.

**Cara Menjalankan:**
```bash
python fuzzy.py
```

**Hasil:**
- Menampilkan target sudut tutup tempat sampah.
- Menampilkan sudut aktual (theta).
- Menampilkan nilai error dan kontrol (u).
- Menghitung rentang sudut pada 1 detik terakhir.
- Menghitung nilai IAE (Integral Absolute Error).

Program menggunakan skenario S3 dengan gangguan selama simulasi untuk menguji respons sistem.

---

**Bahasa Pemrograman:** Python 3

# uas-machine-learning-241011401716

# Tugas UAS Machine Learning

## Identitas Mahasiswa
- **Nama:** [Muhammad Al Fatih]
- **NIM:** [241011401716] 
- **Kelas:** [05TPLM004]
- **Random State:** `16`

## Deskripsi Proyek
Proyek ini berisi implementasi algoritma *Machine Learning* dari nol menggunakan **NumPy** dan **Pandas** (`StandardScaler`, `KMeans`, `PCA`, `GridWorld`, dan `QLearning`) pada notebook `tugas_UAS.ipynb`, beserta perbandingan hasil dengan `scikit-learn`.

### Dataset yang Digunakan
1. `Kopi_Data.csv` — Data kunjungan dan belanja pelanggan kedai kopi (120 baris, 2 fitur).
2. `Smartphone_Data.csv` — Data spesifikasi smartphone (120 baris, 7 fitur).
3. `Maze_Map.csv` — Peta labirin 7x9 untuk simulasi *Reinforcement Learning*.

---

## Ringkasan Hasil

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **Sensitivitas Inisialisasi (`n_init=10`, `random_state` 16–25):**
  - Inertia terbaik: **23.6910**
  - Inertia terburuk: **45.7919**
- **K Terpilih:** **K = 4**
- **Silhouette Score:** **0.6325**
- **Profil Segmen:**
  - **Cluster 0** (31 orang): Kunjungan 13.87, Belanja 75.81 rb — *Pelanggan Reguler Seimbang*
  - **Cluster 1** (24 orang): Kunjungan 10.33, Belanja 121.79 rb — *Sultan / High Spender*
  - **Cluster 2** (35 orang): Kunjungan 21.80, Belanja 27.91 rb — *Pelanggan Harian Hemat*
  - **Cluster 3** (30 orang): Kunjungan 4.47, Belanja 47.37 rb — *Pelanggan Kasual / Dormant*
- **Pelanggan Baru Paling Meragukan:** **P5** (selisih jarak ke 2 centroid terdekat: **0.169**)

### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
- **Explained Variance Ratio:**
  - **2 PC:** **78.95%** (PC1 = **44.52%**, PC2 = **34.43%**)
  - **3 PC:** **85.81%** (memenuhi batas ≥ 80%)
- **K Terpilih:** **K = 4**
- **Silhouette Score (di ruang PCA):** **0.7091**
- **Inertia (di ruang PCA):** **57.9853**
- **Kesesuaian PCA + K-Means vs K-Means (ruang scaled):** **117/120** (3 data berbeda)
- **Prediksi Smartphone Baru:** H1 → Cluster 3, H2 → Cluster 0, H3 → Cluster 2, H4 → Cluster 1

### Bagian C – Q-Learning (`Maze_Map.csv`)
- **Ukuran Peta:** 7 x 9 (`S` di `(0, 0)`, `G` di `(6, 0)`, `M` / lumpur di `(3, 1)`)
- **Random Agent (1000 episode):** 46 goal, 931 hole, 23 time out (rata-rata reward: **-54.10**)
- **Training Q-Learning (500 episode, `alpha=0.1`, `gamma=0.9`, `epsilon_decay=0.99`, `mud_reward=-10`):**
  - Rata-rata reward 50 episode awal: **-44.26**
  - Rata-rata reward 50 episode akhir: **+9.96**
- **Jalur Greedy Akhir:**
  - `[(0, 0), (1, 0), (2, 0), (2, 1), (2, 2), (3, 2), (4, 2), (4, 1), (4, 0), (5, 0), (6, 0)]`
  - Jumlah langkah: **10 langkah** (menghindari lumpur), total reward: **11.0**
- **Eksperimen Reward Lumpur:**
  - `mud_reward = -1` / `-2`: lewat lumpur (8 langkah)
  - `mud_reward = -5` / `-10`: memutar menghindari lumpur (10 langkah)
  - Titik impas: `mud_reward = -3` (reward sama-sama **11.0** untuk kedua jalur)

### Bonus – Perbandingan NumPy vs `scikit-learn`
- **Bagian A:** Inertia **23.6910** (identik), Silhouette **0.6325** (identik), kecocokan label **120/120**
- **Bagian B:** EVR **[0.4452, 0.3443]** (identik), Inertia PCA **57.9853** (identik), Silhouette PCA **0.7091** (identik), kecocokan label **120/120** (perbedaan hanya pada tanda `+/-` loading PCA dan permutasi ID cluster)

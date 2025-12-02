# Konsep Array 2D

## Apa itu Array 2D?

**Array 2D (Array Dua Dimensi)** adalah array yang memiliki **baris (row)** dan **kolom (column)**.

- Sering disebut juga sebagai **Matriks**
- Merupakan "array dari array"
- Cocok untuk merepresentasikan data berbentuk **tabel**

---

## Visualisasi Array 2D

### Array 1D vs Array 2D

**Array 1D:**
```
[10] [20] [30] [40] [50]
```

**Array 2D (Matriks 3×4):**
```
         Kolom 0  Kolom 1  Kolom 2  Kolom 3
Baris 0:   [10]     [20]     [30]     [40]
Baris 1:   [50]     [60]     [70]     [80]
Baris 2:   [90]    [100]    [110]    [120]
```

**Notasi:** `namaArray[baris][kolom]`

---

## Contoh Penggunaan Array 2D

### Dalam Kehidupan Nyata:

1. **Nilai mahasiswa** (mahasiswa × mata kuliah)
   ```
   Mahasiswa 1: [85] [90] [78]
   Mahasiswa 2: [92] [88] [95]
   Mahasiswa 3: [76] [84] [89]
   ```

2. **Papan catur** (8×8)
3. **Peta pixel gambar** (height × width)
4. **Jadwal kelas** (hari × jam)
5. **Data penjualan** (bulan × produk)

---

## Karakteristik Array 2D

✓ **Tipe data homogen** - semua elemen bertipe sama  
✓ **Ukuran fixed** - jumlah baris dan kolom tetap  
✓ **Akses langsung** - menggunakan indeks [baris][kolom]  
✓ **Memori kontinu** - disimpan berurutan di memori  
✓ **Index dimulai dari 0** - baris 0, kolom 0

---
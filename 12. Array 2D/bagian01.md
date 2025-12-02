# Array 2D dan Operasi Matriks

**Pengenalan Pemrograman - Pekan 12**

Program Studi Teknik Informatika  
Fakultas Ilmu Komputer  
Universitas Muslim Indonesia

---

## Tujuan Pembelajaran

Setelah mengikuti pertemuan ini, mahasiswa diharapkan mampu:

1. **Memahami** konsep array multidimensi (2D)
2. **Mendeklarasikan** dan **menginisialisasi** array 2D dengan benar
3. **Mengakses** dan **memodifikasi** elemen array 2D menggunakan indexing
4. **Menggunakan** nested loop untuk iterasi array 2D
5. **Mengimplementasikan** operasi matriks dasar:
   - Transpose matriks
   - Penjumlahan matriks
6. **Memanfaatkan** array 2D sebagai parameter fungsi

**Sub-CPMK:** Mahasiswa mampu mengimplementasikan Array 2D & Algoritma Dasar

---

## Review: Array 1D

### Apa yang sudah kita pelajari?

**Array 1D = Kumpulan data dengan tipe sama, disimpan secara berurutan**

```cpp
// Deklarasi & Inisialisasi
int nilai[5] = {85, 90, 78, 92, 88};

// Akses elemen
cout << nilai[0];  // Output: 85

// Iterasi dengan loop
for(int i = 0; i < 5; i++) {
    cout << nilai[i] << " ";
}
```

**Visualisasi Array 1D:**
```
Index:  [0]  [1]  [2]  [3]  [4]
Nilai:  [85] [90] [78] [92] [88]
```

---
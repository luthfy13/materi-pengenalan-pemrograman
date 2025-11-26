# Mengapa Perlu Array?

## Problem Statement

**Kasus:** Simpan nilai ujian 50 mahasiswa

**Tanpa Array:**
```cpp
int nilai1, nilai2, nilai3, nilai4, nilai5, ...., nilai50;
// Sulit dikelola!
```

**Dengan Array:**
```cpp
int nilai[50];  // Simpel dan terstruktur!
```

---

## Definisi Array

**Array** adalah struktur data yang menyimpan **sekumpulan data** dengan **tipe yang sama** dalam **satu variabel** dengan **lokasi memori yang berurutan (contiguous)**.

---

## Karakteristik Array

✓ **Tipe data sama** - Semua elemen bertipe identik  
✓ **Ukuran tetap** - Ditentukan saat deklarasi  
✓ **Index-based** - Akses elemen melalui index (dimulai dari 0)  
✓ **Contiguous memory** - Elemen tersimpan berurutan di memori
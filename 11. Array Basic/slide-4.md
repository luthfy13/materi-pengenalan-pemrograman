# Deklarasi Array 1D

## Syntax Dasar
```cpp
tipe_data nama_array[ukuran];
```

**Contoh:**
```cpp
int nilai[5];        // Array 5 elemen bertipe int
float suhu[10];      // Array 10 elemen bertipe float
char huruf[26];      // Array 26 elemen bertipe char
```

---

## Inisialisasi Array

### 1. Inisialisasi Penuh
```cpp
int angka[5] = {10, 20, 30, 40, 50};
```

### 2. Inisialisasi Sebagian (Partial)
```cpp
int angka[5] = {10, 20};  
// angka[0]=10, angka[1]=20, sisanya=0
```

### 3. Ukuran Otomatis
```cpp
int angka[] = {10, 20, 30};  // Ukuran otomatis = 3
```

### 4. Tanpa Inisialisasi
```cpp
int angka[5];  // Berisi nilai acak (garbage value)
```

---

## Memory Layout
```
int nilai[5] = {85, 90, 78, 92, 88};

Index:    [0]  [1]  [2]  [3]  [4]
Value:     85   90   78   92   88
Memory:  1000 1004 1008 1012 1016  (contoh alamat)
```

Setiap elemen **int** membutuhkan **4 bytes** di memori
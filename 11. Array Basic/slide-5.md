# Indexing & Akses Elemen

## Konsep 0-Based Indexing

Array di C++ menggunakan **0-based indexing**  
→ Index dimulai dari **0** hingga **(ukuran - 1)**
```cpp
int nilai[5] = {85, 90, 78, 92, 88};

Index:  [0]  [1]  [2]  [3]  [4]
Value:   85   90   78   92   88
```

**Array dengan ukuran 5** → Index valid: **0, 1, 2, 3, 4**

---

## Akses Elemen
```cpp
int nilai[5] = {85, 90, 78, 92, 88};

cout << nilai[0];  // Output: 85
cout << nilai[2];  // Output: 78
cout << nilai[4];  // Output: 88
```

---

## Modifikasi Elemen
```cpp
int nilai[5] = {85, 90, 78, 92, 88};

nilai[0] = 95;     // Ubah elemen pertama
nilai[2] = 80;     // Ubah elemen ketiga

// Sekarang: {95, 90, 80, 92, 88}
```

---

## ⚠️ Common Errors

### Out of Bounds Access
```cpp
int nilai[5] = {85, 90, 78, 92, 88};

cout << nilai[5];   // ❌ ERROR! Index valid: 0-4
cout << nilai[10];  // ❌ ERROR! Undefined behavior
nilai[-1] = 100;    // ❌ ERROR! Index negatif
```

**Catatan:** C++ **tidak** melakukan pengecekan batas otomatis!  
→ Programmer harus berhati-hati!
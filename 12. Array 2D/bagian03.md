# Deklarasi & Inisialisasi Array 2D

## Sintaks Deklarasi Array 2D

```cpp
tipe_data namaArray[jumlah_baris][jumlah_kolom];
```

**Contoh:**
```cpp
int nilai[3][4];        // Array 3 baris × 4 kolom
double suhu[2][5];      // Array 2 baris × 5 kolom
char huruf[4][3];       // Array 4 baris × 3 kolom
```

**Penjelasan:**
- `nilai[3][4]` → matriks dengan 3 baris dan 4 kolom (total 12 elemen)
- Indeks baris: 0, 1, 2
- Indeks kolom: 0, 1, 2, 3

---

## Cara Inisialisasi Array 2D

### 1. Inisialisasi Lengkap dengan Kurung Kurawal Bersarang

```cpp
int matriks[3][4] = {
    {10, 20, 30, 40},    // Baris 0
    {50, 60, 70, 80},    // Baris 1
    {90, 100, 110, 120}  // Baris 2
};
```

### 2. Inisialisasi Tanpa Kurung Dalam (Sequential)

```cpp
int matriks[3][4] = {10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120};
```

### 3. Inisialisasi Sebagian (Sisanya otomatis 0)

```cpp
int matriks[3][4] = {
    {10, 20},      // Baris 0: [10][20][0][0]
    {50},          // Baris 1: [50][0][0][0]
    {}             // Baris 2: [0][0][0][0]
};
```

---

## Contoh Program Lengkap

```cpp
#include <iostream>
using namespace std;

int main() {
    // Deklarasi & Inisialisasi
    int nilai[3][4] = {
        {85, 90, 78, 92},
        {88, 76, 95, 89},
        {91, 84, 87, 93}
    };
    
    // Akses elemen tertentu
    cout << "Elemen baris 0, kolom 2: " << nilai[0][2] << endl;
    // Output: 78
    
    cout << "Elemen baris 2, kolom 3: " << nilai[2][3] << endl;
    // Output: 93
    
    // Modifikasi elemen
    nilai[1][2] = 100;  // Mengubah nilai baris 1, kolom 2
    cout << "Nilai baru: " << nilai[1][2] << endl;
    // Output: 100
    
    return 0;
}
```

---

## Tips Penting

⚠️ **Perhatikan urutan indeks:** `array[baris][kolom]` bukan `[kolom][baris]`

⚠️ **Hati-hati index out of bounds:**
```cpp
int data[3][4];
data[3][0] = 10;  // ❌ ERROR! Baris maksimal adalah 2
data[0][4] = 20;  // ❌ ERROR! Kolom maksimal adalah 3
```

✓ **Best practice:** Selalu gunakan kurung kurawal bersarang untuk kejelasan

---
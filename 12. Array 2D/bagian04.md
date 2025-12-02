# Akses & Nested Loop

## Mengakses Elemen Array 2D

### Sintaks Akses
```cpp
namaArray[indeks_baris][indeks_kolom]
```

**Contoh:**
```cpp
int matriks[3][4] = {
    {10, 20, 30, 40},
    {50, 60, 70, 80},
    {90, 100, 110, 120}
};

cout << matriks[0][0];   // Output: 10  (baris 0, kolom 0)
cout << matriks[0][3];   // Output: 40  (baris 0, kolom 3)
cout << matriks[1][2];   // Output: 70  (baris 1, kolom 2)
cout << matriks[2][1];   // Output: 100 (baris 2, kolom 1)

// Modifikasi elemen
matriks[1][1] = 999;     // Mengubah nilai 60 menjadi 999
```

---

## Konsep Nested Loop

**Nested Loop** = Loop bersarang (loop di dalam loop)

Digunakan untuk iterasi **semua elemen** array 2D:
- **Loop luar** → iterasi **baris**
- **Loop dalam** → iterasi **kolom**

### Pattern Umum:
```cpp
for(int i = 0; i < jumlah_baris; i++) {      // Loop baris
    for(int j = 0; j < jumlah_kolom; j++) {  // Loop kolom
        // Proses matriks[i][j]
    }
}
```

**i** = indeks baris  
**j** = indeks kolom

---

## Contoh: Menampilkan Semua Elemen

```cpp
#include <iostream>
using namespace std;

int main() {
    int matriks[3][4] = {
        {10, 20, 30, 40},
        {50, 60, 70, 80},
        {90, 100, 110, 120}
    };
    
    // Nested loop untuk display
    for(int i = 0; i < 3; i++) {           // Loop baris
        for(int j = 0; j < 4; j++) {       // Loop kolom
            cout << matriks[i][j] << " ";
        }
        cout << endl;  // Pindah baris setelah 1 baris selesai
    }
    
    return 0;
}
```

**Output:**
```
10 20 30 40
50 60 70 80
90 100 110 120
```

---

## Visualisasi Proses Nested Loop

**Urutan akses elemen:**

```
Iterasi i=0:
  j=0 → matriks[0][0] = 10
  j=1 → matriks[0][1] = 20
  j=2 → matriks[0][2] = 30
  j=3 → matriks[0][3] = 40
  [print endl]

Iterasi i=1:
  j=0 → matriks[1][0] = 50
  j=1 → matriks[1][1] = 60
  j=2 → matriks[1][2] = 70
  j=3 → matriks[1][3] = 80
  [print endl]

Iterasi i=2:
  j=0 → matriks[2][0] = 90
  j=1 → matriks[2][1] = 100
  j=2 → matriks[2][2] = 110
  j=3 → matriks[2][3] = 120
  [print endl]
```

---

## Tips Nested Loop

✓ **Loop luar (i)** selalu untuk **baris**  
✓ **Loop dalam (j)** selalu untuk **kolom**  
✓ Gunakan `endl` atau `\n` setelah loop kolom selesai  
✓ Nama variabel i dan j adalah konvensi umum (boleh diganti)

⚠️ **Jangan terbalik:**
```cpp
// ❌ SALAH
for(int i = 0; i < kolom; i++) {
    for(int j = 0; j < baris; j++) {
        cout << matriks[j][i];  // Bingung!
    }
}
```

---
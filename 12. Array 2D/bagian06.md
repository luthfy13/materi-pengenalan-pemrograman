# Operasi Matriks: Transpose

## Apa itu Transpose?

**Transpose** = Menukar posisi baris menjadi kolom (dan sebaliknya)

**Notasi:** A<sup>T</sup> atau A'

### Ilustrasi Visual:

**Matriks A (3×4):**
```
10  20  30  40
50  60  70  80
90 100 110 120
```

**Matriks A<sup>T</sup> (4×3):**
```
10  50  90
20  60 100
30  70 110
40  80 120
```

**Aturan:**
- Elemen A[i][j] → A<sup>T</sup>[j][i]
- Ukuran berubah: (m×n) → (n×m)

---

## Algoritma Transpose

### Langkah-langkah:

1. **Matriks asal:** baris = m, kolom = n
2. **Matriks hasil:** baris = n, kolom = m
3. **Proses:**
   ```
   untuk setiap i dari 0 sampai m-1:
       untuk setiap j dari 0 sampai n-1:
           hasil[j][i] = asal[i][j]
   ```

### Pseudocode:

```
INPUT: matriks A[m][n]
OUTPUT: matriks T[n][m]

FOR i = 0 TO m-1 DO
    FOR j = 0 TO n-1 DO
        T[j][i] ← A[i][j]
    END FOR
END FOR
```

---

## Implementasi Kode C++

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int baris = 3, kolom = 4;
    int matriks[3][4] = {
        {10, 20, 30, 40},
        {50, 60, 70, 80},
        {90, 100, 110, 120}
    };
    int transpose[4][3];  // Ukuran berubah: kolom×baris
    
    // Proses transpose
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            transpose[j][i] = matriks[i][j];
        }
    }
    
    // Display matriks asli
    cout << "Matriks Asli (3x4):" << endl;
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            cout << setw(5) << matriks[i][j];
        }
        cout << endl;
    }
    
    // Display transpose
    cout << "\nMatriks Transpose (4x3):" << endl;
    for(int i = 0; i < kolom; i++) {
        for(int j = 0; j < baris; j++) {
            cout << setw(5) << transpose[i][j];
        }
        cout << endl;
    }
    
    return 0;
}
```

---

## Output Program

```
Matriks Asli (3x4):
   10   20   30   40
   50   60   70   80
   90  100  110  120

Matriks Transpose (4x3):
   10   50   90
   20   60  100
   30   70  110
   40   80  120
```

---

## Trace Algoritma

**Proses transpose matriks[3][4] → transpose[4][3]:**

```
i=0, j=0: transpose[0][0] = matriks[0][0] = 10
i=0, j=1: transpose[1][0] = matriks[0][1] = 20
i=0, j=2: transpose[2][0] = matriks[0][2] = 30
i=0, j=3: transpose[3][0] = matriks[0][3] = 40

i=1, j=0: transpose[0][1] = matriks[1][0] = 50
i=1, j=1: transpose[1][1] = matriks[1][1] = 60
i=1, j=2: transpose[2][1] = matriks[1][2] = 70
i=1, j=3: transpose[3][1] = matriks[1][3] = 80

i=2, j=0: transpose[0][2] = matriks[2][0] = 90
i=2, j=1: transpose[1][2] = matriks[2][1] = 100
i=2, j=2: transpose[2][2] = matriks[2][2] = 110
i=2, j=3: transpose[3][2] = matriks[2][3] = 120
```

---

## Poin Penting Transpose

✓ **Perhatikan ukuran array hasil:** harus (n×m) jika asal (m×n)

✓ **Indeks ditukar:** `hasil[j][i] = asal[i][j]`

✓ **Tidak mengubah matriks asli** (kecuali in-place transpose)

✓ **Berlaku untuk semua ukuran matriks**

⚠️ **Error umum:**
```cpp
// ❌ SALAH - ukuran array hasil masih 3×4
int transpose[3][4];  

// ✓ BENAR - ukuran array hasil 4×3
int transpose[4][3];
```

---
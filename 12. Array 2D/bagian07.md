# Operasi Matriks: Penjumlahan

## Apa itu Penjumlahan Matriks?

**Penjumlahan Matriks** = Menjumlahkan dua matriks dengan menjumlahkan elemen-elemen yang **posisinya sama**

**Notasi:** C = A + B

### Ilustrasi Visual:

**Matriks A (3×3):**
```
1  2  3
4  5  6
7  8  9
```

**Matriks B (3×3):**
```
9  8  7
6  5  4
3  2  1
```

**Matriks C = A + B (3×3):**
```
10  10  10
10  10  10
10  10  10
```

**Rumus:** C[i][j] = A[i][j] + B[i][j]

---

## Syarat Penjumlahan Matriks

⚠️ **PENTING:** Dua matriks hanya bisa dijumlahkan jika memiliki **ukuran yang sama**

✓ **Dapat dijumlahkan:**
- A(3×4) + B(3×4) = C(3×4)
- A(2×2) + B(2×2) = C(2×2)

❌ **TIDAK dapat dijumlahkan:**
- A(3×4) + B(4×3) → Ukuran berbeda!
- A(2×3) + B(3×2) → Ukuran berbeda!

**Validasi ukuran harus dilakukan sebelum penjumlahan!**

---

## Algoritma Penjumlahan Matriks

### Langkah-langkah:

1. **Validasi:** Pastikan jumlah baris dan kolom sama
2. **Proses:** Jumlahkan elemen dengan posisi yang sama
3. **Hasil:** Matriks baru dengan ukuran yang sama

### Pseudocode:

```
INPUT: matriks A[m][n], matriks B[m][n]
OUTPUT: matriks C[m][n]

IF (ukuran A ≠ ukuran B) THEN
    PRINT "Tidak dapat dijumlahkan"
    EXIT
END IF

FOR i = 0 TO m-1 DO
    FOR j = 0 TO n-1 DO
        C[i][j] ← A[i][j] + B[i][j]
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
    int baris = 3, kolom = 3;
    int A[3][3] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };
    int B[3][3] = {
        {9, 8, 7},
        {6, 5, 4},
        {3, 2, 1}
    };
    int C[3][3];  // Matriks hasil
    
    // Proses penjumlahan
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            C[i][j] = A[i][j] + B[i][j];
        }
    }
    
    // Display hasil
    cout << "Matriks A:" << endl;
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            cout << setw(4) << A[i][j];
        }
        cout << endl;
    }
    
    cout << "\nMatriks B:" << endl;
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            cout << setw(4) << B[i][j];
        }
        cout << endl;
    }
    
    cout << "\nMatriks C (A + B):" << endl;
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            cout << setw(4) << C[i][j];
        }
        cout << endl;
    }
    
    return 0;
}
```

---

## Output Program

```
Matriks A:
   1   2   3
   4   5   6
   7   8   9

Matriks B:
   9   8   7
   6   5   4
   3   2   1

Matriks C (A + B):
  10  10  10
  10  10  10
  10  10  10
```

---

## Trace Algoritma

**Proses penjumlahan A + B = C:**

```
i=0, j=0: C[0][0] = A[0][0] + B[0][0] = 1 + 9 = 10
i=0, j=1: C[0][1] = A[0][1] + B[0][1] = 2 + 8 = 10
i=0, j=2: C[0][2] = A[0][2] + B[0][2] = 3 + 7 = 10

i=1, j=0: C[1][0] = A[1][0] + B[1][0] = 4 + 6 = 10
i=1, j=1: C[1][1] = A[1][1] + B[1][1] = 5 + 5 = 10
i=1, j=2: C[1][2] = A[1][2] + B[1][2] = 6 + 4 = 10

i=2, j=0: C[2][0] = A[2][0] + B[2][0] = 7 + 3 = 10
i=2, j=1: C[2][1] = A[2][1] + B[2][1] = 8 + 2 = 10
i=2, j=2: C[2][2] = A[2][2] + B[2][2] = 9 + 1 = 10
```

---

## Poin Penting Penjumlahan

✓ **Ukuran harus sama:** Validasi sebelum operasi

✓ **Hasil ukuran sama:** C(m×n) = A(m×n) + B(m×n)

✓ **Sederhana:** Hanya perlu nested loop biasa

✓ **Dapat dikembangkan:** Pengurangan matriks sama persis (ganti + dengan -)

⚠️ **Error umum:**
```cpp
// ❌ SALAH - tidak ada validasi ukuran
int A[3][4], B[2][3], C[3][4];
// Penjumlahan akan menghasilkan data yang salah!

// ✓ BENAR - validasi dulu
if(barisA == barisB && kolomA == kolomB) {
    // Lakukan penjumlahan
}
```

---
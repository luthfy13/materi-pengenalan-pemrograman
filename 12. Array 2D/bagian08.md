# Array 2D sebagai Parameter Fungsi

## Mengapa Perlu Fungsi untuk Array 2D?

**Modularitas & Reusability:**
- Kode lebih terstruktur dan mudah dibaca
- Fungsi dapat digunakan berkali-kali
- Memisahkan logika program
- Memudahkan debugging dan maintenance

**Contoh fungsi yang sering dibuat:**
- `inputMatriks()` - untuk input data
- `displayMatriks()` - untuk menampilkan
- `transposeMatriks()` - untuk transpose
- `jumlahMatriks()` - untuk penjumlahan

---

## Sintaks Array 2D sebagai Parameter

### Format Deklarasi:

```cpp
tipe_return namaFungsi(tipe_data namaArray[][KOLOM], int baris) {
    // Body fungsi
}
```

⚠️ **PENTING:** 
- Ukuran **kolom** harus **eksplisit** (wajib dituliskan)
- Ukuran **baris** boleh kosong, biasanya dikirim sebagai parameter terpisah
- Ukuran kolom harus **konstanta** atau **nilai tetap**

**Contoh:**
```cpp
void displayMatriks(int mat[][4], int baris);  // ✓ BENAR
void displayMatriks(int mat[][], int baris);   // ❌ SALAH
void displayMatriks(int mat[][n], int baris);  // ❌ SALAH (n variabel)
```

---

## Contoh 1: Fungsi Display Matriks

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// Fungsi untuk menampilkan matriks
void displayMatriks(int mat[][4], int baris) {
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < 4; j++) {
            cout << setw(5) << mat[i][j];
        }
        cout << endl;
    }
}

int main() {
    int matriks[3][4] = {
        {10, 20, 30, 40},
        {50, 60, 70, 80},
        {90, 100, 110, 120}
    };
    
    cout << "Matriks 3x4:" << endl;
    displayMatriks(matriks, 3);  // Panggil fungsi
    
    return 0;
}
```

**Output:**
```
Matriks 3x4:
   10   20   30   40
   50   60   70   80
   90  100  110  120
```

---

## Contoh 2: Fungsi Input Matriks

```cpp
#include <iostream>
using namespace std;

// Fungsi untuk input matriks dari user
void inputMatriks(int mat[][4], int baris) {
    cout << "Masukkan elemen matriks:" << endl;
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < 4; j++) {
            cout << "Elemen [" << i << "][" << j << "]: ";
            cin >> mat[i][j];
        }
    }
}

int main() {
    int matriks[3][4];
    
    inputMatriks(matriks, 3);  // Panggil fungsi input
    
    // ... lakukan operasi lain
    
    return 0;
}
```

---

## Contoh 3: Fungsi Transpose dengan Return

```cpp
#include <iostream>
using namespace std;

// Fungsi untuk transpose matriks
void transposeMatriks(int asal[][4], int hasil[][3], int baris, int kolom) {
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            hasil[j][i] = asal[i][j];
        }
    }
}

int main() {
    int matriks[3][4] = {
        {10, 20, 30, 40},
        {50, 60, 70, 80},
        {90, 100, 110, 120}
    };
    int transpose[4][3];  // Hasil transpose
    
    transposeMatriks(matriks, transpose, 3, 4);
    
    // Display hasil transpose
    // ...
    
    return 0;
}
```

---

## Contoh 4: Fungsi Penjumlahan Matriks

```cpp
#include <iostream>
using namespace std;

// Fungsi untuk menjumlahkan dua matriks
void jumlahMatriks(int A[][3], int B[][3], int C[][3], int baris) {
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < 3; j++) {
            C[i][j] = A[i][j] + B[i][j];
        }
    }
}

int main() {
    int A[3][3] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int B[3][3] = {{9, 8, 7}, {6, 5, 4}, {3, 2, 1}};
    int C[3][3];  // Hasil penjumlahan
    
    jumlahMatriks(A, B, C, 3);
    
    // Display hasil
    // ...
    
    return 0;
}
```

---

## Program Lengkap dengan Modular Fungsi

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

void inputMatriks(int mat[][4], int baris);
void displayMatriks(int mat[][4], int baris);
void transposeMatriks(int asal[][4], int hasil[][3], int baris, int kolom);

int main() {
    int matriks[3][4];
    int transpose[4][3];
    
    // Input
    inputMatriks(matriks, 3);
    
    // Display matriks asli
    cout << "\nMatriks asli:" << endl;
    displayMatriks(matriks, 3);
    
    // Transpose
    transposeMatriks(matriks, transpose, 3, 4);
    
    // Display transpose (perlu fungsi terpisah untuk ukuran 4×3)
    cout << "\nHasil transpose:" << endl;
    // displayTranspose(transpose, 4);
    
    return 0;
}

void inputMatriks(int mat[][4], int baris) {
    cout << "Masukkan elemen matriks " << baris << "x4:" << endl;
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < 4; j++) {
            cout << "[" << i << "][" << j << "]: ";
            cin >> mat[i][j];
        }
    }
}

void displayMatriks(int mat[][4], int baris) {
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < 4; j++) {
            cout << setw(5) << mat[i][j];
        }
        cout << endl;
    }
}

void transposeMatriks(int asal[][4], int hasil[][3], int baris, int kolom) {
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            hasil[j][i] = asal[i][j];
        }
    }
}
```

---

## Tips Penting

✓ **Ukuran kolom wajib eksplisit:** `mat[][4]` bukan `mat[][]`

✓ **Baris bisa dinamis:** Kirim sebagai parameter terpisah

✓ **Gunakan const jika tidak memodifikasi:**
```cpp
void displayMatriks(const int mat[][4], int baris);
```

✓ **Prototype dulu:** Deklarasikan fungsi sebelum main()

⚠️ **Batasan:** Ukuran kolom harus tetap (tidak fleksibel)

**Solusi untuk fleksibilitas:** Gunakan pointer atau std::vector (materi lanjutan)

---
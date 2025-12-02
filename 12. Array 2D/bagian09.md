# Studi Kasus Lengkap

## Kasus: Sistem Pengolahan Data Nilai Mahasiswa

**Deskripsi:**
Buat program untuk mengelola nilai ujian 3 mahasiswa dengan 4 mata kuliah. Program dapat:
1. Input data nilai
2. Menampilkan data
3. Menampilkan transpose (mata kuliah × mahasiswa)
4. Menghitung total nilai per mahasiswa
5. Menghitung rata-rata nilai per mata kuliah

**Data yang dikelola:**
```
         MK1  MK2  MK3  MK4
Mhs 1:   85   90   78   92
Mhs 2:   88   76   95   89
Mhs 3:   91   84   87   93
```

---

## Desain Program

### Fungsi yang Dibutuhkan:

```cpp
// Fungsi input/output
void inputNilai(int nilai[][4], int jmlMhs);
void displayNilai(int nilai[][4], int jmlMhs);

// Fungsi operasi matriks
void transposeNilai(int asal[][4], int hasil[][3], int baris, int kolom);
void displayTranspose(int nilai[][3], int jmlMK);

// Fungsi analisis data
void hitungTotalPerMhs(int nilai[][4], int jmlMhs);
void hitungRataPerMK(int nilai[][4], int jmlMhs);
```

**Struktur modular untuk kemudahan maintenance!**

---

## Kode Program Lengkap (Part 1)

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// Deklarasi fungsi
void inputNilai(int nilai[][4], int jmlMhs);
void displayNilai(int nilai[][4], int jmlMhs);
void transposeNilai(int asal[][4], int hasil[][3], int baris, int kolom);
void displayTranspose(int nilai[][3], int jmlMK);
void hitungTotalPerMhs(int nilai[][4], int jmlMhs);
void hitungRataPerMK(int nilai[][4], int jmlMhs);

int main() {
    const int JML_MHS = 3;
    const int JML_MK = 4;
    
    int nilai[JML_MHS][JML_MK];
    int transpose[JML_MK][JML_MHS];
    int pilihan;
    
    cout << "=== SISTEM PENGOLAHAN NILAI MAHASISWA ===" << endl;
    
    // Input data
    inputNilai(nilai, JML_MHS);
    
    do {
        cout << "\n--- MENU ---" << endl;
        cout << "1. Tampilkan Data Nilai" << endl;
        cout << "2. Tampilkan Transpose (MK x Mhs)" << endl;
        cout << "3. Hitung Total Nilai per Mahasiswa" << endl;
        cout << "4. Hitung Rata-rata per Mata Kuliah" << endl;
        cout << "0. Keluar" << endl;
        cout << "Pilihan: ";
        cin >> pilihan;
        
        switch(pilihan) {
            case 1:
                cout << "\n--- DATA NILAI (Mhs x MK) ---" << endl;
                displayNilai(nilai, JML_MHS);
                break;
            case 2:
                transposeNilai(nilai, transpose, JML_MHS, JML_MK);
                cout << "\n--- DATA TRANSPOSE (MK x Mhs) ---" << endl;
                displayTranspose(transpose, JML_MK);
                break;
            case 3:
                hitungTotalPerMhs(nilai, JML_MHS);
                break;
            case 4:
                hitungRataPerMK(nilai, JML_MHS);
                break;
            case 0:
                cout << "Terima kasih!" << endl;
                break;
            default:
                cout << "Pilihan tidak valid!" << endl;
        }
    } while(pilihan != 0);
    
    return 0;
}
```

---

## Kode Program Lengkap (Part 2)

```cpp
// Implementasi fungsi input
void inputNilai(int nilai[][4], int jmlMhs) {
    cout << "\n--- INPUT NILAI ---" << endl;
    for(int i = 0; i < jmlMhs; i++) {
        cout << "Mahasiswa " << (i+1) << ":" << endl;
        for(int j = 0; j < 4; j++) {
            cout << "  MK" << (j+1) << ": ";
            cin >> nilai[i][j];
        }
    }
}

// Implementasi fungsi display
void displayNilai(int nilai[][4], int jmlMhs) {
    cout << "     MK1  MK2  MK3  MK4" << endl;
    for(int i = 0; i < jmlMhs; i++) {
        cout << "Mhs" << (i+1) << " ";
        for(int j = 0; j < 4; j++) {
            cout << setw(4) << nilai[i][j];
        }
        cout << endl;
    }
}

// Implementasi fungsi transpose
void transposeNilai(int asal[][4], int hasil[][3], int baris, int kolom) {
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            hasil[j][i] = asal[i][j];
        }
    }
}

void displayTranspose(int nilai[][3], int jmlMK) {
    cout << "      Mhs1 Mhs2 Mhs3" << endl;
    for(int i = 0; i < jmlMK; i++) {
        cout << "MK" << (i+1) << "  ";
        for(int j = 0; j < 3; j++) {
            cout << setw(4) << nilai[i][j];
        }
        cout << endl;
    }
}
```

---

## Kode Program Lengkap (Part 3)

```cpp
// Implementasi fungsi analisis
void hitungTotalPerMhs(int nilai[][4], int jmlMhs) {
    cout << "\n--- TOTAL NILAI PER MAHASISWA ---" << endl;
    for(int i = 0; i < jmlMhs; i++) {
        int total = 0;
        for(int j = 0; j < 4; j++) {
            total += nilai[i][j];
        }
        cout << "Mahasiswa " << (i+1) << ": " << total << endl;
    }
}

void hitungRataPerMK(int nilai[][4], int jmlMhs) {
    cout << "\n--- RATA-RATA NILAI PER MATA KULIAH ---" << endl;
    for(int j = 0; j < 4; j++) {
        int total = 0;
        for(int i = 0; i < jmlMhs; i++) {
            total += nilai[i][j];
        }
        double rata = (double)total / jmlMhs;
        cout << "MK" << (j+1) << ": " << fixed << setprecision(2) 
             << rata << endl;
    }
}
```

---

## Contoh Output Program

```
=== SISTEM PENGOLAHAN NILAI MAHASISWA ===

--- INPUT NILAI ---
Mahasiswa 1:
  MK1: 85
  MK2: 90
  MK3: 78
  MK4: 92
Mahasiswa 2:
  MK1: 88
  MK2: 76
  MK3: 95
  MK4: 89
Mahasiswa 3:
  MK1: 91
  MK2: 84
  MK3: 87
  MK4: 93

--- MENU ---
1. Tampilkan Data Nilai
2. Tampilkan Transpose (MK x Mhs)
3. Hitung Total Nilai per Mahasiswa
4. Hitung Rata-rata per Mata Kuliah
0. Keluar
Pilihan: 1

--- DATA NILAI (Mhs x MK) ---
     MK1  MK2  MK3  MK4
Mhs1  85  90  78  92
Mhs2  88  76  95  89
Mhs3  91  84  87  93

--- MENU ---
...
Pilihan: 3

--- TOTAL NILAI PER MAHASISWA ---
Mahasiswa 1: 345
Mahasiswa 2: 348
Mahasiswa 3: 355
```

---

## Analisis Program

### Keunggulan Desain:

✓ **Modular** - Setiap fungsi punya tugas spesifik  
✓ **Reusable** - Fungsi bisa dipanggil berkali-kali  
✓ **Maintainable** - Mudah dimodifikasi dan debug  
✓ **User-friendly** - Ada menu interaktif  
✓ **Comprehensive** - Menggabungkan semua konsep array 2D

### Konsep yang Diterapkan:

1. ✓ Deklarasi & inisialisasi array 2D
2. ✓ Input/output dengan nested loop
3. ✓ Akses dan modifikasi elemen
4. ✓ Operasi transpose
5. ✓ Array 2D sebagai parameter fungsi
6. ✓ Penggunaan const untuk keamanan
7. ✓ Formatting output yang rapi

---

## Pengembangan Lebih Lanjut

**Program ini dapat dikembangkan dengan:**

1. **Operasi tambahan:**
   - Cari nilai tertinggi/terendah
   - Sorting mahasiswa berdasarkan total nilai
   - Hitung standar deviasi

2. **Fitur validasi:**
   - Validasi input (0-100)
   - Error handling untuk input invalid

3. **Penyimpanan data:**
   - Save/load data ke file (materi lanjutan)

4. **Interface lebih baik:**
   - Gunakan fungsi clear screen
   - Tambah warna pada output

---
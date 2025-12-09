# 5. Input String

---

## Masalah `cin >>` dengan Spasi

### Problem: `cin >>` Hanya Membaca Sampai Spasi

```cpp
#include <iostream>
using namespace std;

int main() {
    char nama[50];
    
    cout << "Masukkan nama lengkap: ";
    cin >> nama;  // ⚠️ PROBLEM!
    
    cout << "Nama: " << nama << endl;
    
    return 0;
}
```

**Input:**
```
Muhammad Rizki
```

**Output:**
```
Nama: Muhammad
```

**❌ Masalah:** "Rizki" hilang! Kenapa?

---

## Kenapa `cin >>` Tidak Bisa Baca Spasi?

### Cara Kerja `cin >>`
- Membaca input sampai bertemu **whitespace** (spasi, tab, enter)
- Whitespace dianggap sebagai **pemisah/delimiter**
- Karakter setelah whitespace diabaikan

### Ilustrasi:
```
Input buffer: [M][u][h][a][m][m][a][d][ ][R][i][z][k][i][\n]
                                        ↑
                                  cin >> berhenti di sini
```

### Konsekuensi:
```cpp
cin >> nama;  // Hanya dapat "Muhammad"
// "Rizki" masih ada di input buffer!

char prodi[50];
cin >> prodi;  // Akan dapat "Rizki" (tanpa prompt lagi!)
```

**💡 Kesimpulan:** `cin >>` TIDAK cocok untuk input string dengan spasi!

---

## Solusi 1: `cin.getline()` untuk C-String

### Syntax
```cpp
cin.getline(char* buffer, int size);
cin.getline(char* buffer, int size, char delimiter);
```

### Parameter:
- `buffer`: Array untuk menyimpan input
- `size`: Ukuran maksimal yang dibaca
- `delimiter`: (opsional) Karakter pembatas, default: `'\n'` (Enter)

### Karakteristik:
- ✅ Bisa membaca string dengan spasi
- ✅ Membaca sampai delimiter atau size tercapai
- ✅ Otomatis menambahkan `'\0'`
- ✅ Delimiter tidak disimpan dalam string

---

## `cin.getline()` - Contoh Penggunaan

### Contoh Basic
```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char nama[50];
    char alamat[100];
    
    cout << "Masukkan nama lengkap: ";
    cin.getline(nama, 50);  // Baca sampai Enter, maks 50 karakter
    
    cout << "Masukkan alamat: ";
    cin.getline(alamat, 100);  // Baca sampai Enter, maks 100 karakter
    
    cout << "\n=== Data Mahasiswa ===" << endl;
    cout << "Nama: " << nama << endl;
    cout << "Alamat: " << alamat << endl;
    
    return 0;
}
```

**Output:**
```
Masukkan nama lengkap: Muhammad Rizki Pratama
Masukkan alamat: Jl. Urip Sumoharjo No. 100

=== Data Mahasiswa ===
Nama: Muhammad Rizki Pratama
Alamat: Jl. Urip Sumoharjo No. 100
```

---

## `cin.getline()` - Custom Delimiter

### Menggunakan Delimiter Kustom
```cpp
#include <iostream>
using namespace std;

int main() {
    char data[100];
    
    cout << "Masukkan data (akhiri dengan ';'): ";
    cin.getline(data, 100, ';');  // Baca sampai karakter ';'
    
    cout << "Data: " << data << endl;
    
    return 0;
}
```

**Input:**
```
Muhammad Rizki;1234567
```

**Output:**
```
Data: Muhammad Rizki
```

**💡 Tips:** `';'` tidak akan tersimpan dalam string, "1234567" masih di buffer.

---

## Problem: Mixing `cin >>` dan `cin.getline()`

### ⚠️ MASALAH UMUM!
```cpp
int umur;
char nama[50];

cout << "Umur: ";
cin >> umur;  // Baca angka

cout << "Nama: ";
cin.getline(nama, 50);  // ⚠️ Langsung skip! Kenapa?

cout << "Nama Anda: " << nama << endl;  // Output: "" (kosong)
```

**Problem:** Setelah `cin >> umur`, karakter Enter (`'\n'`) masih tertinggal di buffer!

### Alur yang Terjadi:
```
Input: 21[Enter]
       ↓
cin >> umur;  // Baca "21", Enter masih di buffer
       ↓
cin.getline(nama, 50);  // Langsung baca Enter → string kosong!
```

---

## Solusi: `cin.ignore()` untuk Clear Buffer

### Syntax
```cpp
cin.ignore();  // Abaikan 1 karakter
cin.ignore(n);  // Abaikan n karakter
cin.ignore(numeric_limits<streamsize>::max(), '\n');  // Abaikan sampai Enter
```

### ✅ SOLUSI LENGKAP:
```cpp
#include <iostream>
#include <limits>  // Untuk numeric_limits
using namespace std;

int main() {
    int umur;
    char nama[50];
    
    cout << "Umur: ";
    cin >> umur;
    cin.ignore(numeric_limits<streamsize>::max(), '\n');  // Clear buffer!
    
    cout << "Nama lengkap: ";
    cin.getline(nama, 50);  // Sekarang berfungsi normal!
    
    cout << "Nama: " << nama << ", Umur: " << umur << endl;
    
    return 0;
}
```

**💡 Best Practice:** Selalu gunakan `cin.ignore()` setelah `cin >>` jika diikuti `getline()`!

---

## Solusi 2: `getline()` untuk C++ String

### Syntax (untuk C++ string class)
```cpp
getline(cin, string_variable);
getline(cin, string_variable, delimiter);
```

### Karakteristik:
- ✅ Untuk tipe data `string` (bukan char array)
- ✅ Otomatis resize (tidak perlu tentukan ukuran)
- ✅ Lebih aman dari buffer overflow
- ✅ Lebih mudah digunakan

### Include yang Dibutuhkan:
```cpp
#include <string>  // Untuk tipe data string
```

---

## `getline()` - Contoh Penggunaan

### Contoh dengan C++ String
```cpp
#include <iostream>
#include <string>  // Penting!
using namespace std;

int main() {
    string nama;
    string alamat;
    string hobi;
    
    cout << "Nama lengkap: ";
    getline(cin, nama);  // Otomatis handle ukuran!
    
    cout << "Alamat: ";
    getline(cin, alamat);
    
    cout << "Hobi: ";
    getline(cin, hobi);
    
    cout << "\n=== Profil Mahasiswa ===" << endl;
    cout << "Nama: " << nama << endl;
    cout << "Alamat: " << alamat << endl;
    cout << "Hobi: " << hobi << endl;
    cout << "Panjang nama: " << nama.length() << " karakter" << endl;
    
    return 0;
}
```

---

## `getline()` vs `cin.getline()`

### Perbedaan Utama

| Aspek | `cin.getline()` | `getline()` |
|-------|----------------|-------------|
| **Untuk tipe** | C-string (char array) | C++ string |
| **Syntax** | `cin.getline(arr, size)` | `getline(cin, str)` |
| **Ukuran** | Harus ditentukan | Otomatis |
| **Include** | `<iostream>` | `<string>` |
| **Buffer overflow** | Bisa terjadi | Aman |
| **Kemudahan** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

### Contoh Berdampingan:
```cpp
// C-string
char nama1[50];
cin.getline(nama1, 50);

// C++ string
string nama2;
getline(cin, nama2);
```

**💡 Rekomendasi:** Gunakan `getline()` dengan C++ string untuk kemudahan!

---

## Mixing dengan `cin >>` (C++ String)

### ⚠️ Problem Sama dengan C-string
```cpp
int nim;
string nama;

cout << "NIM: ";
cin >> nim;  // Enter masih di buffer

cout << "Nama: ";
getline(cin, nama);  // Skip!
```

### ✅ Solusi: `cin.ignore()`
```cpp
int nim;
string nama;

cout << "NIM: ";
cin >> nim;
cin.ignore();  // Clear Enter dari buffer

cout << "Nama: ";
getline(cin, nama);  // Berfungsi normal!

cout << "NIM: " << nim << ", Nama: " << nama << endl;
```

**📌 INGAT:** Masalah buffer terjadi saat mixing `cin >>` dengan ANY getline!

---

## Perbandingan Semua Input Methods

| Method | Untuk Tipe | Baca Spasi? | Ukuran | Buffer Overflow Risk |
|--------|-----------|-------------|--------|---------------------|
| `cin >>` | char[], string | ❌ Tidak | - | Rendah (berhenti di spasi) |
| `cin.getline()` | char[] (C-string) | ✅ Ya | Harus ditentukan | Sedang (jika size kurang) |
| `getline()` | string (C++) | ✅ Ya | Otomatis | ❌ Tidak ada |
| `cin.get()` | char (single) | - | 1 karakter | Tidak ada |

### Rekomendasi Penggunaan:
- **Single word tanpa spasi:** `cin >>`
- **C-string dengan spasi:** `cin.getline(arr, size)`
- **C++ string dengan spasi:** `getline(cin, str)` ← **RECOMMENDED!**
- **Password/sensitive:** `getline()` dengan validasi

---

## Best Practices untuk Input String

### ✅ DO (Lakukan):
1. Gunakan `getline()` dengan C++ string untuk input multi-word
2. Selalu `cin.ignore()` setelah `cin >>` jika diikuti getline
3. Validasi panjang input untuk keamanan
4. Clear buffer sebelum input penting

```cpp
// Good practice
string nama;
cout << "Nama: ";
getline(cin, nama);

if (nama.length() > 50) {
    cout << "Nama terlalu panjang!" << endl;
}
```

---

## Best Practices (lanjutan)

### ❌ DON'T (Jangan):
1. Jangan gunakan `cin >>` untuk nama lengkap/alamat
2. Jangan lupa clear buffer saat mixing input
3. Jangan abaikan validasi input

```cpp
// Bad practice
char nama[50];
cin >> nama;  // ❌ Tidak bisa input "Muhammad Rizki"

// Bad practice
int umur;
char alamat[100];
cin >> umur;
cin.getline(alamat, 100);  // ❌ Skip! Lupa cin.ignore()
```

### 💡 Golden Rule:
**"Jika butuh input dengan spasi, gunakan getline. Jika mixing dengan cin >>, gunakan cin.ignore()!"**

---

## Contoh Program Lengkap - Form Input

```cpp
#include <iostream>
#include <string>
#include <limits>
using namespace std;

int main() {
    string nama, alamat, prodi;
    int nim, umur;
    
    cout << "=== FORM PENDAFTARAN MAHASISWA ===" << endl;
    
    cout << "NIM: ";
    cin >> nim;
    
    cout << "Umur: ";
    cin >> umur;
    cin.ignore(numeric_limits<streamsize>::max(), '\n');  // Clear buffer!
    
    cout << "Nama Lengkap: ";
    getline(cin, nama);
    
    cout << "Program Studi: ";
    getline(cin, prodi);
    
    cout << "Alamat: ";
    getline(cin, alamat);
    
    // Output
    cout << "\n=== DATA MAHASISWA ===" << endl;
    cout << "NIM: " << nim << endl;
    cout << "Nama: " << nama << endl;
    cout << "Umur: " << umur << " tahun" << endl;
    cout << "Prodi: " << prodi << endl;
    cout << "Alamat: " << alamat << endl;
    
    return 0;
}
```

# 3. C-String (Char Array)

---

## Konsep C-String

**C-String** adalah array of characters yang diakhiri dengan **null terminator** (`'\0'`).

### Struktur Dasar
```
String "HALO" dalam memory:
┌───┬───┬───┬───┬────┐
│ H │ A │ L │ O │ \0 │
└───┴───┴───┴───┴────┘
  0   1   2   3   4
```

### Karakteristik Penting:
- Array karakter dengan tipe data `char`
- **HARUS** diakhiri dengan `'\0'` (null terminator)
- Ukuran array = jumlah karakter + 1 (untuk `'\0'`)
- Index dimulai dari 0

**⚠️ Penting:** Tanpa null terminator, fungsi string tidak tahu kapan harus berhenti!

---

## Deklarasi C-String

### Cara 1: Deklarasi dengan Ukuran
```cpp
char nama[20];  // Array 20 karakter (masih kosong)
```

### Cara 2: Deklarasi + Inisialisasi Langsung
```cpp
char nama[20] = "Budi";
```
Memory:
```
┌───┬───┬───┬───┬────┬───┬───┬───┬─────┬────┐
│ B │ u │ d │ i │ \0 │   │   │   │ ... │    │
└───┴───┴───┴───┴────┴───┴───┴───┴─────┴────┘
  0   1   2   3   4    5   6   7       19
```
Hanya 5 posisi terpakai (termasuk `\0`), sisanya kosong.

---

## Deklarasi C-String (lanjutan)

### Cara 3: Ukuran Otomatis
```cpp
char nama[] = "Budi";  // Compiler otomatis alokasi 5 char
```
Memory:
```
┌───┬───┬───┬───┬────┐
│ B │ u │ d │ i │ \0 │
└───┴───┴───┴───┴────┘
  0   1   2   3   4
```

### Cara 4: Inisialisasi Karakter per Karakter
```cpp
char nama[5] = {'B', 'u', 'd', 'i', '\0'};
```

**💡 Tips:** Cara 2 paling umum digunakan karena fleksibel!

---

## Null Terminator (`\0`)

### Apa itu Null Terminator?
- Karakter khusus dengan nilai ASCII **0**
- Menandai **akhir dari string**
- Ditulis sebagai `'\0'` (backslash zero)
- **Otomatis ditambahkan** saat inisialisasi dengan `"..."`

### Kenapa Penting?

```cpp
char nama1[] = "Budi";      // ✅ Ada \0
char nama2[] = {'B','u','d','i'};  // ❌ Tidak ada \0
```

**Masalah tanpa `\0`:**
```cpp
cout << nama2;  // ⚠️ Cetak karakter sampai ketemu \0 di memori!
                // Output tidak terprediksi: "Budi╣►◄☺♫..."
```

**⚠️ CRITICAL:** Fungsi seperti `strlen()`, `strcpy()`, `cout` bergantung pada `\0` untuk tahu kapan string berakhir!

---

## Visualisasi Memory Representation

### String "UMI"
```cpp
char kampus[] = "UMI";
```

**Representasi Memory:**
```
Alamat Memory:    1000  1001  1002  1003
                  ┌───┬───┬───┬────┐
Isi (char):       │ U │ M │ I │ \0 │
                  └───┴───┴───┴────┘
ASCII (decimal):   85   77   73    0
Index:             [0]  [1]  [2]  [3]
```

### Akses Individual:
```cpp
kampus[0] = 'U'
kampus[1] = 'M'
kampus[2] = 'I'
kampus[3] = '\0'
```

---

## Contoh Kode Lengkap

```cpp
#include <iostream>
using namespace std;

int main() {
    // Deklarasi dan inisialisasi
    char nama[50] = "Muhammad Rizki";
    char prodi[] = "Informatika";
    char nim[15];
    
    // Input
    cout << "Masukkan NIM: ";
    cin >> nim;  // ⚠️ Tidak bisa input dengan spasi!
    
    // Output
    cout << "Nama: " << nama << endl;
    cout << "Prodi: " << prodi << endl;
    cout << "NIM: " << nim << endl;
    
    // Akses karakter individual
    cout << "Huruf pertama nama: " << nama[0] << endl;  // Output: M
    
    return 0;
}
```

---

## Common Mistakes (Kesalahan Umum)

### ❌ Kesalahan 1: Ukuran Array Kurang
```cpp
char nama[4] = "Budi";  // ❌ SALAH!
// Butuh 5 (B-u-d-i-\0), tapi cuma 4
```

### ❌ Kesalahan 2: Lupa Null Terminator
```cpp
char nama[5];
nama[0] = 'B';
nama[1] = 'u';
nama[2] = 'd';
nama[3] = 'i';
// Lupa nama[4] = '\0'; ❌
```

### ❌ Kesalahan 3: Assignment Langsung (Tidak Bisa!)
```cpp
char nama[20];
nama = "Budi";  // ❌ ERROR! Cannot assign array
```
**Solusi:** Gunakan `strcpy()` (akan dipelajari nanti)

---

## Common Mistakes (lanjutan)

### ❌ Kesalahan 4: Input dengan Spasi
```cpp
char nama[50];
cout << "Nama lengkap: ";
cin >> nama;  // ⚠️ Hanya baca sampai spasi!

// Input: "Muhammad Rizki"
// Yang tersimpan: "Muhammad"
// "Rizki" hilang! ❌
```
**Solusi:** Gunakan `cin.getline()` (akan dipelajari nanti)

### ✅ Best Practices:
1. Selalu alokasi ukuran **lebih besar** dari yang dibutuhkan
2. Pastikan ada `'\0'` di akhir string
3. Gunakan `strcpy()` untuk assignment
4. Gunakan `cin.getline()` untuk input dengan spasi

---

## Latihan Cepat

**Berapa ukuran array minimal yang dibutuhkan?**

1. String "C++" → `____` karakter
2. String "Universitas Muslim Indonesia" → `____` karakter  
3. String "2024" → `____` karakter
4. String "" (empty string) → `____` karakter

**Jawaban:**
1. 4 karakter (C-+-+-\0)
2. 32 karakter (31 huruf + 1 \0)
3. 5 karakter (2-0-2-4-\0)
4. 1 karakter (hanya \0)

**💡 Rumus:** Jumlah karakter = panjang string + 1

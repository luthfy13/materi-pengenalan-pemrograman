# 4. String Functions

---

## Library `<cstring>` / `<string.h>`

Untuk memanipulasi C-string, kita perlu menggunakan library **string functions**.

### Include Library
```cpp
#include <cstring>   // C++ style (recommended)
// atau
#include <string.h>  // C style (legacy)
```

### Fungsi-fungsi yang Akan Dipelajari:

| Fungsi | Kegunaan |
|--------|----------|
| `strlen()` | Menghitung panjang string |
| `strcpy()` | Menyalin string |
| `strcmp()` | Membandingkan string |
| `strcat()` | Menggabungkan string |
| `strupr()` | Konversi ke UPPERCASE |
| `strlwr()` | Konversi ke lowercase |

**💡 Semua fungsi ini bekerja dengan C-string (char array)!**

---

## `strlen()` - Menghitung Panjang String

### Syntax
```cpp
size_t strlen(const char* str);
```

### Fungsi
Menghitung **jumlah karakter** dalam string (tidak termasuk `'\0'`)

### Return Value
Panjang string (tipe: `size_t` ≈ unsigned int)

### Contoh Penggunaan
```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char nama[] = "Budi";
    char prodi[] = "Informatika";
    
    cout << "Panjang nama: " << strlen(nama) << endl;    // Output: 4
    cout << "Panjang prodi: " << strlen(prodi) << endl;  // Output: 11
    
    return 0;
}
```

---

## `strlen()` - Cara Kerja

**String "UMI":**
```
┌───┬───┬───┬────┐
│ U │ M │ I │ \0 │
└───┴───┴───┴────┘
  0   1   2   3
```

`strlen()` menghitung dari index 0 sampai sebelum `\0`:
- `strlen("UMI")` = **3** (tidak menghitung `\0`)

### Contoh Lebih Lanjut
```cpp
char str1[] = "Hello World";
char str2[] = "";  // empty string
char str3[50] = "C++";

cout << strlen(str1);  // Output: 11
cout << strlen(str2);  // Output: 0
cout << strlen(str3);  // Output: 3 (hanya menghitung "C++")
```

**⚠️ Perhatian:** `strlen()` hanya menghitung karakter sampai `\0` pertama!

---

## `strcpy()` - Menyalin String

### Syntax
```cpp
char* strcpy(char* destination, const char* source);
```

### Fungsi
Menyalin string dari **source** ke **destination**

### Return Value
Pointer ke destination

### Contoh Penggunaan
```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char sumber[] = "Informatika";
    char tujuan[50];  // Harus cukup besar!
    
    strcpy(tujuan, sumber);
    
    cout << "Sumber: " << sumber << endl;    // Output: Informatika
    cout << "Tujuan: " << tujuan << endl;    // Output: Informatika
    
    return 0;
}
```

---

## `strcpy()` - Cara Kerja & Peringatan

### Proses Copy
```cpp
char dest[20];
char src[] = "UMI";
strcpy(dest, src);
```

**Before:**
```
src:  │ U │ M │ I │ \0 │
dest: │ ? │ ? │ ? │ ?  │ ...
```

**After:**
```
src:  │ U │ M │ I │ \0 │
dest: │ U │ M │ I │ \0 │ ...
```

### ⚠️ PERINGATAN: Buffer Overflow!
```cpp
char dest[5];
char src[] = "Universitas";  // 11 karakter + \0 = 12

strcpy(dest, src);  // ❌ BAHAYA! Buffer overflow!
// dest hanya 5, tapi src perlu 12
```

**✅ Solusi:** Gunakan `strncpy()` atau pastikan destination cukup besar!

---

## `strcmp()` - Membandingkan String

### Syntax
```cpp
int strcmp(const char* str1, const char* str2);
```

### Fungsi
Membandingkan dua string secara **leksikografis** (seperti kamus)

### Return Value
- **0** → str1 sama dengan str2
- **< 0** (negatif) → str1 < str2
- **> 0** (positif) → str1 > str2

### Contoh Penggunaan
```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char str1[] = "Apple";
    char str2[] = "Banana";
    char str3[] = "Apple";
    
    cout << strcmp(str1, str2) << endl;  // Negatif (Apple < Banana)
    cout << strcmp(str1, str3) << endl;  // 0 (Apple = Apple)
    cout << strcmp(str2, str1) << endl;  // Positif (Banana > Apple)
    
    return 0;
}
```

---

## `strcmp()` - Penggunaan dalam Kondisi

### ❌ SALAH! Jangan Gunakan `==` untuk String
```cpp
char nama[20] = "Budi";

if (nama == "Budi") {  // ❌ SALAH! Membandingkan alamat, bukan isi
    cout << "Nama adalah Budi";
}
```

### ✅ BENAR! Gunakan `strcmp()`
```cpp
char nama[20] = "Budi";

if (strcmp(nama, "Budi") == 0) {  // ✅ BENAR!
    cout << "Nama adalah Budi";
}
```

### Contoh Praktis
```cpp
char password[20];
cout << "Masukkan password: ";
cin >> password;

if (strcmp(password, "admin123") == 0) {
    cout << "Login berhasil!" << endl;
} else {
    cout << "Password salah!" << endl;
}
```

---

## `strcat()` - Menggabungkan String

### Syntax
```cpp
char* strcat(char* destination, const char* source);
```

### Fungsi
Menambahkan (concatenate) **source** ke **akhir destination**

### Return Value
Pointer ke destination

### Contoh Penggunaan
```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char nama[50] = "Muhammad";  // Harus cukup besar!
    char belakang[] = " Rizki";
    
    strcat(nama, belakang);  // Gabungkan
    
    cout << nama << endl;  // Output: Muhammad Rizki
    
    return 0;
}
```

---

## `strcat()` - Cara Kerja & Peringatan

### Proses Concatenation
```cpp
char str1[20] = "Hello";
char str2[] = " World";
strcat(str1, str2);
```

**Before:**
```
str1: │ H │ e │ l │ l │ o │ \0 │ ? │ ? │ ...
str2: │   │ W │ o │ r │ l │ d │ \0 │
```

**After:**
```
str1: │ H │ e │ l │ l │ o │   │ W │ o │ r │ l │ d │ \0 │
str2: │   │ W │ o │ r │ l │ d │ \0 │ (tidak berubah)
```

### ⚠️ PERINGATAN: Buffer Overflow!
```cpp
char str1[10] = "Hello";
char str2[] = " World Programming";

strcat(str1, str2);  // ❌ BAHAYA! str1 tidak cukup!
```

**✅ Pastikan:** Ukuran destination ≥ strlen(dest) + strlen(source) + 1

---

## `strupr()` dan `strlwr()` - Konversi Case

### `strupr()` - Konversi ke UPPERCASE
```cpp
char* strupr(char* str);
```

### `strlwr()` - Konversi ke lowercase
```cpp
char* strlwr(char* str);
```

### Contoh Penggunaan
```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char text1[50] = "Informatika";
    char text2[50] = "TEKNIK";
    
    strupr(text1);  // Konversi ke uppercase
    strlwr(text2);  // Konversi ke lowercase
    
    cout << text1 << endl;  // Output: INFORMATIKA
    cout << text2 << endl;  // Output: teknik
    
    return 0;
}
```

**📝 Catatan:** Fungsi ini **memodifikasi string asli**!

---

## Fungsi Tambahan Lainnya

### `strncpy()` - Copy dengan Batas
```cpp
char dest[10];
strncpy(dest, "Hello World", 5);  // Copy 5 karakter saja
dest[5] = '\0';  // Manual tambah null terminator
// dest = "Hello"
```

### `strncat()` - Concatenate dengan Batas
```cpp
char str[20] = "Hello";
strncat(str, " World Programming", 6);  // Tambah 6 karakter
// str = "Hello World"
```

### `strchr()` - Cari Karakter
```cpp
char text[] = "Informatika";
char* pos = strchr(text, 'm');  // Cari huruf 'm'
// pos menunjuk ke "matika"
```

**💡 Fungsi dengan 'n' lebih aman karena ada batas!**

---

## Rangkuman String Functions

| Fungsi | Kegunaan | Return | Modifikasi String? |
|--------|----------|--------|-------------------|
| `strlen(str)` | Hitung panjang | int | ❌ Tidak |
| `strcpy(dest, src)` | Salin string | char* | ✅ Ya (dest) |
| `strcmp(s1, s2)` | Bandingkan | int | ❌ Tidak |
| `strcat(dest, src)` | Gabungkan | char* | ✅ Ya (dest) |
| `strupr(str)` | Ke uppercase | char* | ✅ Ya |
| `strlwr(str)` | Ke lowercase | char* | ✅ Ya |

### ⚠️ Poin Penting:
1. Selalu cek ukuran destination sebelum copy/concat
2. Gunakan `strcmp()` untuk membandingkan, bukan `==`
3. Fungsi yang memodifikasi akan mengubah string asli
4. Return value biasanya pointer ke destination

---

## Contoh Program Lengkap

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char firstName[50], lastName[50];
    char fullName[100];
    
    // Input
    cout << "Nama depan: ";
    cin >> firstName;
    cout << "Nama belakang: ";
    cin >> lastName;
    
    // Proses: Gabungkan nama
    strcpy(fullName, firstName);  // Copy firstName ke fullName
    strcat(fullName, " ");        // Tambah spasi
    strcat(fullName, lastName);   // Tambah lastName
    
    // Konversi ke uppercase
    strupr(fullName);
    
    // Output
    cout << "Nama lengkap: " << fullName << endl;
    cout << "Panjang nama: " << strlen(fullName) << " karakter" << endl;
    
    return 0;
}
```

**Contoh Output:**
```
Nama depan: Muhammad
Nama belakang: Rizki
Nama lengkap: MUHAMMAD RIZKI
Panjang nama: 14 karakter
```

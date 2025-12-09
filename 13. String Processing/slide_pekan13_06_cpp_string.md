# 6. C++ String Class

---

## Pengenalan C++ String (Modern Way)

### Apa itu C++ String?
- **Class** bawaan C++ untuk manipulasi string
- Lebih mudah dan aman dibanding C-string
- Ukuran **dinamis** (otomatis menyesuaikan)
- Banyak **method** dan **operator** built-in

### Include Library
```cpp
#include <string>  // Wajib!
```

### Deklarasi & Inisialisasi
```cpp
string nama;                    // String kosong
string prodi = "Informatika";   // Inisialisasi langsung
string kampus("UMI");           // Constructor style
string copy = prodi;            // Copy dari string lain
```

**💡 Simple & Clean!** Tidak perlu khawatir tentang ukuran array atau `'\0'`!

---

## Keuntungan C++ String

### ✅ Keuntungan Dibanding C-String:

| Fitur | C-String | C++ String |
|-------|----------|------------|
| **Deklarasi** | `char str[50];` | `string str;` |
| **Ukuran dinamis** | ❌ Fixed | ✅ Otomatis resize |
| **Null terminator** | ⚠️ Manual | ✅ Otomatis |
| **Concatenation** | `strcat()` | Operator `+` |
| **Comparison** | `strcmp()` | Operator `==` |
| **Panjang** | `strlen()` | `.length()` |
| **Buffer overflow** | ⚠️ Risiko tinggi | ✅ Aman |
| **Substring** | Manual | `.substr()` |
| **Search** | `strstr()` | `.find()` |

**📌 Kesimpulan:** C++ string lebih **mudah**, **aman**, dan **powerful**!

---

## Operasi Dasar - Concatenation (Penggabungan)

### Menggunakan Operator `+`
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string firstName = "Muhammad";
    string lastName = "Rizki";
    
    // Concatenation dengan +
    string fullName = firstName + " " + lastName;
    
    cout << fullName << endl;  // Output: Muhammad Rizki
    
    return 0;
}
```

### Menggunakan Operator `+=`
```cpp
string text = "Hello";
text += " World";       // Append
text += "!";            // Append lagi
cout << text << endl;   // Output: Hello World!
```

**💡 Jauh lebih mudah daripada `strcat()`!**

---

## Operasi Dasar - Comparison (Perbandingan)

### Menggunakan Operator `==`, `!=`, `<`, `>`, dll

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string pass1 = "admin123";
    string pass2 = "admin123";
    string pass3 = "user456";
    
    // Perbandingan sama dengan
    if (pass1 == pass2) {
        cout << "Password sama" << endl;  // ✅ Output ini
    }
    
    // Perbandingan tidak sama
    if (pass1 != pass3) {
        cout << "Password berbeda" << endl;  // ✅ Output ini
    }
    
    // Perbandingan leksikografis
    if ("Apple" < "Banana") {
        cout << "Apple comes before Banana" << endl;  // ✅ Output ini
    }
    
    return 0;
}
```

**🎉 Tidak perlu `strcmp()`! Langsung pakai `==`!**

---

## Method `.length()` dan `.size()`

### Menghitung Panjang String

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string nama = "Muhammad Rizki";
    string prodi = "Teknik Informatika";
    
    cout << "Panjang nama: " << nama.length() << endl;    // Output: 14
    cout << "Panjang prodi: " << prodi.size() << endl;    // Output: 18
    
    // .length() dan .size() sama saja!
    
    return 0;
}
```

### Cek String Kosong
```cpp
string text;

if (text.empty()) {
    cout << "String kosong!" << endl;  // ✅ Output ini
}

// Atau
if (text.length() == 0) {
    cout << "String kosong!" << endl;
}
```

---

## Method `.substr()` - Substring

### Syntax
```cpp
string.substr(start_position)           // Dari start sampai akhir
string.substr(start_position, length)   // Dari start, ambil length karakter
```

### Contoh Penggunaan
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string text = "Universitas Muslim Indonesia";
    
    // Ambil dari index 12 sampai akhir
    string word1 = text.substr(12);
    cout << word1 << endl;  // Output: Muslim Indonesia
    
    // Ambil dari index 12, panjang 6 karakter
    string word2 = text.substr(12, 6);
    cout << word2 << endl;  // Output: Muslim
    
    // Ambil 11 karakter pertama
    string word3 = text.substr(0, 11);
    cout << word3 << endl;  // Output: Universitas
    
    return 0;
}
```

**💡 Index dimulai dari 0!**

---

## Method `.find()` - Pencarian String

### Syntax
```cpp
size_t position = string.find(substring);
size_t position = string.find(substring, start_position);
```

### Return Value
- **Index** jika ditemukan
- **`string::npos`** jika tidak ditemukan

### Contoh Penggunaan
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string email = "lutfi@umi.ac.id";
    
    // Cari posisi '@'
    size_t pos = email.find('@');
    
    if (pos != string::npos) {
        cout << "@ ditemukan di index: " << pos << endl;  // Output: 5
        
        // Ambil username (sebelum @)
        string username = email.substr(0, pos);
        cout << "Username: " << username << endl;  // Output: lutfi
        
        // Ambil domain (setelah @)
        string domain = email.substr(pos + 1);
        cout << "Domain: " << domain << endl;  // Output: umi.ac.id
    }
    
    return 0;
}
```

---

## Method `.find()` - Contoh Validasi

### Validasi Email Sederhana
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string email;
    
    cout << "Masukkan email: ";
    getline(cin, email);
    
    size_t atPos = email.find('@');
    size_t dotPos = email.find('.', atPos);  // Cari '.' setelah '@'
    
    if (atPos != string::npos && dotPos != string::npos && 
        atPos > 0 && dotPos > atPos + 1) {
        cout << "Format email valid!" << endl;
    } else {
        cout << "Format email tidak valid!" << endl;
    }
    
    return 0;
}
```

**Validasi:**
- Ada karakter `@`
- Ada karakter `.` setelah `@`
- Ada karakter sebelum `@`
- Ada karakter antara `@` dan `.`

---

## Method `.replace()` - Mengganti Substring

### Syntax
```cpp
string.replace(start_position, length, new_string);
```

### Contoh Penggunaan
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string text = "Saya belajar Java";
    
    cout << "Sebelum: " << text << endl;
    
    // Ganti "Java" dengan "C++"
    size_t pos = text.find("Java");
    if (pos != string::npos) {
        text.replace(pos, 4, "C++");  // Dari pos, hapus 4 char, ganti "C++"
    }
    
    cout << "Sesudah: " << text << endl;  // Output: Saya belajar C++
    
    return 0;
}
```

### Contoh Sensor Kata
```cpp
string message = "Password: admin123";
size_t pos = message.find("admin123");
if (pos != string::npos) {
    message.replace(pos, 8, "********");
}
cout << message << endl;  // Output: Password: ********
```

---

## Method `.insert()` dan `.erase()`

### `.insert()` - Menyisipkan String
```cpp
string text = "Hello World";
text.insert(6, "Beautiful ");  // Sisipkan di index 6
cout << text << endl;  // Output: Hello Beautiful World
```

### `.erase()` - Menghapus Bagian String
```cpp
string text = "Hello Beautiful World";

// Hapus dari index 6, sebanyak 10 karakter
text.erase(6, 10);
cout << text << endl;  // Output: Hello World

// Hapus dari index 5 sampai akhir
text.erase(5);
cout << text << endl;  // Output: Hello
```

---

## Method `.at()` - Akses Karakter Individual

### Syntax
```cpp
char character = string.at(index);
string[index] = new_char;  // Bisa juga pakai []
```

### Contoh Penggunaan
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string text = "Hello";
    
    // Akses karakter
    cout << "Karakter pertama: " << text.at(0) << endl;  // Output: H
    cout << "Karakter ketiga: " << text[2] << endl;      // Output: l
    
    // Modifikasi karakter
    text[0] = 'h';  // Ganti 'H' dengan 'h'
    cout << text << endl;  // Output: hello
    
    // Iterasi setiap karakter
    for (int i = 0; i < text.length(); i++) {
        cout << text[i] << " ";
    }
    // Output: h e l l o
    
    return 0;
}
```

**💡 `.at()` lebih aman karena ada boundary checking, `[]` lebih cepat.**

---

## Method Konversi Case (C++11 onwards)

### Manual Konversi dengan Transform
```cpp
#include <iostream>
#include <string>
#include <algorithm>  // Untuk transform
#include <cctype>     // Untuk toupper, tolower
using namespace std;

int main() {
    string text = "Informatika";
    
    // Konversi ke uppercase
    transform(text.begin(), text.end(), text.begin(), ::toupper);
    cout << text << endl;  // Output: INFORMATIKA
    
    // Konversi ke lowercase
    transform(text.begin(), text.end(), text.begin(), ::tolower);
    cout << text << endl;  // Output: informatika
    
    return 0;
}
```

**📝 Catatan:** C++ string tidak punya method `toUpper()` atau `toLower()` built-in seperti bahasa lain.

---

## Conversion: C-String ↔ C++ String

### C-String → C++ String (Mudah)
```cpp
char cstr[] = "Hello";
string cppstr = cstr;  // Otomatis convert!
```

### C++ String → C-String (Perlu Method)
```cpp
string cppstr = "Hello";
const char* cstr = cppstr.c_str();  // Konversi ke C-string

// Contoh: Untuk fungsi yang butuh C-string
cout << strlen(cstr) << endl;  // strlen() butuh C-string
```

### Contoh Praktis
```cpp
#include <iostream>
#include <string>
#include <cstring>
using namespace std;

int main() {
    string cppString = "Informatika";
    
    // Konversi ke C-string untuk menggunakan strlen()
    const char* cString = cppString.c_str();
    cout << "Panjang (strlen): " << strlen(cString) << endl;
    
    // Atau langsung pakai .length()
    cout << "Panjang (.length): " << cppString.length() << endl;
    
    return 0;
}
```

---

## Rangkuman C++ String Methods

| Method | Fungsi | Return | Contoh |
|--------|--------|--------|--------|
| `.length()` / `.size()` | Panjang string | int | `str.length()` |
| `.empty()` | Cek kosong | bool | `str.empty()` |
| `.substr(pos, len)` | Ambil substring | string | `str.substr(0, 5)` |
| `.find(sub)` | Cari substring | size_t | `str.find("@")` |
| `.replace(pos, len, new)` | Ganti substring | string& | `str.replace(0, 5, "Hi")` |
| `.insert(pos, str)` | Sisipkan string | string& | `str.insert(5, "!")` |
| `.erase(pos, len)` | Hapus substring | string& | `str.erase(0, 5)` |
| `.at(index)` / `[index]` | Akses karakter | char | `str[0]` |
| `.c_str()` | Konversi ke C-string | const char* | `str.c_str()` |
| `.clear()` | Kosongkan string | void | `str.clear()` |

**💡 Masih banyak method lainnya! Lihat dokumentasi C++ untuk lengkapnya.**

---

## Contoh Program Lengkap - Text Processing

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string text, search, replace;
    
    // Input
    cout << "Masukkan teks: ";
    getline(cin, text);
    
    cout << "Kata yang dicari: ";
    getline(cin, search);
    
    cout << "Ganti dengan: ";
    getline(cin, replace);
    
    // Process: Find and replace
    size_t pos = text.find(search);
    
    if (pos != string::npos) {
        text.replace(pos, search.length(), replace);
        cout << "\n=== HASIL ===" << endl;
        cout << text << endl;
    } else {
        cout << "\nKata '" << search << "' tidak ditemukan!" << endl;
    }
    
    return 0;
}
```

**Contoh Output:**
```
Masukkan teks: Saya belajar Java
Kata yang dicari: Java
Ganti dengan: C++

=== HASIL ===
Saya belajar C++
```

---

## Perbandingan Final: C-String vs C++ String

### Kapan Menggunakan C-String?
- Legacy code / compatibility dengan C
- Performance critical (sangat jarang)
- Embedded systems / memory constrained
- Interface dengan low-level API

### Kapan Menggunakan C++ String?
- ✅ **Semua aplikasi modern!**
- Manipulasi string kompleks
- Ingin kode lebih readable dan maintainable
- Safety dan kemudahan lebih penting

### 💡 Rekomendasi untuk Mahasiswa:
**Fokus belajar C++ string untuk project-project Anda!** Pahami C-string untuk konsep dasar, tapi gunakan C++ string dalam praktik.

**Best of both worlds:** Pahami keduanya, gunakan yang paling tepat untuk situasi!

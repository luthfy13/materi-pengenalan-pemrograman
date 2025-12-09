# 2. Pengantar String

---

## Apa itu String?

**String** adalah sekumpulan karakter yang membentuk teks atau kata.

### Definisi
- Sequence of characters (urutan karakter)
- Digunakan untuk menyimpan dan memanipulasi data teks
- Setiap karakter menempati posisi tertentu (index)

### Contoh Penggunaan dalam Kehidupan Sehari-hari

```
"Muhammad Rizki"     → Nama mahasiswa
"Informatika"        → Nama program studi
"lutfi@umi.ac.id"    → Email address
"12345678"           → NIM (disimpan sebagai string)
"Jl. Urip Sumoharjo" → Alamat
"Password123!"       → Password/kata sandi
```

**💡 Insight:** Hampir semua data yang kita input ke komputer melibatkan string!

---

## Dua Jenis String di C++

C++ menyediakan **2 cara** untuk bekerja dengan string:

### 1. **C-String** (Char Array) - Traditional Way
- Warisan dari bahasa C
- Menggunakan array of char
- Diakhiri dengan null terminator `'\0'`
- Library: `<cstring>` atau `<string.h>`

```cpp
char nama[20] = "Budi";
```

**Karakteristik:**
- ✅ Lebih efisien untuk memori terbatas
- ❌ Lebih rumit untuk manipulasi
- ❌ Rentan buffer overflow

---

## Dua Jenis String di C++ (lanjutan)

### 2. **C++ String** (String Class) - Modern Way
- Fitur modern C++
- Menggunakan class `string`
- Ukuran dinamis (otomatis menyesuaikan)
- Library: `<string>`

```cpp
string nama = "Budi";
```

**Karakteristik:**
- ✅ Lebih mudah digunakan
- ✅ Aman dari buffer overflow
- ✅ Banyak method built-in
- ❌ Sedikit lebih lambat (overhead)

---

## Perbandingan Singkat

| Aspek | C-String | C++ String |
|-------|----------|------------|
| **Deklarasi** | `char str[50];` | `string str;` |
| **Library** | `<cstring>` | `<string>` |
| **Ukuran** | Fixed (harus ditentukan) | Dynamic (otomatis) |
| **Null Terminator** | Wajib `'\0'` | Otomatis dikelola |
| **Concatenation** | `strcat()` function | Operator `+` |
| **Comparison** | `strcmp()` function | Operator `==` |
| **Input dengan spasi** | `cin.getline()` | `getline(cin, str)` |
| **Kemudahan** | ⭐⭐ | ⭐⭐⭐⭐⭐ |

**📌 Rekomendasi:** Gunakan C++ string untuk kemudahan, gunakan C-string jika perlu efisiensi tinggi atau kompatibilitas dengan C.

---

## Kapan Menggunakan Masing-masing?

### Gunakan **C-String** jika:
- Bekerja dengan legacy code (kode lama)
- Perlu kompatibilitas dengan library C
- Sistem dengan keterbatasan memori ketat
- Interface dengan hardware/embedded systems

### Gunakan **C++ String** jika:
- Aplikasi modern dan general purpose
- Butuh manipulasi string yang kompleks
- Ingin kode lebih mudah dibaca dan maintain
- **Pemula/belajar pemrograman** ← Recommended!

**💡 Dalam praktikum:** Kita akan belajar **KEDUANYA** agar paham konsep fundamental dan cara modern!

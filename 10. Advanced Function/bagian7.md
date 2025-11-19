# BAGIAN 7: PENUTUP

## Pengenalan Pemrograman - Pekan 10

---

---

# PRAKTIKUM INTEGRASI
## Latihan Menggunakan Semua Konsep

---

### **Soal: Sistem Manajemen Data Mahasiswa**

Buat program yang menggunakan **SEMUA 5 KONSEP** yang sudah dipelajari:

**Requirements:**

**1. Pass by Reference** - untuk input data mahasiswa
```cpp
void inputMahasiswa(string &nama, int &umur, float &ipk)
```

**2. Default Parameters** - untuk formatting output
```cpp
void tampilkan(string nama, int lebar = 20, char separator = '-')
```

**3. Function Overloading** - untuk statistik berbagai tipe
```cpp
float hitungRataRata(int nilai[], int size)
float hitungRataRata(float nilai[], int size)
```

**4. Recursive Functions** - untuk hitung total IPK
```cpp
float totalIPK(float ipk[], int n)  // Rekursif
```

**5. Static Variables** - untuk counter mahasiswa
```cpp
int generateNIM()  // Gunakan static untuk auto-increment NIM
```

---

### **Template Program:**

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// ===== PROTOTYPES =====
// TODO: Tulis semua prototype di sini

// Pass by reference untuk input
void inputMahasiswa(string &nama, int &umur, float &ipk);

// Default parameters untuk display
void tampilkanHeader(string judul = "Data Mahasiswa", 
                     char karakter = '=', 
                     int panjang = 40);

// Overloading untuk rata-rata
float hitungRataRata(int nilai[], int size);
float hitungRataRata(float nilai[], int size);

// Recursive untuk total
float totalIPK(float ipk[], int n);

// Static untuk generate NIM
int generateNIM();

// ===== MAIN =====
int main() {
    // TODO: Implementasi program
    
    return 0;
}

// ===== IMPLEMENTATIONS =====
// TODO: Tulis implementasi semua fungsi
```

---

### **Expected Output:**

```
========================================
      SISTEM DATA MAHASISWA
========================================

=== Input Mahasiswa 1 ===
Nama: Budi Santoso
Umur: 20
IPK: 3.75
NIM Generated: 2024001

=== Input Mahasiswa 2 ===
Nama: Ani Wijaya
Umur: 19
IPK: 3.85
NIM Generated: 2024002

========================================
         STATISTIK
========================================
Total Mahasiswa: 2
Rata-rata IPK: 3.80
Total IPK (Rekursif): 7.60
========================================
```

---

### **Hints:**

**1. Pass by Reference:**
- Gunakan untuk fungsi `inputMahasiswa()` agar bisa mengisi 3 variabel sekaligus

**2. Default Parameters:**
- Gunakan untuk fungsi `tampilkanHeader()` agar fleksibel
- User bisa panggil dengan/tanpa parameter

**3. Overloading:**
- Buat 2 versi `hitungRataRata()`: satu untuk `int[]`, satu untuk `float[]`

**4. Recursive:**
- Base case: jika `n == 0`, return 0
- Recursive case: `ipk[n-1] + totalIPK(ipk, n-1)`

**5. Static:**
- Dalam `generateNIM()`, gunakan `static int nim = 2024000;`
- Return `++nim` untuk auto-increment

---

### **Grading Criteria:**

```
✅ Pass by Reference digunakan dengan benar (20%)
✅ Default Parameters digunakan dengan benar (20%)
✅ Function Overloading digunakan dengan benar (20%)
✅ Recursive Functions digunakan dengan benar (20%)
✅ Static Variables digunakan dengan benar (20%)

Bonus:
✅ Program berjalan tanpa error (+5%)
✅ Output sesuai expected (+5%)
✅ Code rapi dan terdokumentasi (+5%)
```

---

---

# RANGKUMAN & Q&A
## Summary 5 Konsep Fungsi Lanjutan

---

### **Rangkuman 5 Konsep:**

| Konsep | Syntax | Kapan Pakai |
|--------|--------|-------------|
| **Pass by Reference** | `void f(int &x)` | Ubah variabel asli, return multiple values |
| **Default Parameters** | `void f(int x = 10)` | Parameter opsional, nilai default reasonable |
| **Function Overloading** | Nama sama, signature beda | Operasi sama, tipe berbeda |
| **Recursive Functions** | Fungsi panggil dirinya sendiri | Masalah rekursif alami (tree, factorial) |
| **Static Variables** | `static int x = 0;` | Persistent state antar pemanggilan |

---

### **Decision Tree: Kapan Pakai Apa?**

```
Perlu ubah variabel asli?
├─ YA → Pass by Reference
└─ TIDAK
    │
    Perlu parameter opsional?
    ├─ YA → Default Parameters
    └─ TIDAK
        │
        Operasi sama, tipe berbeda?
        ├─ YA → Function Overloading
        └─ TIDAK
            │
            Masalah rekursif?
            ├─ YA → Recursive Functions
            └─ TIDAK
                │
                Perlu simpan state?
                ├─ YA → Static Variables
                └─ TIDAK → Fungsi biasa
```

---

### **Poin-Poin Kunci:**

**Pass by Reference:**
- Kirim alamat, ubah asli
- Gunakan `&` di parameter
- Tidak ada `&` di pemanggilan

**Default Parameters:**
- Harus di akhir
- Default value konstanta
- Hanya di prototype (jika ada)

**Function Overloading:**
- Signature berbeda (jumlah/tipe/urutan)
- Bukan return type
- Hati-hati ambiguous

**Recursive Functions:**
- Wajib ada base case
- Menuju base case
- Alternatif iteratif untuk performance

**Static Variables:**
- Init sekali, persistent selamanya
- Scope tetap lokal
- Thread safety warning

---

### **Kombinasi Konsep:**

```cpp
// Bisa dikombinasi!

// Pass by reference + default parameters
void update(int &value, int increment = 1) {
    value += increment;
}

// Overloading + default parameters
void print(int x, int width = 10) { }
void print(float x, int width = 10, int precision = 2) { }

// Recursive + static (memoization)
int fibonacci(int n) {
    static int cache[100] = {0};
    if (n <= 1) return n;
    if (cache[n] != 0) return cache[n];
    cache[n] = fibonacci(n-1) + fibonacci(n-2);
    return cache[n];
}
```

---

### **Common Mistakes Recap:**

**❌ Pass by Reference:**
- Lupa `&` di parameter
- Pakai `&` di pemanggilan
- Return reference ke variabel lokal

**❌ Default Parameters:**
- Default di tengah
- Duplikat di definisi
- Default bukan konstanta

**❌ Function Overloading:**
- Hanya return type berbeda
- Ambiguous calls
- Kombinasi dengan default yang bermasalah

**❌ Recursive Functions:**
- Lupa base case
- Tidak menuju base case
- Infinite recursion

**❌ Static Variables:**
- Lupa persistent (tidak reset otomatis)
- Thread safety diabaikan
- Salah gunakan untuk shared data

---

### **Best Practices Summary:**

```
✅ Dokumentasikan parameter reference
✅ Gunakan const & untuk input besar yang tidak diubah
✅ Default parameters maksimal 3-4
✅ Overload hanya untuk tipe/logic berbeda
✅ Selalu ada base case di rekursi
✅ Pertimbangkan iteratif untuk performance
✅ Static untuk persistent state, bukan shared global
✅ Test semua edge cases
```

---

### **Materi Selanjutnya (Preview):**

**Pekan 11:**
- Array & Pointer (Advanced)
- Dynamic Memory Allocation
- Pointer to Functions

**Pekan 12:**
- Struct & Typedef
- Nested Structures
- Array of Structures

**Pekan 13:**
- File I/O
- Reading & Writing Files
- Error Handling

---

### **Resources:**

**Dokumentasi:**
- cppreference.com - C++ reference
- cplusplus.com - Tutorials & reference
- learncpp.com - Comprehensive tutorials

**Practice:**
- hackerrank.com - Coding challenges
- leetcode.com - Algorithm problems
- codeforces.com - Competitive programming

**Books:**
- "C++ Primer" by Lippman
- "Effective C++" by Scott Meyers

---

### **Q&A**

**Pertanyaan?**

Silakan bertanya tentang:
- Pass by Reference
- Default Parameters
- Function Overloading
- Recursive Functions
- Static Variables
- Praktikum
- Materi Pekan 9 & 10

---

### **Terima Kasih!**

```cpp
void goodbye() {
    static int semester = 1;
    
    cout << "Terima kasih telah belajar Fungsi Lanjutan!" << endl;
    cout << "Semester " << semester << " - Pekan 10" << endl;
    cout << "Keep coding! 💻" << endl;
    
    semester++;  // Untuk semester depan 😊
}

goodbye();
```

---

**Selamat Belajar & Praktik!** 🚀

**Remember:**
> "The best way to learn programming is by programming!"

---

**Contact:**
- Email: [email dosen]
- Office Hours: [jadwal]
- Forum: [link jika ada]

---
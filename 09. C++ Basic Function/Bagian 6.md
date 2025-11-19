# BAGIAN 6: FUNCTION PROTOTYPE

## Pengenalan Pemrograman - Pekan 9

---

---

# MASALAH: FUNCTION DECLARATION ORDER

## Permasalahan dalam C++:

> **Di C++, sebuah fungsi HARUS dideklarasikan atau didefinisikan SEBELUM fungsi tersebut dipanggil. Jika tidak, compiler akan menghasilkan error.**

---

## Contoh Masalah:

```cpp
#include <iostream>
using namespace std;

int main() {
    int hasil = tambah(3, 5);  // ❌ ERROR!
    cout << "Hasil: " << hasil << endl;
    return 0;
}

// Fungsi didefinisikan SETELAH main()
int tambah(int a, int b) {
    return a + b;
}
```

---

## Error yang Muncul:

```
error: 'tambah' was not declared in this scope
     int hasil = tambah(3, 5);
                 ^~~~~~
```

---

## Mengapa Error?

### **Cara Kerja Compiler:**

```
Compiler membaca kode dari ATAS ke BAWAH:

Baris 1-4: OK
Baris 5: int hasil = tambah(3, 5);
         ↑
         Compiler: "Apa itu 'tambah'?"
         Compiler: "Saya tidak tahu fungsi 'tambah'"
         Compiler: ERROR!

Baris 9: int tambah(int a, int b) { ... }
         ↑
         Sudah terlambat! Error sudah terjadi.
```

---

## Analogi:

### **Bayangkan Anda Baca Buku:**

```
Halaman 5: "Lalu dia bertemu dengan Budi"
           ↑
           Siapa Budi? Belum pernah disebutkan!
           Pembaca bingung!

Halaman 10: "Budi adalah seorang guru"
            ↑
            Oh, ternyata ada penjelasannya...
            Tapi sudah terlambat!
```

**Masalah yang sama terjadi dengan compiler!**

---

## Solusi Tradisional: Pindahkan Fungsi ke Atas

```cpp
#include <iostream>
using namespace std;

// Fungsi didefinisikan SEBELUM main()
int tambah(int a, int b) {
    return a + b;
}

int main() {
    int hasil = tambah(3, 5);  // ✅ OK! Sudah tahu 'tambah'
    cout << "Hasil: " << hasil << endl;
    return 0;
}
```

**Ini berfungsi! Tapi...**

---

## Masalah dengan Solusi Tradisional:

### **❌ Masalah 1: main() Tidak di Atas**
- Biasanya programmer ingin `main()` di atas (entry point)
- Lebih mudah dibaca jika `main()` ada di awal
- Langsung terlihat alur program utama

### **❌ Masalah 2: Sulit Jika Banyak Fungsi**
```cpp
// Fungsi A memanggil fungsi B
// Fungsi B memanggil fungsi A
// Bagaimana urutannya? Bingung!
```

### **❌ Masalah 3: Tidak Terorganisir**
- Helper functions campur dengan main logic
- Sulit menemukan fungsi utama
- Kode tidak rapi

---

## Solusi yang Lebih Baik: FUNCTION PROTOTYPE! ✨

---

---

# APA ITU FUNCTION PROTOTYPE?

## Definisi:

> **Function Prototype (deklarasi fungsi) adalah pernyataan yang memberitahu compiler tentang keberadaan sebuah fungsi TANPA memberikan implementasi lengkapnya.**

---

## Fungsi Prototype:

### **Prototype Memberi Tahu Compiler:**
1. **Nama fungsi** - fungsi apa yang ada
2. **Return type** - tipe data yang dikembalikan
3. **Parameter** - jumlah dan tipe parameter

### **Prototype TIDAK Memberi:**
- **Body fungsi** (implementasi)
- **Kode di dalam fungsi**

---

## Analogi:

### **Prototype = Daftar Isi Buku**

```
┌──────────────────────────────────┐
│      DAFTAR ISI                  │
│                                  │
│  Bab 1: Pengenalan ........ 10   │ ← Prototype
│  Bab 2: Konsep Dasar ...... 25   │ ← Prototype
│  Bab 3: Implementasi ...... 50   │ ← Prototype
│                                  │
│  Compiler tahu apa saja yang     │
│  ada di dalam buku, meski        │
│  belum baca isinya!              │
└──────────────────────────────────┘

Isi lengkap Bab 1 ada di halaman 10
↑
Ini seperti DEFINISI fungsi (implementasi lengkap)
```

---

### **Prototype = Kartu Nama**

```
┌─────────────────────────────┐
│  KARTU NAMA                 │
│                             │
│  Nama  : Dr. John Smith     │ ← Kita tahu siapa dia
│  Jabatan: Dokter            │ ← Kita tahu profesinya
│  Telp  : 0812-3456-7890     │ ← Kita tahu cara kontaknya
│                             │
│  Tapi kita belum tahu       │
│  detail pekerjaannya!       │
└─────────────────────────────┘
```

---

## Format Function Prototype:

```cpp
return_type nama_fungsi(parameter_types);
                                       ↑
                                 titik koma!
```

---

## Contoh Prototype:

```cpp
// Prototype (deklarasi) - hanya signature + titik koma
int tambah(int a, int b);
float hitungRataRata(float x, float y, float z);
void tampilkanPesan();
bool cekGenap(int angka);
```

**Perhatikan:**
- ✅ Ada return type
- ✅ Ada nama fungsi
- ✅ Ada parameter (dengan tipe data)
- ✅ Diakhiri dengan **titik koma** `;`
- ❌ **TIDAK** ada body `{ ... }`

---

## Prototype vs Definisi:

### **PROTOTYPE (Deklarasi):**
```cpp
int tambah(int a, int b);  // Hanya signature
```
- Di awal file (sebelum main)
- Memberitahu compiler tentang fungsi
- Diakhiri titik koma

---

### **DEFINISI (Implementasi):**
```cpp
int tambah(int a, int b) {  // Signature + body
    return a + b;
}
```
- Bisa di mana saja (biasanya setelah main)
- Implementasi lengkap fungsi
- Ada body dengan kurung kurawal

---

### 💡 **Cara Mudah Mengingatnya:**

> **PROTOTYPE = JANJI**  
> "Saya janji ada fungsi ini!"
> 
> **DEFINISI = BUKTI**  
> "Ini implementasi/bukti dari janji saya!"

---

---

# SOLUSI DENGAN FUNCTION PROTOTYPE

## Program TANPA Prototype (Error):

```cpp
#include <iostream>
using namespace std;

int main() {
    int hasil = tambah(3, 5);  // ❌ ERROR! 'tambah' not declared
    cout << "Hasil: " << hasil << endl;
    return 0;
}

int tambah(int a, int b) {
    return a + b;
}
```

**Error:** fungsi `tambah` belum dikenal saat dipanggil di main()

---

## Program DENGAN Prototype (Benar):

```cpp
#include <iostream>
using namespace std;

// PROTOTYPE (Deklarasi) - di awal
int tambah(int a, int b);

int main() {
    int hasil = tambah(3, 5);  // ✅ OK! Compiler sudah tahu 'tambah'
    cout << "Hasil: " << hasil << endl;
    return 0;
}

// DEFINISI (Implementasi) - di akhir
int tambah(int a, int b) {
    return a + b;
}
```

**Berhasil!** Compiler sudah tahu fungsi `tambah` dari prototype.

---

## Alur Kerja dengan Prototype:

```
STEP 1: Compiler baca prototype
┌─────────────────────────────────┐
│ int tambah(int a, int b);       │
│                                 │
│ Compiler: "OK, saya catat!"     │
│ - Ada fungsi 'tambah'           │
│ - Return type: int              │
│ - Parameter: 2 int              │
└─────────────────────────────────┘

STEP 2: Compiler baca main()
┌─────────────────────────────────┐
│ int hasil = tambah(3, 5);       │
│                                 │
│ Compiler: "Oh, 'tambah'?"       │
│ Compiler: (cek catatan)         │
│ Compiler: "Ada! Sudah dicatat!" │
│ Compiler:  OK!                  │
└─────────────────────────────────┘

STEP 3: Compiler baca definisi
┌─────────────────────────────────┐
│ int tambah(int a, int b) {      │
│     return a + b;               │
│ }                               │
│                                 │
│ Compiler: "Ini implementasinya!"│
│ Compiler: Sesuai prototype!     │
└─────────────────────────────────┘
```

---

## Visualisasi: Before vs After

### **TANPA Prototype:**
```
   [Header]
      ↓
   [main()]  ──❌──> memanggil tambah() → ERROR!
      ↓
   [tambah()] ← Sudah terlambat!
```

### **DENGAN Prototype:**
```
   [Header]
      ↓
   [Prototype tambah]  ← Compiler tahu dari sini!
      ↓
   [main()]  ──✅──> memanggil tambah() → OK!
      ↓
   [Definisi tambah()] ← Implementasi lengkap
```

---

### 📌 **Kesimpulan:**
> Prototype membuat compiler **tahu** tentang fungsi **lebih awal**, sehingga fungsi dapat dipanggil meskipun **implementasinya belum ditulis**.

---

---

# SYNTAX DAN ATURAN PROTOTYPE

## Format Lengkap Prototype:

```cpp
return_type nama_fungsi(tipe_param1 nama_param1, tipe_param2 nama_param2, ...);
```

---

## ⚠️ ATURAN 1: Prototype Harus Sesuai Definisi

### **Signature Prototype HARUS SAMA dengan Signature Definisi:**

```cpp
// ✅ BENAR: Prototype dan definisi sesuai
// Prototype:
int tambah(int a, int b);

// Definisi:
int tambah(int a, int b) {
    return a + b;
}
```

---

```cpp
// ❌ SALAH: Return type berbeda
// Prototype:
float tambah(int a, int b);

// Definisi:
int tambah(int a, int b) {  // ERROR! Return type tidak sesuai
    return a + b;
}
```

---

```cpp
// ❌ SALAH: Jumlah parameter berbeda
// Prototype:
int tambah(int a, int b);

// Definisi:
int tambah(int a, int b, int c) {  // ERROR! Jumlah param tidak sesuai
    return a + b + c;
}
```

---

```cpp
// ❌ SALAH: Tipe parameter berbeda
// Prototype:
int tambah(int a, int b);

// Definisi:
int tambah(float a, float b) {  // ERROR! Tipe param tidak sesuai
    return a + b;
}
```

---

## ⚠️ ATURAN 2: Nama Parameter Opsional di Prototype

### **Di Prototype, nama parameter boleh tidak ditulis (hanya tipe):**

```cpp
// ✅ CARA 1: Dengan nama parameter (DIREKOMENDASIKAN)
int tambah(int a, int b);

// ✅ CARA 2: Tanpa nama parameter (HANYA TIPE)
int tambah(int, int);

// Kedua cara VALID dan menghasilkan hasil yang sama
```

---

### **Definisi TETAP harus ada nama parameter:**

```cpp
// Prototype bisa tanpa nama
int tambah(int, int);

// Tapi definisi HARUS ada nama
int tambah(int a, int b) {  // a dan b harus ada nama!
    return a + b;
}
```

---

### **💡 Rekomendasi: Gunakan Nama Parameter**

```cpp
// ❌ KURANG BAIK: Sulit dipahami
float hitungLuas(float, float);

// ✅ LEBIH BAIK: Jelas apa maksud parameternya
float hitungLuas(float panjang, float lebar);
```

**Alasan:**
- Lebih **mudah dipahami**
- Sebagai **dokumentasi**
- Membantu programmer lain (dan diri sendiri nanti)

---

## ⚠️ ATURAN 3: Prototype Sebelum Penggunaan

### **Prototype harus ditulis SEBELUM fungsi dipanggil:**

```cpp
// ✅ BENAR: Prototype sebelum main()
int tambah(int a, int b);

int main() {
    int hasil = tambah(5, 3);  // OK!
    return 0;
}

int tambah(int a, int b) {
    return a + b;
}
```

---

```cpp
// ❌ SALAH: Prototype setelah main()
int main() {
    int hasil = tambah(5, 3);  // ERROR! Belum tahu 'tambah'
    return 0;
}

int tambah(int a, int b);  // Terlambat!

int tambah(int a, int b) {
    return a + b;
}
```

---

## ⚠️ ATURAN 4: Satu Prototype per Fungsi

```cpp
// ✅ BENAR: Satu prototype untuk satu fungsi
int tambah(int a, int b);
int kurang(int a, int b);
int kali(int a, int b);

int main() {
    // ...
}

int tambah(int a, int b) { return a + b; }
int kurang(int a, int b) { return a - b; }
int kali(int a, int b) { return a * b; }
```

---

```cpp
// ❌ SALAH: Duplikat prototype (tidak perlu)
int tambah(int a, int b);
int tambah(int a, int b);  // Duplikat! Tidak perlu

int main() {
    // ...
}
```

---

## ⚠️ ATURAN 5: Prototype Diakhiri Titik Koma

```cpp
// ✅ BENAR: Ada titik koma
int tambah(int a, int b);

// ❌ SALAH: Tidak ada titik koma
int tambah(int a, int b)  // ERROR! Butuh titik koma
```

---

## Tabel: Prototype vs Definisi

| Aspek | Prototype | Definisi |
|-------|-----------|----------|
| **Lokasi** | Sebelum main() | Biasanya setelah main() |
| **Tujuan** | Deklarasi | Implementasi |
| **Body** | ❌ Tidak ada | ✅ Ada `{ ... }` |
| **Titik koma** | ✅ Ya `;` | ❌ Tidak (ada body) |
| **Nama parameter** | Opsional | Wajib |
| **Wajib sesuai** | ✅ Ya, harus sama | ✅ Ya, harus sama dengan prototype |

---

### 📝 **Checklist Prototype yang Benar:**

```
✅ Return type sesuai dengan definisi
✅ Nama fungsi sesuai dengan definisi
✅ Jumlah parameter sesuai dengan definisi
✅ Tipe parameter sesuai dengan definisi
✅ Diakhiri dengan titik koma (;)
✅ Ditulis sebelum fungsi dipanggil
✅ (Opsional tapi direkomendasikan) Ada nama parameter
```

---

---

# CONTOH PROGRAM LENGKAP DENGAN PROTOTYPE

## Program: Kalkulator Sederhana

```cpp
#include <iostream>
using namespace std;

// ========================================
// BAGIAN 1: FUNCTION PROTOTYPES
// ========================================
int tambah(int a, int b);
int kurang(int a, int b);
int kali(int a, int b);
float bagi(int a, int b);
void tampilkanMenu();
void tampilkanHasil(int hasil);

// ========================================
// BAGIAN 2: FUNGSI MAIN
// ========================================
int main() {
    int pilihan, angka1, angka2;
    
    tampilkanMenu();
    
    cout << "Pilih operasi (1-4): ";
    cin >> pilihan;
    
    cout << "Masukkan angka pertama: ";
    cin >> angka1;
    cout << "Masukkan angka kedua: ";
    cin >> angka2;
    
    switch(pilihan) {
        case 1:
            tampilkanHasil(tambah(angka1, angka2));
            break;
        case 2:
            tampilkanHasil(kurang(angka1, angka2));
            break;
        case 3:
            tampilkanHasil(kali(angka1, angka2));
            break;
        case 4:
            cout << "Hasil: " << bagi(angka1, angka2) << endl;
            break;
        default:
            cout << "Pilihan tidak valid!" << endl;
    }
    
    return 0;
}

// ========================================
// BAGIAN 3: FUNCTION DEFINITIONS
// ========================================

// Fungsi penjumlahan
int tambah(int a, int b) {
    return a + b;
}

// Fungsi pengurangan
int kurang(int a, int b) {
    return a - b;
}

// Fungsi perkalian
int kali(int a, int b) {
    return a * b;
}

// Fungsi pembagian
float bagi(int a, int b) {
    if (b != 0) {
        return (float)a / b;
    } else {
        cout << "Error: Pembagian dengan nol!" << endl;
        return 0;
    }
}

// Fungsi menampilkan menu
void tampilkanMenu() {
    cout << "===== KALKULATOR SEDERHANA =====" << endl;
    cout << "1. Penjumlahan" << endl;
    cout << "2. Pengurangan" << endl;
    cout << "3. Perkalian" << endl;
    cout << "4. Pembagian" << endl;
    cout << "================================" << endl;
}

// Fungsi menampilkan hasil
void tampilkanHasil(int hasil) {
    cout << "Hasil: " << hasil << endl;
}
```

---

## Struktur Program dengan Prototype:

```
┌─────────────────────────────────────┐
│  #include dan namespace             │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│  BAGIAN 1: PROTOTYPES               │
│  - Semua fungsi dideklarasikan      │
│  - Compiler tahu apa saja yang ada  │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│  BAGIAN 2: MAIN()                   │
│  - Program utama                    │
│  - Mudah dibaca karena di atas      │
│  - Dapat memanggil semua fungsi     │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│  BAGIAN 3: DEFINITIONS              │
│  - Implementasi semua fungsi        │
│  - Detail kode di sini              │
└─────────────────────────────────────┘
```

---

## Keuntungan Struktur Ini:

### **1. Main() di Atas**
- Programmer langsung lihat alur utama
- Entry point jelas
- Mudah dipahami flow program

### **2. Terorganisir**
- Prototype di bagian atas (daftar isi)
- Main di tengah (program utama)
- Definisi di bawah (detail implementasi)

### **3. Mudah Di-maintain**
- Jika ingin tahu fungsi apa saja → lihat prototype
- Jika ingin tahu alur utama → lihat main
- Jika ingin tahu detail → lihat definisi

### **4. Scalable**
- Mudah menambah fungsi baru
- Cukup tambah prototype dan definisi
- Main() tidak berubah

---

## Contoh Output Program:

```
===== KALKULATOR SEDERHANA =====
1. Penjumlahan
2. Pengurangan
3. Perkalian
4. Pembagian
================================
Pilih operasi (1-4): 1
Masukkan angka pertama: 15
Masukkan angka kedua: 7
Hasil: 22
```

---

---

# PROTOTYPE vs DEFINISI: PERBANDINGAN DETAIL

## Tabel Perbandingan Lengkap:

| No | Aspek | Prototype | Definisi |
|----|-------|-----------|----------|
| 1 | **Lokasi** | Di awal file, sebelum main() | Setelah main() atau sebelum main() |
| 2 | **Tujuan** | Memberitahu compiler tentang fungsi | Mengimplementasikan fungsi |
| 3 | **Isi** | Hanya header/signature | Header + body lengkap |
| 4 | **Body { }** | ❌ Tidak ada | ✅ Ada |
| 5 | **Titik koma** | ✅ Wajib `;` | ❌ Tidak ada (diganti body) |
| 6 | **Nama parameter** | Opsional (bisa hanya tipe) | Wajib |
| 7 | **Jumlah** | Satu per fungsi | Satu per fungsi |
| 8 | **Bisa diubah?** | Tidak boleh, harus sesuai definisi | Tidak boleh, harus sesuai prototype |
| 9 | **Implementasi** | ❌ Tidak ada logika | ✅ Ada logika lengkap |
| 10 | **Kapan dipakai** | Selalu, jika fungsi setelah main | Wajib ada |

---

## Visualisasi Side-by-Side:

```cpp
// ========== PROTOTYPE ==========
int tambah(int a, int b);
│   │      │         │     │
│   │      │         │     └─ Titik koma (WAJIB)
│   │      │         └─────── Parameter 2
│   │      └───────────────── Parameter 1
│   └──────────────────────── Nama fungsi
└──────────────────────────── Return type

// Tidak ada body!
// Hanya deklarasi!


// ========== DEFINISI ==========
int tambah(int a, int b) {
│   │      │         │    │
│   │      │         │    └─ Buka body (TIDAK ADA titik koma)
│   │      │         └────── Parameter 2 (nama WAJIB)
│   │      └──────────────── Parameter 1 (nama WAJIB)
│   └─────────────────────── Nama fungsi (harus SAMA)
└─────────────────────────── Return type (harus SAMA)

    return a + b;  ← Body/implementasi lengkap
}  ← Tutup body
```

---

## Contoh: Berbagai Kombinasi

### **Contoh 1: Prototype dengan Nama Parameter**
```cpp
// Prototype (dengan nama)
int tambah(int angka1, int angka2);

// Definisi (nama bisa berbeda, tapi tidak direkomendasikan)
int tambah(int a, int b) {
    return a + b;
}
```
**Status:** ✅ Valid, tapi nama berbeda membingungkan

---

### **Contoh 2: Prototype Tanpa Nama Parameter**
```cpp
// Prototype (tanpa nama)
int tambah(int, int);

// Definisi (harus ada nama)
int tambah(int a, int b) {
    return a + b;
}
```
**Status:** ✅ Valid, tapi kurang deskriptif

---

### **Contoh 3: Prototype dengan Nama, Definisi dengan Nama Sama (TERBAIK)**
```cpp
// Prototype
int tambah(int a, int b);

// Definisi
int tambah(int a, int b) {
    return a + b;
}
```
**Status:** ✅ Valid dan DIREKOMENDASIKAN

---

## Kesalahan yang Sering Terjadi:

### **❌ Error 1: Prototype dengan Body**
```cpp
// SALAH! Prototype tidak boleh ada body
int tambah(int a, int b) {  // Error! Ada { tapi ini prototype
    return a + b;
};  // Error! Ada body di prototype
```

---

### **❌ Error 2: Definisi Tanpa Body**
```cpp
// Prototype
int tambah(int a, int b);

// SALAH! Definisi harus ada body
int tambah(int a, int b);  // Error! Ini prototype lagi, bukan definisi
```

---

### **❌ Error 3: Tidak Sesuai**
```cpp
// Prototype
int tambah(int a, int b);

// SALAH! Return type berbeda
float tambah(int a, int b) {  // Error! float ≠ int
    return a + b;
}
```

---

### 💡 **Tips Mengingat:**

> **PROTOTYPE = MENU RESTORAN**  
> Daftar makanan yang tersedia
> 
> **DEFINISI = RESEP LENGKAP**  
> Cara membuat makanannya

---

---

# KAPAN MENGGUNAKAN FUNCTION PROTOTYPE?

## Best Practices:

### **✅ GUNAKAN Prototype Ketika:**

#### **1. main() Ingin di Atas**
```cpp
// ✅ BAIK: main() di atas, mudah dibaca
int tambah(int a, int b);  // Prototype

int main() {
    // Program utama di sini
    cout << tambah(5, 3);
    return 0;
}

int tambah(int a, int b) {
    return a + b;
}
```

---

#### **2. Banyak Fungsi Helper**
```cpp
// ✅ BAIK: Semua helper di-deklarasikan dulu
void fungsiA();
void fungsiB();
void fungsiC();
void fungsiD();
// ... dan seterusnya

int main() {
    // ...
}

// Definisi semua helper di bawah
```

---

#### **3. Fungsi Saling Memanggil**
```cpp
// Prototype kedua fungsi dulu
void fungsiA();
void fungsiB();

int main() {
    fungsiA();
    return 0;
}

void fungsiA() {
    cout << "Fungsi A" << endl;
    fungsiB();  // A memanggil B
}

void fungsiB() {
    cout << "Fungsi B" << endl;
    // B bisa juga memanggil A jika perlu
}
```

**Tanpa prototype:** Salah satu pasti error!

---

#### **4. Program Besar/Profesional**
```cpp
// ✅ Standard struktur program profesional:
// - Semua prototype di atas
// - main() di tengah
// - Semua definisi di bawah

// Prototype section
void init();
void process();
void display();
void cleanup();

int main() {
    init();
    process();
    display();
    cleanup();
    return 0;
}

// Implementation section
void init() { /* ... */ }
void process() { /* ... */ }
void display() { /* ... */ }
void cleanup() { /* ... */ }
```

---

### **❓ OPSIONAL (Tidak Wajib) Ketika:**

#### **1. Fungsi Sederhana, Sedikit**
```cpp
// Jika hanya 1-2 fungsi sederhana, boleh langsung define
#include <iostream>
using namespace std;

int tambah(int a, int b) {
    return a + b;
}

int main() {
    cout << tambah(5, 3);
    return 0;
}
```

---

#### **2. Fungsi Sudah di Atas main()**
```cpp
// Jika semua fungsi sudah di atas, tidak perlu prototype
void sapaNama(string nama) {
    cout << "Halo, " << nama << endl;
}

int main() {
    sapaNama("Budi");  // Sudah tahu fungsi sapaNama
    return 0;
}
```

---

### **❌ TIDAK PERLU Prototype Ketika:**

#### **1. Menggunakan Library Function**
```cpp
// Fungsi dari <cmath>, <string>, dll sudah ada prototypenya
#include <cmath>

int main() {
    double hasil = sqrt(25);  // sqrt() dari cmath
    // Tidak perlu tulis: double sqrt(double);
}
```

---

#### **2. Method dalam Class** (dipelajari nanti)
```cpp
// Method di class tidak perlu prototype terpisah
class Kalkulator {
public:
    int tambah(int a, int b) {  // Langsung definisi
        return a + b;
    }
};
```

---

## Decision Tree: Pakai Prototype atau Tidak?

```
Apakah program kecil (<5 fungsi)?
│
├─ Ya → Apakah main() ingin di atas?
│       │
│       ├─ Ya → ✅ GUNAKAN prototype
│       │
│       └─ Tidak → ❓ OPSIONAL
│
└─ Tidak (program besar) → ✅ SELALU GUNAKAN prototype
```

---

## Rekomendasi Umum:

### **📌 Untuk Pemula:**
> **SELALU gunakan prototype** untuk membiasakan diri dengan struktur program yang baik.

### **📌 Untuk Course Ini:**
> **GUNAKAN prototype** untuk semua program dengan lebih dari 2 fungsi.

### **📌 Untuk Program Profesional:**
> **WAJIB gunakan prototype** - ini adalah standard industry!

---

---

# CONTOH: BEFORE & AFTER PROTOTYPE

## Program TANPA Prototype (Kurang Rapi):

```cpp
#include <iostream>
using namespace std;

// Semua fungsi harus di atas main
int tambah(int a, int b) {
    return a + b;
}

int kurang(int a, int b) {
    return a - b;
}

int kali(int a, int b) {
    return a * b;
}

float bagi(int a, int b) {
    if (b != 0)
        return (float)a / b;
    return 0;
}

void tampilkanMenu() {
    cout << "=== KALKULATOR ===" << endl;
    cout << "1. Tambah" << endl;
    cout << "2. Kurang" << endl;
    cout << "3. Kali" << endl;
    cout << "4. Bagi" << endl;
}

// main() di paling bawah (susah dicari!)
int main() {
    tampilkanMenu();
    int pilihan, a, b;
    cin >> pilihan >> a >> b;
    
    switch(pilihan) {
        case 1: cout << tambah(a, b); break;
        case 2: cout << kurang(a, b); break;
        case 3: cout << kali(a, b); break;
        case 4: cout << bagi(a, b); break;
    }
    
    return 0;
}
```

**Masalah:**
- ❌ main() tersembunyi di bawah
- ❌ Sulit menemukan program utama
- ❌ Detail implementasi menghalangi alur utama

---

## Program DENGAN Prototype (Rapi dan Terstruktur):

```cpp
#include <iostream>
using namespace std;

// ====================================
// FUNCTION PROTOTYPES (Daftar fungsi)
// ====================================
int tambah(int a, int b);
int kurang(int a, int b);
int kali(int a, int b);
float bagi(int a, int b);
void tampilkanMenu();

// ====================================
// MAIN PROGRAM (Program utama)
// ====================================
int main() {
    tampilkanMenu();
    int pilihan, a, b;
    cin >> pilihan >> a >> b;
    
    switch(pilihan) {
        case 1: cout << tambah(a, b); break;
        case 2: cout << kurang(a, b); break;
        case 3: cout << kali(a, b); break;
        case 4: cout << bagi(a, b); break;
    }
    
    return 0;
}

// ====================================
// FUNCTION IMPLEMENTATIONS (Detail)
// ====================================
int tambah(int a, int b) {
    return a + b;
}

int kurang(int a, int b) {
    return a - b;
}

int kali(int a, int b) {
    return a * b;
}

float bagi(int a, int b) {
    if (b != 0)
        return (float)a / b;
    return 0;
}

void tampilkanMenu() {
    cout << "=== KALKULATOR ===" << endl;
    cout << "1. Tambah" << endl;
    cout << "2. Kurang" << endl;
    cout << "3. Kali" << endl;
    cout << "4. Bagi" << endl;
}
```

**Keuntungan:**
- ✅ main() langsung terlihat di atas
- ✅ Prototype sebagai "daftar isi"
- ✅ Implementasi detail di bawah
- ✅ Terorganisir dengan baik
- ✅ Mudah dibaca dan di-maintain

---

## Perbandingan Struktur:

### **TANPA Prototype:**
```
┌────────────────────┐
│  #include          │
├────────────────────┤
│  tambah() { ... }  │  ← Detail implementasi
│  kurang() { ... }  │  ← Detail implementasi
│  kali() { ... }    │  ← Detail implementasi
│  bagi() { ... }    │  ← Detail implementasi
│  menu() { ... }    │  ← Detail implementasi
├────────────────────┤
│  main() { ... }    │  ← Tersembunyi!
└────────────────────┘
```

### **DENGAN Prototype:**
```
┌────────────────────┐
│  #include          │
├────────────────────┤
│  Prototypes:       │  ← Daftar isi
│  - tambah()        │
│  - kurang()        │
│  - kali()          │
│  - bagi()          │
│  - menu()          │
├────────────────────┤
│  main() { ... }    │  ← Langsung terlihat!
├────────────────────┤
│  tambah() { ... }  │  ← Detail implementasi
│  kurang() { ... }  │
│  kali() { ... }    │
│  bagi() { ... }    │
│  menu() { ... }    │
└────────────────────┘
```

---

### 💡 **Analogi:**

> **Tanpa Prototype = Buku tanpa daftar isi**
> Harus baca semua untuk tahu apa saja yang ada
> 
> **Dengan Prototype = Buku dengan daftar isi**
> Langsung tahu apa saja yang ada, cari yang dibutuhkan

---

---

# RANGKUMAN BAGIAN 6

## Poin-Poin Penting:

### ✅ **Masalah:**
- Fungsi harus dideklarasikan/didefinisikan sebelum dipanggil
- Compiler membaca kode dari atas ke bawah
- Jika tidak tahu fungsi, akan error

### ✅ **Solusi: Function Prototype**
- Deklarasi fungsi tanpa implementasi
- Memberitahu compiler tentang fungsi
- Memungkinkan main() di atas

### ✅ **Format Prototype:**
```cpp
return_type nama_fungsi(parameter_types);
```
- Diakhiri titik koma `;`
- Tidak ada body `{ }`
- Nama parameter opsional (tapi direkomendasikan)

### ✅ **Prototype vs Definisi:**
- **Prototype:** Header + titik koma (deklarasi)
- **Definisi:** Header + body (implementasi)
- Keduanya harus SESUAI

### ✅ **Kapan Pakai Prototype:**
- Program dengan banyak fungsi
- main() ingin di atas
- Fungsi saling memanggil
- Program profesional/besar

### ✅ **Struktur Program dengan Prototype:**
1. Header & Prototype (daftar isi)
2. main() (program utama)
3. Definisi fungsi (detail implementasi)

---

## Template Program dengan Prototype:

```cpp
#include <iostream>
using namespace std;

// PROTOTYPES
void fungsi1();
int fungsi2(int x);
// ...

// MAIN
int main() {
    // Program utama
    return 0;
}

// DEFINITIONS
void fungsi1() {
    // Implementasi
}

int fungsi2(int x) {
    // Implementasi
}
```

---

## Transisi ke Materi Selanjutnya:

> Sekarang kita sudah memahami **semua konsep dasar fungsi**:
> - Anatomi fungsi
> - Jenis-jenis fungsi
> - Parameter & argument
> - Pass by value
> - Function prototype
> 
> Selanjutnya, kita akan **PRAKTIKUM** - membuat program nyata menggunakan semua konsep yang sudah dipelajari! 💻🚀

---

### 🤔 **Pertanyaan untuk Refleksi:**

1. Mengapa compiler error jika fungsi dipanggil sebelum dideklarasikan?
2. Apa perbedaan utama antara prototype dan definisi?
3. Kapan sebaiknya menggunakan function prototype?
4. Apa keuntungan meletakkan main() di atas?

---

**Pastikan Anda memahami function prototype sebelum melanjutkan ke praktikum!**

---
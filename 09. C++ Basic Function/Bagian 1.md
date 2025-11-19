# PEKAN 9 - FUNGSI DAN MODULARISASI DALAM C++
## Pengenalan Pemrograman

**Program Studi Teknik Informatika**  
**Fakultas Ilmu Komputer**  
**Universitas Muslim Indonesia**

---

**Pengampu:**
- Lutfi Budi Ilmawan
- Huzain Azis

**Semester Ganjil 2025/2026**

---

---

# AGENDA PEMBELAJARAN HARI INI

## Topik yang Akan Dipelajari:

1. **Review Singkat Materi Sebelumnya**
   - Struktur kontrol dan permasalahan kode repetitif

2. **Konsep Dasar Fungsi**
   - Mengapa kita membutuhkan fungsi?
   - Apa itu fungsi dan modularisasi?

3. **Anatomi Fungsi**
   - Struktur dan komponen fungsi
   - Cara mendeklarasikan dan mendefinisikan fungsi

4. **Jenis-Jenis Fungsi**
   - Fungsi dengan return value dan void
   - Fungsi dengan parameter dan tanpa parameter

5. **Parameter dan Argument**
   - Cara kerja parameter
   - Konsep pass by value

6. **Function Prototype**
   - Deklarasi fungsi
   - Kapan dan mengapa menggunakan prototype

7. **Praktikum**
   - Membuat fungsi matematika sederhana
   - Membuat fungsi konversi
   - Membuat kalkulator modular

---

**Durasi:** 150 menit (3 x 50 menit)

---

---

# CAPAIAN PEMBELAJARAN (LEARNING OUTCOMES)

## Setelah mengikuti perkuliahan ini, mahasiswa diharapkan mampu:

### 1. **Aspek Pemahaman (C2)**
- Menjelaskan konsep modularisasi dalam pemrograman
- Menjelaskan perbedaan antara fungsi dengan return value dan fungsi void
- Menjelaskan perbedaan antara parameter dan argument
- Menjelaskan kegunaan function prototype

### 2. **Aspek Penerapan (C3)**
- Mendeklarasikan dan mendefinisikan fungsi dengan benar
- Menggunakan parameter dan return value dengan tepat
- Menulis function prototype dengan sintaks yang benar
- Membuat program sederhana yang termodularisasi dengan baik

### 3. **Aspek Keterampilan**
- Mengimplementasikan fungsi matematika sederhana
- Mengimplementasikan fungsi konversi
- Membuat program kalkulator yang modular

---

**Fokus:** Kemampuan menulis kode yang lebih terstruktur, rapi, dan dapat digunakan kembali (reusable)

---

---

# REVIEW MATERI SEBELUMNYA

## Apa yang Sudah Kita Pelajari? (Pekan 1-8)

### **Struktur Kontrol yang Telah Dipelajari:**

✅ **Percabangan (Selection)**
- `if`, `if-else`, `nested if`
- `switch-case`

✅ **Perulangan (Loop)**
- `for loop`
- `while loop`
- `do-while loop`
- `nested loop`

---

## Permasalahan yang Sering Muncul:

### ❌ **Problem 1: Kode yang Repetitif**
```cpp
// Menghitung luas persegi panjang di 3 tempat berbeda
int luas1 = panjang1 * lebar1;
int luas2 = panjang2 * lebar2;
int luas3 = panjang3 * lebar3;
```

### ❌ **Problem 2: Kode yang Panjang dan Sulit Dibaca**
```cpp
int main() {
    // 200 baris kode dalam satu fungsi main!
    // Sangat sulit untuk di-maintain dan di-debug
}
```

### ❌ **Problem 3: Sulit Digunakan Kembali (Not Reusable)**
- Jika ingin menggunakan logika yang sama, harus copy-paste
- Jika ada bug, harus perbaiki di banyak tempat

---

> **Pertanyaan:** Bagaimana cara mengatasi masalah-masalah ini?

---

---

# PERMASALAHAN: KODE REPETITIF DAN TIDAK TERSTRUKTUR

## Contoh Kasus: Program Kalkulator Sederhana

### ❌ **Kode TANPA Fungsi (Tidak Efisien):**

```cpp
#include <iostream>
using namespace std;

int main() {
    int pilihan, a, b;
    
    cout << "=== KALKULATOR SEDERHANA ===" << endl;
    cout << "1. Penjumlahan" << endl;
    cout << "2. Pengurangan" << endl;
    cout << "3. Perkalian" << endl;
    cout << "4. Pembagian" << endl;
    cout << "Pilih operasi (1-4): ";
    cin >> pilihan;
    
    cout << "Masukkan angka pertama: ";
    cin >> a;
    cout << "Masukkan angka kedua: ";
    cin >> b;
    
    if (pilihan == 1) {
        int hasil = a + b;  // Logika penjumlahan
        cout << "Hasil: " << hasil << endl;
    } else if (pilihan == 2) {
        int hasil = a - b;  // Logika pengurangan
        cout << "Hasil: " << hasil << endl;
    } else if (pilihan == 3) {
        int hasil = a * b;  // Logika perkalian
        cout << "Hasil: " << hasil << endl;
    } else if (pilihan == 4) {
        if (b != 0) {
            float hasil = (float)a / b;  // Logika pembagian
            cout << "Hasil: " << hasil << endl;
        } else {
            cout << "Error: Tidak bisa dibagi nol!" << endl;
        }
    }
    
    // Jika ingin mengulangi operasi, harus tulis ulang semua kode di atas!
    
    return 0;
}
```

---

## Masalah dalam Kode di Atas:

1. **Kode sangat panjang** dalam satu fungsi main()
2. **Logika operasi tercampur** dengan input/output
3. **Sulit untuk digunakan kembali** (tidak reusable)
4. **Sulit untuk di-maintain** jika ada perubahan
5. **Tidak terstruktur dengan baik**

---

## Pertanyaan Refleksi:

> 🤔 **"Bagaimana jika kita ingin menambahkan operasi baru?"**
> 
> 🤔 **"Bagaimana jika kita ingin menggunakan operasi penjumlahan di tempat lain?"**
> 
> 🤔 **"Bagaimana cara membuat kode lebih rapi dan lebih mudah dipahami?"**

---

## Solusi: FUNGSI DAN MODULARISASI! ✨

*Kita akan mempelajari cara membuat kode yang lebih baik menggunakan fungsi.*

---

---

# TRANSISI KE MATERI INTI

## Dari Problem ke Solution

### **Masalah yang Telah Kita Identifikasi:**
- ❌ Kode repetitif (copy-paste)
- ❌ Kode panjang dan sulit dibaca
- ❌ Tidak reusable (tidak dapat digunakan kembali)
- ❌ Sulit di-maintain dan di-debug

---

### **Solusi yang Akan Kita Pelajari:**
- ✅ **FUNGSI** untuk menghindari repetisi
- ✅ **MODULARISASI** untuk struktur yang lebih baik
- ✅ **REUSABILITY** untuk efisiensi kode
- ✅ **MAINTAINABILITY** untuk kemudahan perbaikan

---

## Mari Kita Mulai Belajar Fungsi! 🚀

*Catatan: Pastikan Anda memahami konsep dasar sebelum melanjutkan. Jangan ragu untuk bertanya!*

---
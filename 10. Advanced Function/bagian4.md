# BAGIAN 4: FUNCTION OVERLOADING

## Pengenalan Pemrograman - Pekan 10

---

---

# FUNCTION OVERLOADING
## Konsep, Aturan & 3 Jenis

---

### **Definisi:**

> **Beberapa fungsi dengan NAMA SAMA tapi SIGNATURE BERBEDA**

**Signature = Nama + Jumlah Parameter + Tipe Parameter**

```cpp
int tambah(int a, int b)           // Signature: tambah(int, int)
float tambah(float a, float b)     // Signature: tambah(float, float)
string tambah(string a, string b)  // Signature: tambah(string, string)

// Satu nama, tiga versi berbeda!
```

**Keuntungan:**
- Lebih natural dan intuitif
- Satu nama untuk operasi yang sama
- Compiler otomatis pilih yang tepat

---

### **Aturan Overloading:**

**✅ BOLEH berbeda:**
- Jumlah parameter
- Tipe parameter
- Urutan tipe parameter

**❌ TIDAK BOLEH hanya berbeda:**
- Return type
- Nama parameter

```cpp
// ✅ VALID: Tipe berbeda
int tambah(int a, int b)
float tambah(float a, float b)

// ❌ INVALID: Hanya return type berbeda
int getValue()
float getValue()  // ERROR! Signature sama: getValue()

// ❌ INVALID: Hanya nama parameter berbeda
int tambah(int x, int y)
int tambah(int a, int b)  // ERROR! Signature sama: tambah(int, int)
```

---

### **JENIS 1: Berdasarkan JUMLAH Parameter**

```cpp
void print(int a) {
    cout << "Satu: " << a << endl;
}

void print(int a, int b) {
    cout << "Dua: " << a << ", " << b << endl;
}

void print(int a, int b, int c) {
    cout << "Tiga: " << a << ", " << b << ", " << c << endl;
}

// Pemanggilan
print(10);           // Panggil versi 1 parameter
print(10, 20);       // Panggil versi 2 parameter
print(10, 20, 30);   // Panggil versi 3 parameter
```

**Compiler otomatis pilih berdasarkan jumlah argument!**

---

### **JENIS 2: Berdasarkan TIPE Parameter**

```cpp
int tambah(int a, int b) {
    cout << "Int: ";
    return a + b;
}

float tambah(float a, float b) {
    cout << "Float: ";
    return a + b;
}

string tambah(string a, string b) {
    cout << "String: ";
    return a + b;
}

// Pemanggilan
cout << tambah(5, 3) << endl;           // Int: 8
cout << tambah(5.5f, 3.2f) << endl;     // Float: 8.7
cout << tambah("Hello", " World") << endl; // String: Hello World
```

**Compiler otomatis pilih berdasarkan tipe argument!**

---

### **JENIS 3: Berdasarkan URUTAN Tipe**

```cpp
void display(int x, string s) {
    cout << "Int first: " << x << ", " << s << endl;
}

void display(string s, int x) {
    cout << "String first: " << s << ", " << x << endl;
}

// Pemanggilan
display(10, "Hello");    // Panggil display(int, string)
display("Hello", 10);    // Panggil display(string, int)
```

**Urutan berbeda = signature berbeda!**

---

### **Compiler Resolution:**

```cpp
void fungsi(int x)       { cout << "int"; }
void fungsi(float x)     { cout << "float"; }
void fungsi(double x)    { cout << "double"; }

fungsi(10);      // int → exact match
fungsi(10.5f);   // float → exact match
fungsi(10.5);    // double → exact match
```

**Proses:**
1. Compiler lihat tipe argument
2. Cari fungsi dengan **exact match**
3. Jika tidak ada, coba **implicit conversion**
4. Jika ambiguous → **ERROR**

---

### **⚠️ Ambiguous Call:**

```cpp
void fungsi(int x, float y) { }
void fungsi(float x, int y) { }

fungsi(10, 20);  // ❌ AMBIGUOUS!
// Bisa match: fungsi(int, float) dengan 20→float
// Bisa match: fungsi(float, int) dengan 10→float

fungsi(10, 20.0f);  // ✅ OK: fungsi(int, float)
fungsi(10.0f, 20);  // ✅ OK: fungsi(float, int)
```

---

---

# CONTOH PROGRAM LENGKAP
## Kalkulator Luas

---

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

const float PI = 3.14159;

// Overload 1: Luas PERSEGI (1 parameter)
float hitungLuas(float sisi) {
    return sisi * sisi;
}

// Overload 2: Luas PERSEGI PANJANG (2 parameter float)
float hitungLuas(float panjang, float lebar) {
    return panjang * lebar;
}

// Overload 3: Luas SEGITIGA (3 parameter - pembeda)
float hitungLuas(float alas, float tinggi, bool isSegitiga) {
    return 0.5 * alas * tinggi;
}

// Overload 4: Luas LINGKARAN (double - pembeda dari persegi)
double hitungLuas(double radius) {
    return PI * radius * radius;
}

int main() {
    cout << fixed << setprecision(2);
    
    cout << "Luas Persegi (5x5): " 
         << hitungLuas(5.0f) << endl;
    
    cout << "Luas Persegi Panjang (10x5): " 
         << hitungLuas(10.0f, 5.0f) << endl;
    
    cout << "Luas Segitiga (a=10, t=8): " 
         << hitungLuas(10.0f, 8.0f, true) << endl;
    
    cout << "Luas Lingkaran (r=7): " 
         << hitungLuas(7.0) << endl;
    
    return 0;
}
```

---

**Output:**
```
Luas Persegi (5x5): 25.00
Luas Persegi Panjang (10x5): 50.00
Luas Segitiga (a=10, t=8): 40.00
Luas Lingkaran (r=7): 153.94
```

---

**Compiler Resolution:**

```cpp
hitungLuas(5.0f)              // → hitungLuas(float) 
                              // Persegi

hitungLuas(10.0f, 5.0f)       // → hitungLuas(float, float) 
                              // Persegi Panjang

hitungLuas(10.0f, 8.0f, true) // → hitungLuas(float, float, bool) 
                              // Segitiga

hitungLuas(7.0)               // → hitungLuas(double) 
                              // Lingkaran (double ≠ float)
```

**Compiler otomatis pilih versi yang tepat!**

---

---

# OVERLOADING VS DEFAULT PARAMETERS
## Kapan Pakai yang Mana?

---

### **Tabel Perbandingan:**

| Aspek | Function Overloading | Default Parameters |
|-------|---------------------|-------------------|
| **Tujuan** | Fungsi sama, tipe/logic berbeda | Fungsi sama, opsi fleksibel |
| **Implementasi** | Multiple fungsi terpisah | Satu fungsi dengan default |
| **Code** | Lebih banyak kode | Lebih sedikit kode |
| **Fleksibilitas** | Bisa beda logic per versi | Logic sama untuk semua |
| **Use Case** | Tipe data berbeda | Jumlah argument berbeda |

---

### **Kapan Pakai Overloading:**

**Untuk Tipe Data Berbeda:**
```cpp
// ✅ PAKAI OVERLOADING
int tambah(int a, int b) { return a + b; }
float tambah(float a, float b) { return a + b; }
string tambah(string a, string b) { return a + b; }

// Tidak bisa pakai default parameters (tipe berbeda!)
```

**Untuk Logic Berbeda:**
```cpp
// ✅ PAKAI OVERLOADING
void process(int x) { /* logic A */ }
void process(string x) { /* logic B - BEDA logic! */ }
```

---

### **Kapan Pakai Default Parameters:**

**Untuk Argument Opsional:**
```cpp
// ✅ PAKAI DEFAULT PARAMETERS
void cetakGaris(char karakter = '=', int panjang = 40) {
    for (int i = 0; i < panjang; i++) cout << karakter;
    cout << endl;
}

// Satu fungsi cukup!
cetakGaris();           // Default semua
cetakGaris('*');        // Custom karakter
cetakGaris('#', 20);    // Custom semua
```

---

### **Decision Tree:**

```
Apakah fungsi perlu bekerja dengan TIPE DATA BERBEDA?
│
├─ YA → FUNCTION OVERLOADING
│       (Buat versi terpisah per tipe)
│
└─ TIDAK → Apakah ada parameter OPSIONAL?
           │
           ├─ YA → DEFAULT PARAMETERS
           │       (Satu fungsi dengan default)
           │
           └─ TIDAK → Fungsi biasa
```

---

### **Kombinasi Keduanya:**

```cpp
// Bisa dikombinasi!
void print(int value, int width = 10) {
    cout << setw(width) << value << endl;
}

void print(float value, int width = 10, int precision = 2) {
    cout << fixed << setprecision(precision) 
         << setw(width) << value << endl;
}

// Pemanggilan:
print(42);           // int, width default
print(42, 15);       // int, custom width
print(3.14f);        // float, width & precision default
print(3.14f, 15, 4); // float, custom semua
```

**⚠️ Hati-hati ambiguous calls!**

---

### **❌ COMMON MISTAKES:**

**ERROR 1: Hanya Return Type Berbeda**
```cpp
int getValue() { return 10; }
float getValue() { return 3.14; }  // ❌ ERROR!
// Signature sama: getValue()
```

**ERROR 2: Ambiguous Overload**
```cpp
void fungsi(int x, float y) { }
void fungsi(float x, int y) { }

fungsi(10, 20);  // ❌ AMBIGUOUS!
```

**ERROR 3: Kombinasi Bermasalah**
```cpp
void print(int x) { }
void print(int x, int y = 0) { }

print(10);  // ❌ AMBIGUOUS! Panggil yang mana?
```

---

### **Best Practices:**

**1. Gunakan untuk Operasi Sama pada Tipe Berbeda**
```cpp
void display(int x) { cout << "Int: " << x; }
void display(float x) { cout << "Float: " << x; }
void display(string x) { cout << "String: " << x; }
```

**2. Dokumentasikan Setiap Overload**
```cpp
// Hitung luas persegi
float hitungLuas(float sisi);

// Hitung luas persegi panjang
float hitungLuas(float panjang, float lebar);
```

**3. Hindari Terlalu Banyak Overload**
```cpp
// ❌ TERLALU BANYAK: Membingungkan
void fungsi(int x);
void fungsi(float x);
void fungsi(double x);
void fungsi(long x);
void fungsi(char x);
// ... 20 overload lagi

// ✅ LEBIH BAIK: Gunakan template (topik lanjut) atau batasi
```

**4. Prefer Default Parameters Jika Logic Sama**
```cpp
// ❌ KURANG BAIK: Overload untuk jumlah berbeda
void display(int x) { cout << x; }
void display(int x, int y) { cout << x << ", " << y; }

// ✅ LEBIH BAIK: Default parameters
void display(int x, int y = 0) {
    if (y == 0) cout << x;
    else cout << x << ", " << y;
}
```

---

### **Checklist:**

```
✅ Signature berbeda (jumlah/tipe/urutan)
✅ Tidak hanya beda return type
✅ Tidak ambiguous
✅ Logic berbeda per versi (untuk overloading)
✅ Didokumentasikan dengan baik
✅ Tidak dikombinasi dengan default yang bikin ambiguous
```

---

### 🎯 **Transisi:**

> Function Overloading: **Satu nama, banyak versi**  
> Selanjutnya: **Recursive Functions** - fungsi memanggil dirinya sendiri! 🚀

---
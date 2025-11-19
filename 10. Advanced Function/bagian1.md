# BAGIAN 1: PEMBUKAAN

## Pengenalan Pemrograman - Pekan 10

---

---

# FUNGSI LANJUTAN
## Advanced Functions

### Pekan 10

**5 Konsep yang Akan Dipelajari:**
1. Pass by Reference
2. Default Parameters
3. Function Overloading
4. Recursive Functions
5. Static Variables

---

---

# REVIEW: PASS BY VALUE

## Keterbatasan yang Perlu Solusi

---

### **Konsep Pass by Value (Pekan 9):**

```cpp
void ubah(int x) {
    x = 100;  // Hanya ubah COPY
}

int main() {
    int angka = 5;
    ubah(angka);
    cout << angka;  // Output: 5 (TIDAK BERUBAH!)
}
```

**Memory:**
```
main(): angka = 5  (alamat 0x100)
           │
           │ COPY nilai
           ↓
ubah(): x = 5      (alamat 0x200) ← Alamat BERBEDA
```

---

### **3 Masalah Pass by Value:**

**❌ Masalah 1:** Fungsi tidak bisa mengubah variabel asli
```cpp
void swap(int a, int b) {
    int temp = a; a = b; b = temp;
}
// x dan y tidak bertukar!
```

**❌ Masalah 2:** Tidak bisa return multiple values
```cpp
int bagi(int a, int b) {
    return ???;  // Hanya bisa return 1 nilai
}
// Bagaimana return hasil DAN sisa?
```

**❌ Masalah 3:** Boros untuk data besar
```cpp
void proses(StructBesar data) {  // Copy seluruh struct!
    // ...
}
```

---

---

# OVERVIEW 5 KONSEP HARI INI

## Solusi untuk Masalah Fungsi

---

## **1. PASS BY REFERENCE**

**Solusi:** Kirim alamat, bukan copy
```cpp
void swap(int &a, int &b) {  // Pakai &
    int temp = a; a = b; b = temp;
}
// Sekarang BERTUKAR! ✓
```

**Kapan pakai:**
- Fungsi perlu ubah variabel asli
- Return multiple values
- Data besar (efisiensi)

---

## **2. DEFAULT PARAMETERS**

**Solusi:** Parameter dengan nilai default
```cpp
void cetak(string teks = "Hello", int ukuran = 12) {
    cout << teks << " (size: " << ukuran << ")" << endl;
}

cetak();              // Pakai default
cetak("Hi");          // Override teks
cetak("Hi", 20);      // Override semua
```

**Kapan pakai:**
- Parameter opsional
- Ada nilai default yang reasonable

---

## **3. FUNCTION OVERLOADING**

**Solusi:** Nama sama, signature berbeda
```cpp
int tambah(int a, int b) { return a + b; }
float tambah(float a, float b) { return a + b; }
string tambah(string a, string b) { return a + b; }

// Satu nama untuk berbagai tipe!
```

**Kapan pakai:**
- Operasi sama, tipe berbeda
- Logic berbeda per versi

---

## **4. RECURSIVE FUNCTIONS**

**Solusi:** Fungsi memanggil dirinya sendiri
```cpp
int faktorial(int n) {
    if (n <= 1) return 1;           // Base case
    return n * faktorial(n - 1);    // Recursive case
}

faktorial(5);  // 5 * 4 * 3 * 2 * 1 = 120
```

**Kapan pakai:**
- Masalah rekursif alami (tree, factorial)
- Solusi divide-and-conquer

---

## **5. STATIC VARIABLES**

**Solusi:** Variabel yang persistent antar pemanggilan
```cpp
void counter() {
    static int count = 0;  // Hanya init sekali
    count++;
    cout << "Dipanggil: " << count << " kali" << endl;
}

counter();  // Output: Dipanggil: 1 kali
counter();  // Output: Dipanggil: 2 kali
counter();  // Output: Dipanggil: 3 kali
```

**Kapan pakai:**
- Perlu simpan state antar pemanggilan
- Counter, cache, configuration

---

---

# ROADMAP 60 MENIT

## Alur Pembelajaran

```
0-5 min   │ ✓ Pembukaan & Review
          │
5-17 min  │ → Pass by Reference
          │   (Konsep, Contoh, Best Practices)
          │
17-25 min │ → Default Parameters
          │   (Aturan, Contoh, Mistakes)
          │
25-37 min │ → Function Overloading
          │   (Jenis, Program, Comparison)
          │
37-49 min │ → Recursive Functions
          │   (Konsep, Faktorial, Fibonacci)
          │
49-57 min │ → Static Variables
          │   (Konsep, Use Cases, Warning)
          │
57-60 min │ ✓ Praktikum & Rangkuman
```

---

---

# SIAP MEMULAI?

## Konsep Pertama:

# **PASS BY REFERENCE**

### Solusi untuk mengubah variabel asli

---
# BAGIAN 2: PASS BY REFERENCE

## Pengenalan Pemrograman - Pekan 10

---

---

# PASS BY REFERENCE
## Konsep & Syntax

---

### **Masalah: Fungsi Swap Gagal (Pass by Value)**

```cpp
void swap(int a, int b) {
    int temp = a; a = b; b = temp;
}

int main() {
    int x = 10, y = 20;
    swap(x, y);
    cout << x << ", " << y;  // Output: 10, 20 (GAGAL!)
}
```

**Diagram Memory:**
```
main(): x=10, y=20  (0x100, 0x104)
           │ COPY
           ↓
swap(): a=10, b=20  (0x200, 0x204) ← Alamat BERBEDA!
```
Yang bertukar hanya COPY!

---

### **Solusi: Pass by Reference**

```cpp
void swap(int &a, int &b) {  // Tambah &
    int temp = a; a = b; b = temp;
}

int main() {
    int x = 10, y = 20;
    swap(x, y);
    cout << x << ", " << y;  // Output: 20, 10 (BERHASIL!)
}
```

**Diagram Memory:**
```
main(): x=10, y=20  (0x100, 0x104)
           ↑
           │ REFERENSI (alamat sama)
           │
swap(): a→0x100, b→0x104
```
`a` dan `b` adalah ALIAS dari `x` dan `y`!

---

### **Syntax:**

```cpp
// Pass by Value
void fungsi(int x)      // x adalah copy

// Pass by Reference
void fungsi(int &x)     // x adalah reference
//              ↑ ampersand

// Pemanggilan TETAP SAMA
fungsi(variabel);       // Tidak ada & di pemanggilan!
```

---

### **Analogi:**

```
Pass by Value = Fotokopi Dokumen
├─ Edit fotokopi
└─ Dokumen asli tidak berubah

Pass by Reference = Google Docs (Shared)
├─ Edit dokumen langsung
└─ Semua orang lihat perubahan
```

---

---

# CONTOH PROGRAM

## Swap & Multiple Return Values

---

### **Contoh 1: Fungsi Swap yang Bekerja**

```cpp
#include <iostream>
using namespace std;

void swap(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 10, y = 20;
    
    cout << "Sebelum: x=" << x << ", y=" << y << endl;
    swap(x, y);
    cout << "Sesudah: x=" << x << ", y=" << y << endl;
    
    return 0;
}
```

**Output:**
```
Sebelum: x=10, y=20
Sesudah: x=20, y=10
```

---

### **Contoh 2: Multiple Return Values**

```cpp
#include <iostream>
using namespace std;

// Return hasil bagi DAN sisa sekaligus
void bagiDanSisa(int a, int b, int &hasil, int &sisa) {
    hasil = a / b;
    sisa = a % b;
}

int main() {
    int quotient, remainder;
    
    bagiDanSisa(10, 3, quotient, remainder);
    
    cout << "10 / 3 = " << quotient 
         << " sisa " << remainder << endl;
    // Output: 10 / 3 = 3 sisa 1
    
    return 0;
}
```

**Pattern:**
```cpp
void fungsi(int input1,        // Pass by value (input)
            int input2,        // Pass by value (input)
            int &output1,      // Pass by reference (output)
            int &output2) {    // Pass by reference (output)
    output1 = ...;
    output2 = ...;
}
```

---

### **Contoh 3: Cari Min & Max Sekaligus**

```cpp
void cariMinMax(int arr[], int size, int &min, int &max) {
    min = max = arr[0];
    for (int i = 1; i < size; i++) {
        if (arr[i] < min) min = arr[i];
        if (arr[i] > max) max = arr[i];
    }
}

int main() {
    int data[] = {5, 2, 8, 1, 9};
    int minimum, maksimum;
    
    cariMinMax(data, 5, minimum, maksimum);
    
    cout << "Min: " << minimum << ", Max: " << maksimum << endl;
    // Output: Min: 1, Max: 9
}
```

**Keuntungan:** 1 fungsi, 2 output, 1 kali loop!

---

---

# KAPAN PAKAI & BEST PRACTICES

## Pass by Value vs Pass by Reference

---

### **Tabel Perbandingan:**

| Aspek | Pass by Value | Pass by Reference |
|-------|---------------|-------------------|
| **Syntax** | `void f(int x)` | `void f(int &x)` |
| **Yang dikirim** | Copy nilai | Alamat variabel |
| **Perubahan** | Tidak mempengaruhi asli | Mempengaruhi asli |
| **Memory** | Alokasi baru | Gunakan alamat asli |
| **Keamanan** | ✅ Aman | ⚠️ Hati-hati |
| **Efisiensi** | ❌ Boros untuk data besar | ✅ Efisien |
| **Use Case** | Input tidak diubah | Output atau data besar |

---

### **Decision Tree:**

```
Apakah fungsi perlu MENGUBAH variabel asli?
│
├─ YA → Pass by Reference (int &x)
│
└─ TIDAK → Apakah data BESAR (struct, array, dll)?
           │
           ├─ YA → Pass by Reference + const
           │       (const DataBesar &x)
           │
           └─ TIDAK → Pass by Value (int x)
```

---

### **Best Practices:**

**1. Gunakan `const` untuk Reference yang Tidak Diubah**
```cpp
void display(const string &nama) {  // Efisien tapi aman
    cout << nama;
    // nama = "Lain"; ← ERROR! const tidak bisa diubah
}
```

**2. Output Parameters di Akhir**
```cpp
// ✅ BAIK: Input di depan, output di belakang
void fungsi(int input1, int input2, int &output1, int &output2)

// ❌ BURUK: Campur-campur
void fungsi(int &output1, int input1, int &output2, int input2)
```

**3. Dokumentasikan Parameter Reference**
```cpp
/*
 * Parameter:
 *   - arr, size: input (tidak diubah)
 *   - min, max: OUTPUT - akan diisi nilai
 */
void cariMinMax(int arr[], int size, int &min, int &max);
```

---

### **Common Mistakes:**

**❌ ERROR 1: Lupa Tanda &**
```cpp
void swap(int a, int b) {  // ← Lupa &! Ini pass by value!
    int temp = a; a = b; b = temp;
}
// Tidak akan bekerja!
```

**❌ ERROR 2: Pakai & di Pemanggilan**
```cpp
void fungsi(int &x) { }

int main() {
    int a = 5;
    fungsi(&a);  // ❌ SALAH!
    fungsi(a);   // ✅ BENAR!
}
```

**❌ ERROR 3: Pass Literal ke Reference**
```cpp
void ubah(int &x) { x = 100; }

ubah(5);   // ❌ ERROR! 5 adalah literal
int a = 5;
ubah(a);   // ✅ BENAR! a adalah variabel
```

**❌ ERROR 4: Return Reference ke Variabel Lokal**
```cpp
int& fungsi() {
    int x = 10;  // Variabel lokal
    return x;    // ❌ BAHAYA! x akan dihapus
}
```

---

### **Kapan Pakai Pass by Reference:**

✅ Fungsi perlu mengubah variabel asli  
✅ Return multiple values  
✅ Data besar (efisiensi)  
✅ Performance critical  

❌ Input yang hanya dibaca (pakai value atau const &)  
❌ Nilai kecil (int, float, char) yang tidak diubah  

---

### **Ringkasan:**

```cpp
// INPUT tidak diubah + kecil
int tambah(int a, int b)

// INPUT tidak diubah + besar
void proses(const DataBesar &data)

// OUTPUT atau perlu diubah
void swap(int &a, int &b)
void bagiDanSisa(int a, int b, int &hasil, int &sisa)
```

---

### 🎯 **Transisi:**

> Pass by Reference: **Kirim alamat, ubah aslinya**  
> Selanjutnya: **Default Parameters** - parameter dengan nilai default! 🚀

---
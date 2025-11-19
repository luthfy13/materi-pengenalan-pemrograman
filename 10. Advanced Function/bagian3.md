# BAGIAN 3: DEFAULT PARAMETERS

## Pengenalan Pemrograman - Pekan 10

---

---

# DEFAULT PARAMETERS
## Konsep, Aturan & Contoh

---

### **Definisi:**

> **Parameter dengan nilai default. Jika tidak diberi argument, gunakan nilai default.**

```cpp
void cetak(string teks = "Hello", int ukuran = 12) {
    cout << teks << " (size: " << ukuran << ")" << endl;
}

cetak();              // Output: Hello (size: 12)
cetak("Hi");          // Output: Hi (size: 12)
cetak("Bye", 20);     // Output: Bye (size: 20)
```

**Keuntungan:** Fungsi lebih fleksibel, tidak perlu overload banyak versi!

---

### **5 ATURAN PENTING:**

**1. Default Parameter Harus di AKHIR**
```cpp
// ✅ BENAR
void f(int a, int b = 2, int c = 3)

// ❌ SALAH
void f(int a = 1, int b, int c = 3)  // b harus punya default!
```

**2. Default Value Hanya di PROTOTYPE (jika ada)**
```cpp
// ✅ BENAR
void cetak(string s = "Hi");     // Prototype: ada default

void cetak(string s) {           // Definisi: TIDAK ada default
    cout << s;
}
```

**3. Tidak Bisa SKIP Parameter**
```cpp
void f(int a, int b = 2, int c = 3);

f(1, 2, 3);   // ✅ OK
f(1, 2);      // ✅ OK: c pakai default
f(1);         // ✅ OK: b dan c pakai default
f(1, ???, 5); // ❌ TIDAK BISA skip b!
```

**4. Default Value Harus KONSTANTA**
```cpp
const int DEFAULT = 10;
void f(int x = DEFAULT)   // ✅ OK
void f(int x = 10)        // ✅ OK

int var = 10;
void f(int x = var)       // ❌ ERROR! bukan konstanta
void f(int x = getValue()) // ❌ ERROR! function call
```

**5. Konsisten di Prototype dan Definisi**
```cpp
// ✅ BENAR
void f(int x = 10);       // Prototype
void f(int x) { }         // Definisi

// ❌ SALAH
void f(int x);            // Prototype: tidak ada default
void f(int x = 10) { }    // Definisi: ada default ← ERROR!
```

---

### **Contoh Program Lengkap:**

```cpp
#include <iostream>
using namespace std;

// Fungsi dengan 3 default parameters
void cetakHeader(string judul = "Program", 
                 char karakter = '=', 
                 int panjang = 40) {
    for (int i = 0; i < panjang; i++) cout << karakter;
    cout << "\n" << judul << "\n";
    for (int i = 0; i < panjang; i++) cout << karakter;
    cout << endl;
}

int main() {
    cetakHeader();                      // Semua default
    cetakHeader("Login");               // Custom judul
    cetakHeader("Menu", '*');           // Custom judul + karakter
    cetakHeader("Dashboard", '#', 30);  // Custom semua
    
    return 0;
}
```

**Output:**
```
========================================
Program
========================================
========================================
Login
========================================
****************************************
Menu
****************************************
##############################
Dashboard
##############################
```

---

### **Pattern Umum:**

```cpp
// Pattern 1: Configuration
void setupWindow(int width = 800, int height = 600, 
                 bool fullscreen = false)

// Pattern 2: Formatting
void print(string text, int fontSize = 12, 
           string color = "black")

// Pattern 3: Input dengan Validasi
int inputAngka(string prompt = "Masukkan angka: ",
               int min = 0, int max = 100)
```

---

---

# BEST PRACTICES & COMMON MISTAKES

## Kapan Pakai & Kesalahan Umum

---

### **✅ KAPAN MENGGUNAKAN Default Parameters:**

**1. Ada Nilai yang Reasonable untuk Default**
```cpp
// ✅ BAIK: 80% user pakai presisi 2
void formatAngka(float angka, int presisi = 2)

// ✅ BAIK: Kebanyakan tidak fullscreen
void buatWindow(int w, int h, bool fullscreen = false)
```

**2. Parameter Jarang Diubah**
```cpp
// ✅ BAIK: Timeout jarang diubah
void koneksi(string alamat, int timeout = 30)

// ✅ BAIK: Delimiter biasanya koma
void parseCSV(string file, char delimiter = ',')
```

**3. Backward Compatibility**
```cpp
// Fungsi lama
void proses(int x, int y) { }

// Tambah parameter baru dengan default
void proses(int x, int y, bool verbose = false) { }

// Code lama tetap jalan!
proses(10, 20);  // ✅ Masih works
```

---

### **❌ JANGAN GUNAKAN ketika:**

**1. Tidak Ada Default yang Jelas**
```cpp
// ❌ BURUK: Apa default untuk nama?
void buatUser(string nama = "???")

// ✅ LEBIH BAIK: Wajibkan input
void buatUser(string nama)
```

**2. Semua Nilai Sama Pentingnya**
```cpp
// ❌ BURUK: Username & password sama penting
void login(string user = "", string pass = "")

// ✅ LEBIH BAIK: Keduanya wajib
void login(string user, string pass)
```

**3. Default Value Berbahaya**
```cpp
// ❌ BERBAHAYA: Bisa lupa confirm
void hapusFile(string file, bool confirm = false)

// ✅ LEBIH AMAN: Wajibkan confirmation
void hapusFile(string file, bool confirm)
```

---

### **Best Practices:**

**1. Parameter Sering Diubah di Depan**
```cpp
// ✅ BAIK
void cetakHeader(string judul,           // Sering custom
                 char karakter = '=',    // Kadang custom
                 int panjang = 40)       // Jarang custom
```

**2. Dokumentasikan Default Values**
```cpp
/*
 * Parameter:
 *   - judul: teks judul (default: "Program")
 *   - karakter: karakter garis (default: '=')
 *   - panjang: panjang garis (default: 40)
 */
void cetakHeader(string judul = "Program", 
                 char karakter = '=', 
                 int panjang = 40);
```

**3. Maksimal 3-4 Default Parameters**
```cpp
// ❌ TERLALU BANYAK: Susah diingat
void setup(int a = 1, int b = 2, int c = 3, int d = 4,
           int e = 5, int f = 6, int g = 7, int h = 8)

// ✅ LEBIH BAIK: Gunakan struct
struct Config {
    int a = 1, b = 2, c = 3;
    // ...
};
void setup(Config cfg);
```

---

### **❌ COMMON MISTAKES:**

**ERROR 1: Default di Tengah**
```cpp
// ❌ SALAH
void f(int a = 1, int b, int c = 3) { }
//                ↑ Tidak punya default!

// ✅ FIX
void f(int b, int a = 1, int c = 3) { }
```

**ERROR 2: Duplikat Default di Definisi**
```cpp
// Prototype
void f(int x = 10);

// ❌ SALAH: Definisi
void f(int x = 10) { }  // Jangan di sini juga!

// ✅ BENAR: Definisi
void f(int x) { }
```

**ERROR 3: Default Bukan Konstanta**
```cpp
int x = 10;
void f(int a = x) { }  // ❌ ERROR!

const int DEFAULT = 10;
void f(int a = DEFAULT) { }  // ✅ OK
void f(int a = 10) { }       // ✅ OK
```

**ERROR 4: Mencoba Skip Parameter**
```cpp
void f(int a, int b = 2, int c = 3);

// Ingin: a=1, b=default, c=5
f(1, ???, 5);  // ❌ TIDAK BISA!

// Harus:
f(1, 2, 5);    // ✅ Harus kasih nilai b
```

---

### **Checklist:**

```
✅ Default parameters di akhir
✅ Default value reasonable dan masuk akal
✅ Default value adalah konstanta
✅ Hanya di prototype (jika ada prototype)
✅ Didokumentasikan dengan baik
✅ Maksimal 3-4 default parameters
✅ Parameter sering diubah di depan
```

---

### 🎯 **Transisi:**

> Default Parameters: **Fleksibilitas dengan nilai default**  
> Selanjutnya: **Function Overloading** - satu nama, banyak versi! 🚀

---
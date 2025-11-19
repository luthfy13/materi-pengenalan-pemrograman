# BAGIAN 6: STATIC VARIABLES

## Pengenalan Pemrograman - Pekan 10

---

---

# STATIC VARIABLES
## Konsep & Contoh Counter

---

### **Definisi:**

> **Variabel yang PERSISTENT (bertahan) antar pemanggilan fungsi**

**Variabel Biasa (Lokal):**
```cpp
void fungsi() {
    int count = 0;    // Dibuat setiap kali fungsi dipanggil
    count++;
    cout << count << endl;
}

fungsi();  // Output: 1
fungsi();  // Output: 1  ← Reset ke 0 lagi!
fungsi();  // Output: 1  ← Reset ke 0 lagi!
```

**Variabel Static:**
```cpp
void fungsi() {
    static int count = 0;  // Hanya diinisialisasi SEKALI
    count++;
    cout << count << endl;
}

fungsi();  // Output: 1
fungsi();  // Output: 2  ← Ingat nilai sebelumnya!
fungsi();  // Output: 3  ← Ingat nilai sebelumnya!
```

---

### **Karakteristik Static Variables:**

**1. Inisialisasi Hanya Sekali**
```cpp
void demo() {
    static int x = 0;  // Dijalankan hanya saat PERTAMA KALI
    x++;
    cout << x << endl;
}

demo();  // x = 0, lalu x++, print 1
demo();  // x = 1 (tidak di-reset!), x++, print 2
demo();  // x = 2, x++, print 3
```

**2. Lifetime Sampai Program Selesai**
- Variabel biasa: dihapus saat fungsi selesai
- Static variable: bertahan sampai program selesai

**3. Scope Tetap Lokal**
- Hanya bisa diakses di dalam fungsi tersebut
- Tidak bisa diakses dari luar fungsi

---

### **Diagram Lifetime:**

```
VARIABEL LOKAL BIASA:
┌─────────────────────────────────────────────┐
│ Program Start                               │
│                                             │
│  fungsi() dipanggil                         │
│    ┌─────────────┐                          │
│    │ int x = 0;  │ ← Dibuat                 │
│    │ x++;        │                          │
│    └─────────────┘ ← Dihapus saat selesai  │
│                                             │
│  fungsi() dipanggil lagi                    │
│    ┌─────────────┐                          │
│    │ int x = 0;  │ ← Dibuat lagi dari awal │
│    │ x++;        │                          │
│    └─────────────┘ ← Dihapus lagi          │
│                                             │
│ Program End                                 │
└─────────────────────────────────────────────┘

VARIABEL STATIC:
┌─────────────────────────────────────────────┐
│ Program Start                               │
│  ┌──────────────────────────────────────┐   │
│  │ static int x = 0;                    │   │
│  │ (Dibuat saat program start)          │   │
│  └──────────────────────────────────────┘   │
│                                             │
│  fungsi() dipanggil                         │
│    x++; (gunakan x yang sudah ada)          │
│                                             │
│  fungsi() dipanggil lagi                    │
│    x++; (x masih ada, nilainya bertambah)   │
│                                             │
│  ┌──────────────────────────────────────┐   │
│  │ static int x masih ada              │   │
│  │ (Dihapus saat program selesai)      │   │
│  └──────────────────────────────────────┘   │
│ Program End                                 │
└─────────────────────────────────────────────┘
```

---

### **Contoh 1: Counter Sederhana**

```cpp
#include <iostream>
using namespace std;

void hitungPemanggilan() {
    static int counter = 0;  // Hanya init sekali
    counter++;
    cout << "Fungsi dipanggil " << counter << " kali" << endl;
}

int main() {
    hitungPemanggilan();  // Output: Fungsi dipanggil 1 kali
    hitungPemanggilan();  // Output: Fungsi dipanggil 2 kali
    hitungPemanggilan();  // Output: Fungsi dipanggil 3 kali
    hitungPemanggilan();  // Output: Fungsi dipanggil 4 kali
    
    return 0;
}
```

**Tanpa static, output akan selalu "1 kali"!**

---

### **Contoh 2: Generate ID Unik**

```cpp
#include <iostream>
using namespace std;

int generateID() {
    static int lastID = 1000;  // Mulai dari 1000
    return lastID++;           // Return dan increment
}

int main() {
    cout << "ID 1: " << generateID() << endl;  // 1000
    cout << "ID 2: " << generateID() << endl;  // 1001
    cout << "ID 3: " << generateID() << endl;  // 1002
    cout << "ID 4: " << generateID() << endl;  // 1003
    
    return 0;
}
```

**Setiap pemanggilan menghasilkan ID unik yang meningkat!**

---

### **Contoh 3: Track Min/Max Value**

```cpp
#include <iostream>
using namespace std;

void trackMinMax(int value) {
    static int min = value;  // Init dengan value pertama
    static int max = value;
    static bool first = true;
    
    if (first) {
        first = false;
    } else {
        if (value < min) min = value;
        if (value > max) max = value;
    }
    
    cout << "Current: " << value 
         << ", Min: " << min 
         << ", Max: " << max << endl;
}

int main() {
    trackMinMax(5);   // Current: 5, Min: 5, Max: 5
    trackMinMax(2);   // Current: 2, Min: 2, Max: 5
    trackMinMax(8);   // Current: 8, Min: 2, Max: 8
    trackMinMax(3);   // Current: 3, Min: 2, Max: 8
    
    return 0;
}
```

---

### **Perbandingan: Static vs Global vs Lokal**

```cpp
int global = 0;  // Global variable

void demo() {
    int lokal = 0;        // Variabel lokal biasa
    static int statik = 0; // Variabel static
    
    lokal++;
    statik++;
    global++;
    
    cout << "Lokal: " << lokal 
         << ", Static: " << statik 
         << ", Global: " << global << endl;
}

int main() {
    demo();  // Lokal: 1, Static: 1, Global: 1
    demo();  // Lokal: 1, Static: 2, Global: 2
    demo();  // Lokal: 1, Static: 3, Global: 3
}
```

**Perbandingan:**
- **Lokal**: Reset setiap kali, scope lokal
- **Static**: Persistent, scope lokal
- **Global**: Persistent, scope global (bisa diakses dari mana saja)

---

---

# USE CASES & BEST PRACTICES
## Kapan Pakai & Warning

---

### **3 Use Cases Umum:**

**1. Counter / Statistics**
```cpp
void logError(string msg) {
    static int errorCount = 0;
    errorCount++;
    cout << "[Error #" << errorCount << "] " << msg << endl;
}

logError("File not found");     // [Error #1] File not found
logError("Invalid input");      // [Error #2] Invalid input
logError("Connection timeout"); // [Error #3] Connection timeout
```

**2. Cache / Memoization**
```cpp
int fibonacci(int n) {
    static int cache[100] = {0};
    
    if (n <= 1) return n;
    if (cache[n] != 0) return cache[n];  // Sudah dihitung
    
    cache[n] = fibonacci(n-1) + fibonacci(n-2);
    return cache[n];
}
// Fibonacci jadi O(n) instead of O(2^n)!
```

**3. Configuration / State**
```cpp
void setDebugMode(bool enable) {
    static bool debugMode = false;
    debugMode = enable;
}

void log(string msg) {
    static bool debugMode = false;  // Shared state
    if (debugMode) {
        cout << "[DEBUG] " << msg << endl;
    }
}
```

---

### **Kapan Menggunakan Static Variables:**

**✅ GUNAKAN ketika:**

**1. Perlu Simpan State Antar Pemanggilan**
```cpp
int getNextNumber() {
    static int current = 0;
    return ++current;
}
```

**2. Inisialisasi Mahal (Expensive Initialization)**
```cpp
void processData() {
    static LargeObject obj;  // Hanya init sekali
    // Proses dengan obj...
}
```

**3. Counter / Statistics**
```cpp
void recordVisit() {
    static int visitCount = 0;
    visitCount++;
}
```

**4. Cache Hasil Perhitungan**
```cpp
double complexCalculation(int x) {
    static map<int, double> cache;
    if (cache.find(x) != cache.end()) {
        return cache[x];
    }
    // Hitung dan simpan...
}
```

---

### **❌ JANGAN GUNAKAN ketika:**

**1. Bisa Pakai Variabel Lokal Biasa**
```cpp
// ❌ TIDAK PERLU: Tidak perlu persistent
void printMessage(string msg) {
    static string message = msg;  // Tidak perlu static!
    cout << message;
}

// ✅ LEBIH BAIK: Gunakan variabel lokal
void printMessage(string msg) {
    cout << msg;
}
```

**2. Perlu Akses dari Banyak Fungsi**
```cpp
// ❌ BURUK: Static hanya bisa diakses dari 1 fungsi
void fungsiA() {
    static int shared = 0;
    shared++;
}

void fungsiB() {
    // Tidak bisa akses static dari fungsiA!
}

// ✅ LEBIH BAIK: Gunakan global atau parameter
int shared = 0;  // Global
void fungsiA() { shared++; }
void fungsiB() { shared++; }
```

**3. Multithreading (Thread Safety)**
```cpp
// ⚠️ BERBAHAYA dalam multithreading
void increment() {
    static int counter = 0;
    counter++;  // Race condition jika dipanggil dari banyak thread!
}
```

---

### **Best Practices:**

**1. Dokumentasikan Static Variables**
```cpp
/*
 * Generate ID unik yang auto-increment
 * Static variable digunakan untuk menyimpan lastID
 */
int generateID() {
    static int lastID = 1000;  // Start from 1000
    return lastID++;
}
```

**2. Inisialisasi dengan Nilai yang Jelas**
```cpp
// ✅ BAIK: Jelas nilai awalnya
static int count = 0;
static bool initialized = false;

// ❌ BURUK: Tidak jelas
static int count;  // Akan otomatis 0, tapi tidak eksplisit
```

**3. Prefer Const untuk Static yang Tidak Berubah**
```cpp
double getPI() {
    static const double PI = 3.14159265359;  // Constant
    return PI;
}
```

**4. Gunakan untuk Singleton Pattern (Advanced)**
```cpp
class Config {
public:
    static Config& getInstance() {
        static Config instance;  // Hanya dibuat sekali
        return instance;
    }
private:
    Config() {}  // Private constructor
};
```

---

### **⚠️ WARNING: Thread Safety**

**Masalah Multithreading:**
```cpp
void increment() {
    static int counter = 0;
    counter++;  // ⚠️ Race condition!
}

// Jika 2 thread panggil bersamaan:
// Thread A: baca counter=0
// Thread B: baca counter=0
// Thread A: tulis counter=1
// Thread B: tulis counter=1
// Seharusnya counter=2, tapi jadi counter=1!
```

**Solusi (Advanced - C++11):**
```cpp
#include <mutex>

void incrementSafe() {
    static int counter = 0;
    static std::mutex mtx;
    
    mtx.lock();
    counter++;
    mtx.unlock();
}
```

---

### **Common Mistakes:**

**❌ ERROR 1: Lupa Static Bersifat Persistent**
```cpp
void reset() {
    static int value = 0;  // Hanya init sekali!
    value = 0;  // Harus eksplisit jika ingin reset
}
```

**❌ ERROR 2: Mengira Setiap Fungsi Punya Copy Terpisah**
```cpp
void fungsi() {
    static int x = 0;
    x++;
}

// Semua pemanggilan fungsi() menggunakan x YANG SAMA
// Bukan copy terpisah per pemanggilan!
```

**❌ ERROR 3: Static di Header File**
```cpp
// file.h
void fungsi() {
    static int x = 0;  // ⚠️ Setiap .cpp yang include akan punya x berbeda!
}

// Solusi: Deklarasi di .h, definisi di .cpp
```

---

### **Tabel Perbandingan:**

| Aspek | Lokal | Static | Global |
|-------|-------|--------|--------|
| **Lifetime** | Fungsi selesai | Program selesai | Program selesai |
| **Scope** | Lokal fungsi | Lokal fungsi | Global |
| **Inisialisasi** | Setiap kali | Sekali | Sekali |
| **Memory** | Stack | Data segment | Data segment |
| **Thread Safe** | ✅ Ya (jika lokal) | ⚠️ Tidak | ⚠️ Tidak |
| **Use Case** | Temporary data | Persistent state | Shared data |

---

### **Checklist Static Variables:**

```
✅ Perlu persistent state antar pemanggilan?
✅ Scope lokal cukup?
✅ Tidak dipakai dalam multithreading?
✅ Didokumentasikan dengan baik?
✅ Inisialisasi eksplisit?
✅ Tidak bisa diganti dengan variabel lokal biasa?
```

---

### **Contoh Program Lengkap:**

```cpp
#include <iostream>
using namespace std;

// Counter fungsi dipanggil
void statistics() {
    static int totalCalls = 0;
    static int successCalls = 0;
    static int errorCalls = 0;
    
    totalCalls++;
    
    // Simulasi success/error
    if (rand() % 2 == 0) {
        successCalls++;
        cout << "Success! ";
    } else {
        errorCalls++;
        cout << "Error! ";
    }
    
    cout << "(Total: " << totalCalls 
         << ", Success: " << successCalls 
         << ", Error: " << errorCalls << ")" << endl;
}

int main() {
    for (int i = 0; i < 5; i++) {
        statistics();
    }
    return 0;
}
```

**Output (example):**
```
Success! (Total: 1, Success: 1, Error: 0)
Error! (Total: 2, Success: 1, Error: 1)
Success! (Total: 3, Success: 2, Error: 1)
Error! (Total: 4, Success: 2, Error: 2)
Success! (Total: 5, Success: 3, Error: 2)
```

---

### 🎯 **Transisi:**

> Static Variables: **Persistent state dalam fungsi**  
> Selanjutnya: **Praktikum & Rangkuman** - integrasi semua konsep! 🚀

---
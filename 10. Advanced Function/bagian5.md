# BAGIAN 5: RECURSIVE FUNCTIONS

## Pengenalan Pemrograman - Pekan 10

---

---

# RECURSIVE FUNCTIONS
## Konsep & Base Case

---

### **Definisi:**

> **Fungsi yang memanggil DIRINYA SENDIRI**

```cpp
void countdown(int n) {
    if (n == 0) {
        cout << "Selesai!" << endl;
    } else {
        cout << n << " ";
        countdown(n - 1);  // ← Memanggil dirinya sendiri!
    }
}

countdown(5);  // Output: 5 4 3 2 1 Selesai!
```

---

### **Analogi: Cermin Berhadapan**

```
┌─────────┐          ┌─────────┐
│ Cermin A│          │ Cermin B│
│         │          │         │
│    ∞ ←──┼──────────┼──→ ∞   │
│         │          │         │
└─────────┘          └─────────┘

Pantulan tidak terhingga = Rekursi
```

**Analogi Lain:** Boneka Matryoshka (boneka dalam boneka dalam boneka...)

---

### **2 KOMPONEN WAJIB Rekursi:**

**1. BASE CASE (Kondisi Berhenti)**
```cpp
if (n == 0) {
    return;  // BERHENTI! Tidak rekursi lagi
}
```
**Tanpa base case → INFINITE RECURSION → Stack Overflow!**

**2. RECURSIVE CASE (Pemanggilan Diri Sendiri)**
```cpp
countdown(n - 1);  // Panggil diri sendiri dengan input lebih kecil
```
**Harus menuju ke base case!**

---

### **Struktur Rekursi:**

```cpp
tipe_return namaFungsi(parameter) {
    // BASE CASE - kondisi berhenti
    if (kondisi_berhenti) {
        return nilai_dasar;
    }
    
    // RECURSIVE CASE - panggil diri sendiri
    return namaFungsi(parameter_lebih_kecil);
}
```

---

### **Contoh 1: Countdown Sederhana**

```cpp
#include <iostream>
using namespace std;

void countdown(int n) {
    // BASE CASE
    if (n == 0) {
        cout << "Selesai!" << endl;
        return;
    }
    
    // RECURSIVE CASE
    cout << n << " ";
    countdown(n - 1);  // n berkurang, menuju base case
}

int main() {
    countdown(5);
    return 0;
}
```

**Output:** `5 4 3 2 1 Selesai!`

---

### **Trace Execution (Call Stack):**

```
countdown(5)
  ├─ Print: 5
  └─ countdown(4)
       ├─ Print: 4
       └─ countdown(3)
            ├─ Print: 3
            └─ countdown(2)
                 ├─ Print: 2
                 └─ countdown(1)
                      ├─ Print: 1
                      └─ countdown(0)
                           └─ BASE CASE! Print: Selesai!
```

**Stack Memory:**
```
Call 1: countdown(5)  ← Tunggu countdown(4) selesai
Call 2: countdown(4)  ← Tunggu countdown(3) selesai
Call 3: countdown(3)  ← Tunggu countdown(2) selesai
Call 4: countdown(2)  ← Tunggu countdown(1) selesai
Call 5: countdown(1)  ← Tunggu countdown(0) selesai
Call 6: countdown(0)  ← BASE CASE! Mulai return
```

---

### **⚠️ BAHAYA: Infinite Recursion**

```cpp
// ❌ TIDAK ADA BASE CASE!
void infinity(int n) {
    cout << n << " ";
    infinity(n - 1);  // Tidak pernah berhenti!
}
```

**Error:** `Stack overflow` - memori stack habis!

```cpp
// ❌ BASE CASE TIDAK PERNAH TERCAPAI!
void salah(int n) {
    if (n == 0) return;
    cout << n << " ";
    salah(n + 1);  // n bertambah, menjauhi base case!
}
```

**Recursive case harus MENUJU base case!**

---

---

# CONTOH: FAKTORIAL & FIBONACCI
## Program Lengkap dengan Trace

---

### **Contoh 2: Faktorial**

**Definisi Matematis:**
```
n! = n × (n-1) × (n-2) × ... × 2 × 1
5! = 5 × 4 × 3 × 2 × 1 = 120

Atau rekursif:
n! = n × (n-1)!
5! = 5 × 4!
```

**Implementasi:**
```cpp
#include <iostream>
using namespace std;

int faktorial(int n) {
    // BASE CASE
    if (n <= 1) {
        return 1;
    }
    
    // RECURSIVE CASE
    return n * faktorial(n - 1);
}

int main() {
    cout << "5! = " << faktorial(5) << endl;
    // Output: 5! = 120
    return 0;
}
```

---

### **Trace Execution Faktorial:**

```
faktorial(5)
  = 5 × faktorial(4)
      = 4 × faktorial(3)
          = 3 × faktorial(2)
              = 2 × faktorial(1)
                  = 1  ← BASE CASE

Mulai return:
                  = 1
              = 2 × 1 = 2
          = 3 × 2 = 6
      = 4 × 6 = 24
  = 5 × 24 = 120
```

**Call Stack (Forward & Backward):**
```
FORWARD (Turun):                  BACKWARD (Naik):
faktorial(5)                      faktorial(5) = 120
  faktorial(4)                      faktorial(4) = 24
    faktorial(3)                      faktorial(3) = 6
      faktorial(2)                      faktorial(2) = 2
        faktorial(1)                      faktorial(1) = 1
          return 1      ←─────────────── BASE CASE
```

---

### **Perbandingan: Iteratif vs Rekursif**

**Iteratif (Loop):**
```cpp
int faktorial_iteratif(int n) {
    int hasil = 1;
    for (int i = 1; i <= n; i++) {
        hasil *= i;
    }
    return hasil;
}
```

**Rekursif:**
```cpp
int faktorial_rekursif(int n) {
    if (n <= 1) return 1;
    return n * faktorial_rekursif(n - 1);
}
```

**Lebih pendek dan elegant, tapi gunakan stack memory!**

---

### **Contoh 3: Fibonacci**

**Definisi:**
```
fib(0) = 0
fib(1) = 1
fib(n) = fib(n-1) + fib(n-2)

Deret: 0, 1, 1, 2, 3, 5, 8, 13, 21, ...
```

**Implementasi:**
```cpp
#include <iostream>
using namespace std;

int fibonacci(int n) {
    // BASE CASE (2 kondisi!)
    if (n == 0) return 0;
    if (n == 1) return 1;
    
    // RECURSIVE CASE
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    cout << "fib(6) = " << fibonacci(6) << endl;
    // Output: fib(6) = 8
    return 0;
}
```

---

### **Trace Execution Fibonacci:**

```
                    fib(6)
                   /      \
              fib(5)      fib(4)
              /    \      /    \
         fib(4)  fib(3) fib(3) fib(2)
         /   \   /   \  /   \  /   \
    fib(3) fib(2) ... (terus bercabang)
```

**Tree Rekursi untuk fib(6):**
```
                       fib(6)=8
                      /        \
                 fib(5)=5      fib(4)=3
                /      \         /     \
           fib(4)=3  fib(3)=2  fib(3)=2  fib(2)=1
           /    \    /    \    /    \    /    \
      fib(3) fib(2) fib(2) fib(1) ... (dst)
```

**⚠️ Warning:** Banyak perhitungan berulang! Tidak efisien untuk n besar.

---

### **Fibonacci: Perbandingan Efisiensi**

**Rekursif (Sederhana tapi LAMBAT):**
```cpp
int fib(int n) {
    if (n <= 1) return n;
    return fib(n-1) + fib(n-2);  // Banyak perhitungan berulang
}
// Time: O(2^n) - Sangat lambat!
```

**Iteratif (Lebih cepat):**
```cpp
int fib(int n) {
    if (n <= 1) return n;
    int a = 0, b = 1, c;
    for (int i = 2; i <= n; i++) {
        c = a + b;
        a = b;
        b = c;
    }
    return b;
}
// Time: O(n) - Jauh lebih cepat!
```

---

---

# REKURSI VS ITERASI
## Kapan Pakai & Best Practices

---

### **Tabel Perbandingan:**

| Aspek | Rekursi | Iterasi (Loop) |
|-------|---------|----------------|
| **Readability** | ✅ Lebih elegant & jelas | ⚠️ Kadang lebih panjang |
| **Performance** | ❌ Lebih lambat (overhead) | ✅ Lebih cepat |
| **Memory** | ❌ Gunakan stack (bisa overflow) | ✅ Minimal memory |
| **Complexity** | ✅ Simple untuk masalah rekursif | ⚠️ Bisa kompleks |
| **Debugging** | ❌ Lebih susah di-debug | ✅ Lebih mudah di-debug |

---

### **Kapan Pakai Rekursi:**

**✅ GUNAKAN Rekursi ketika:**

**1. Masalah Naturally Recursive**
```cpp
// Tree traversal
void printTree(Node* node) {
    if (node == NULL) return;
    cout << node->data;
    printTree(node->left);   // Rekursi kiri
    printTree(node->right);  // Rekursi kanan
}
```

**2. Divide & Conquer**
```cpp
// Binary search, merge sort, quick sort
int binarySearch(int arr[], int low, int high, int target) {
    if (low > high) return -1;
    int mid = (low + high) / 2;
    if (arr[mid] == target) return mid;
    if (arr[mid] > target) 
        return binarySearch(arr, low, mid-1, target);
    else 
        return binarySearch(arr, mid+1, high, target);
}
```

**3. Matematika Rekursif**
```cpp
// Faktorial, Fibonacci, GCD, Power
int power(int base, int exp) {
    if (exp == 0) return 1;
    return base * power(base, exp - 1);
}
```

**4. Backtracking**
```cpp
// Maze solving, N-Queens, Sudoku solver
```

---

### **Kapan Pakai Iterasi:**

**✅ GUNAKAN Iterasi ketika:**

**1. Performance Critical**
- Aplikasi real-time
- Data sangat besar
- Loop sederhana

**2. Stack Overflow Risk**
- Input bisa sangat besar
- Deep recursion

**3. Mudah Diiterasi**
```cpp
// Sum array - lebih simple dengan loop
int sum(int arr[], int n) {
    int total = 0;
    for (int i = 0; i < n; i++) {
        total += arr[i];
    }
    return total;
}
```

---

### **Best Practices:**

**1. Selalu Ada Base Case**
```cpp
int fungsi(int n) {
    if (n <= 0) return 0;  // ✅ Base case jelas
    return n + fungsi(n - 1);
}
```

**2. Pastikan Menuju Base Case**
```cpp
// ✅ BENAR: n berkurang
int countdown(int n) {
    if (n == 0) return;
    cout << n;
    countdown(n - 1);  // Menuju 0
}

// ❌ SALAH: n bertambah
int salah(int n) {
    if (n == 0) return;
    cout << n;
    salah(n + 1);  // Menjauhi 0!
}
```

**3. Batasi Kedalaman**
```cpp
int fungsi(int n, int depth = 0) {
    if (depth > 1000) {  // Safety limit
        cout << "Too deep!" << endl;
        return 0;
    }
    // ...
}
```

**4. Pertimbangkan Memoization untuk Fibonacci**
```cpp
int memo[100] = {0};

int fib(int n) {
    if (n <= 1) return n;
    if (memo[n] != 0) return memo[n];  // Sudah dihitung
    memo[n] = fib(n-1) + fib(n-2);     // Simpan hasil
    return memo[n];
}
// Dari O(2^n) jadi O(n)!
```

---

### **Common Mistakes:**

**❌ ERROR 1: Lupa Base Case**
```cpp
void infinite(int n) {
    cout << n;
    infinite(n - 1);  // Tidak pernah berhenti!
}
```

**❌ ERROR 2: Base Case Salah**
```cpp
int factorial(int n) {
    if (n == 0) return 0;  // ❌ SALAH! Harus return 1
    return n * factorial(n - 1);
}
```

**❌ ERROR 3: Tidak Menuju Base Case**
```cpp
void salah(int n) {
    if (n == 100) return;
    salah(n + 1);  // Jika n > 100, tidak akan berhenti!
}
```

**❌ ERROR 4: Multiple Recursion Tanpa Memoization**
```cpp
// Fibonacci murni sangat lambat untuk n besar
int fib(int n) {
    if (n <= 1) return n;
    return fib(n-1) + fib(n-2);  // Banyak kalkulasi berulang
}
// fib(50) bisa memakan waktu sangat lama!
```

---

### **Checklist Rekursi:**

```
✅ Ada base case yang jelas
✅ Recursive case menuju base case
✅ Input mengecil di setiap rekursi
✅ Tidak terlalu dalam (< 1000 calls)
✅ Pertimbangkan alternatif iteratif
✅ Gunakan memoization jika banyak perhitungan berulang
```

---

### **Tips Debugging Rekursi:**

```cpp
int faktorial(int n, int level = 0) {
    // Print untuk trace
    for (int i = 0; i < level; i++) cout << "  ";
    cout << "faktorial(" << n << ")" << endl;
    
    if (n <= 1) return 1;
    int result = n * faktorial(n - 1, level + 1);
    
    for (int i = 0; i < level; i++) cout << "  ";
    cout << "return " << result << endl;
    
    return result;
}
```

**Output untuk faktorial(5):**
```
faktorial(5)
  faktorial(4)
    faktorial(3)
      faktorial(2)
        faktorial(1)
        return 1
      return 2
    return 6
  return 24
return 120
```

---

### 🎯 **Transisi:**

> Recursive Functions: **Fungsi memanggil dirinya sendiri**  
> Selanjutnya: **Static Variables** - variabel yang persistent! 🚀

---
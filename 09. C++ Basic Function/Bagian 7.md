# BAGIAN 7: CONTOH LENGKAP & BEST PRACTICES

## Pengenalan Pemrograman - Pekan 9

---

---

# PROGRAM LENGKAP DENGAN FUNGSI

## Studi Kasus: Sistem Perhitungan Nilai Mahasiswa

### **Deskripsi Program:**
Program untuk menghitung nilai akhir mahasiswa berdasarkan:
- Nilai UTS (30%)
- Nilai UAS (40%)
- Nilai Tugas (20%)
- Nilai Kehadiran (10%)

Program juga menampilkan grade dan status kelulusan.

---

## Kode Program Lengkap:

```cpp
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

// ========================================
// FUNCTION PROTOTYPES
// ========================================
float hitungNilaiAkhir(float uts, float uas, float tugas, float kehadiran);
char tentukanGrade(float nilaiAkhir);
string tentukanStatus(char grade);
void tampilkanHeader();
void tampilkanGaris(int panjang);
float inputNilai(string komponen, float nilaiMin, float nilaiMax);
void tampilkanHasil(string nama, string nim, float nilaiAkhir, 
                    char grade, string status);

// ========================================
// MAIN PROGRAM
// ========================================
int main() {
    string nama, nim;
    float uts, uas, tugas, kehadiran;
    
    // Tampilkan header
    tampilkanHeader();
    
    // Input data mahasiswa
    cout << "Masukkan Nama Mahasiswa: ";
    getline(cin, nama);
    cout << "Masukkan NIM: ";
    getline(cin, nim);
    
    tampilkanGaris(50);
    
    // Input nilai dengan validasi
    uts = inputNilai("UTS", 0, 100);
    uas = inputNilai("UAS", 0, 100);
    tugas = inputNilai("Tugas", 0, 100);
    kehadiran = inputNilai("Kehadiran", 0, 100);
    
    tampilkanGaris(50);
    
    // Proses perhitungan
    float nilaiAkhir = hitungNilaiAkhir(uts, uas, tugas, kehadiran);
    char grade = tentukanGrade(nilaiAkhir);
    string status = tentukanStatus(grade);
    
    // Tampilkan hasil
    tampilkanHasil(nama, nim, nilaiAkhir, grade, status);
    
    return 0;
}

// ========================================
// FUNCTION IMPLEMENTATIONS
// ========================================

/*
 * Fungsi menghitung nilai akhir berdasarkan bobot
 * Parameter:
 *   - uts: nilai UTS (0-100)
 *   - uas: nilai UAS (0-100)
 *   - tugas: nilai Tugas (0-100)
 *   - kehadiran: nilai Kehadiran (0-100)
 * Return: nilai akhir (0-100)
 * Bobot: UTS=30%, UAS=40%, Tugas=20%, Kehadiran=10%
 */
float hitungNilaiAkhir(float uts, float uas, float tugas, float kehadiran) {
    float nilaiAkhir = (uts * 0.3) + (uas * 0.4) + 
                       (tugas * 0.2) + (kehadiran * 0.1);
    return nilaiAkhir;
}

/*
 * Fungsi menentukan grade berdasarkan nilai akhir
 * Parameter: nilaiAkhir (0-100)
 * Return: grade (A/B+/B/C+/C/D/E)
 */
char tentukanGrade(float nilaiAkhir) {
    if (nilaiAkhir >= 85) {
        return 'A';
    } else if (nilaiAkhir >= 80) {
        return 'B';  // B+ bisa direpresentasikan dengan string nanti
    } else if (nilaiAkhir >= 70) {
        return 'B';
    } else if (nilaiAkhir >= 65) {
        return 'C';  // C+
    } else if (nilaiAkhir >= 60) {
        return 'C';
    } else if (nilaiAkhir >= 50) {
        return 'D';
    } else {
        return 'E';
    }
}

/*
 * Fungsi menentukan status kelulusan berdasarkan grade
 * Parameter: grade (A/B/C/D/E)
 * Return: status ("LULUS" atau "TIDAK LULUS")
 */
string tentukanStatus(char grade) {
    if (grade == 'D' || grade == 'E') {
        return "TIDAK LULUS";
    } else {
        return "LULUS";
    }
}

/*
 * Fungsi menampilkan header program
 */
void tampilkanHeader() {
    tampilkanGaris(50);
    cout << "  SISTEM PERHITUNGAN NILAI MAHASISWA  " << endl;
    cout << "     Fakultas Ilmu Komputer - UMI     " << endl;
    tampilkanGaris(50);
}

/*
 * Fungsi menampilkan garis pemisah
 * Parameter: panjang - panjang garis
 */
void tampilkanGaris(int panjang) {
    for (int i = 0; i < panjang; i++) {
        cout << "=";
    }
    cout << endl;
}

/*
 * Fungsi input nilai dengan validasi
 * Parameter:
 *   - komponen: nama komponen nilai (misal: "UTS")
 *   - nilaiMin: nilai minimum yang valid
 *   - nilaiMax: nilai maximum yang valid
 * Return: nilai yang valid
 */
float inputNilai(string komponen, float nilaiMin, float nilaiMax) {
    float nilai;
    
    do {
        cout << "Masukkan nilai " << komponen << " (0-100): ";
        cin >> nilai;
        
        if (nilai < nilaiMin || nilai > nilaiMax) {
            cout << "Error: Nilai harus antara " << nilaiMin 
                 << " dan " << nilaiMax << "!" << endl;
        }
    } while (nilai < nilaiMin || nilai > nilaiMax);
    
    return nilai;
}

/*
 * Fungsi menampilkan hasil perhitungan
 * Parameter:
 *   - nama: nama mahasiswa
 *   - nim: NIM mahasiswa
 *   - nilaiAkhir: nilai akhir yang sudah dihitung
 *   - grade: grade yang sudah ditentukan
 *   - status: status kelulusan
 */
void tampilkanHasil(string nama, string nim, float nilaiAkhir, 
                    char grade, string status) {
    cout << "\n";
    tampilkanGaris(50);
    cout << "           HASIL PERHITUNGAN           " << endl;
    tampilkanGaris(50);
    cout << "Nama           : " << nama << endl;
    cout << "NIM            : " << nim << endl;
    cout << fixed << setprecision(2);
    cout << "Nilai Akhir    : " << nilaiAkhir << endl;
    cout << "Grade          : " << grade << endl;
    cout << "Status         : " << status << endl;
    tampilkanGaris(50);
}
```

---

## Analisis Program:

### **Struktur Program:**

```
1. PROTOTYPES (8 fungsi)
   ├─ hitungNilaiAkhir()      - Perhitungan
   ├─ tentukanGrade()         - Konversi nilai ke grade
   ├─ tentukanStatus()        - Status kelulusan
   ├─ tampilkanHeader()       - Display header
   ├─ tampilkanGaris()        - Display garis
   ├─ inputNilai()            - Input dengan validasi
   └─ tampilkanHasil()        - Display hasil

2. MAIN PROGRAM
   ├─ Input data
   ├─ Proses perhitungan
   └─ Output hasil

3. IMPLEMENTATIONS
   └─ Detail semua fungsi
```

---

## Karakteristik Program yang Baik:

### **✅ 1. Modular**
- Setiap fungsi punya tugas spesifik
- Tidak ada fungsi yang terlalu panjang
- Mudah dipahami dan di-maintain

### **✅ 2. Reusable**
- Fungsi `tampilkanGaris()` dapat dipakai berkali-kali
- Fungsi `inputNilai()` dapat dipakai untuk berbagai input
- Fungsi bisa dipakai di program lain

### **✅ 3. Readable**
- Nama fungsi deskriptif
- Komentar yang jelas
- Struktur yang terorganisir

### **✅ 4. Maintainable**
- Jika perlu ubah perhitungan, cukup ubah satu fungsi
- Jika perlu ubah tampilan, cukup ubah fungsi display
- Tidak perlu ubah banyak tempat

### **✅ 5. Validated**
- Input divalidasi dengan fungsi khusus
- Mencegah error karena input tidak valid
- User-friendly

---

## Contoh Output Program:

```
==================================================
  SISTEM PERHITUNGAN NILAI MAHASISWA  
     Fakultas Ilmu Komputer - UMI     
==================================================
Masukkan Nama Mahasiswa: Budi Santoso
Masukkan NIM: 105220001
==================================================
Masukkan nilai UTS (0-100): 85
Masukkan nilai UAS (0-100): 90
Masukkan nilai Tugas (0-100): 88
Masukkan nilai Kehadiran (0-100): 95
==================================================

==================================================
           HASIL PERHITUNGAN           
==================================================
Nama           : Budi Santoso
NIM            : 105220001
Nilai Akhir    : 88.05
Grade          : A
Status         : LULUS
==================================================
```

---

---

# TRACE EXECUTION PROGRAM

## Alur Eksekusi Program:

### **Untuk Input:**
- UTS = 85
- UAS = 90
- Tugas = 88
- Kehadiran = 95

---

## Step-by-Step Execution:

### **STEP 1: Program Dimulai**
```cpp
int main() {
    // Deklarasi variabel
    string nama, nim;
    float uts, uas, tugas, kehadiran;
```

**Memory:**
```
┌─────────────────────────┐
│ main()                  │
│ nama = ""               │
│ nim = ""                │
│ uts = 0.0               │
│ uas = 0.0               │
│ tugas = 0.0             │
│ kehadiran = 0.0         │
└─────────────────────────┘
```

---

### **STEP 2: Panggil tampilkanHeader()**
```cpp
tampilkanHeader();
```

**Eksekusi:**
1. Masuk ke fungsi `tampilkanHeader()`
2. Fungsi memanggil `tampilkanGaris(50)`
3. `tampilkanGaris()` mencetak 50 karakter `=`
4. Cetak judul program
5. Panggil lagi `tampilkanGaris(50)`
6. Return ke main()

**Output:**
```
==================================================
  SISTEM PERHITUNGAN NILAI MAHASISWA  
     Fakultas Ilmu Komputer - UMI     
==================================================
```

---

### **STEP 3: Input Data Mahasiswa**
```cpp
cout << "Masukkan Nama Mahasiswa: ";
getline(cin, nama);
cout << "Masukkan NIM: ";
getline(cin, nim);
```

**Memory setelah input:**
```
┌─────────────────────────┐
│ main()                  │
│ nama = "Budi Santoso"   │
│ nim = "105220001"       │
│ uts = 0.0               │
│ uas = 0.0               │
│ tugas = 0.0             │
│ kehadiran = 0.0         │
└─────────────────────────┘
```

---

### **STEP 4: Input Nilai UTS**
```cpp
uts = inputNilai("UTS", 0, 100);
```

**Eksekusi `inputNilai()`:**
1. Parameter diterima:
   - komponen = "UTS"
   - nilaiMin = 0
   - nilaiMax = 100
2. Prompt: "Masukkan nilai UTS (0-100): "
3. User input: 85
4. Validasi: 85 >= 0 dan 85 <= 100 ✓
5. Return 85

**Memory:**
```
┌─────────────────────────┐
│ main()                  │
│ uts = 85.0              │ ← Terisi
└─────────────────────────┘
```

---

### **STEP 5-7: Input UAS, Tugas, Kehadiran**
(Proses sama seperti STEP 4)

**Memory setelah semua input:**
```
┌─────────────────────────┐
│ main()                  │
│ nama = "Budi Santoso"   │
│ nim = "105220001"       │
│ uts = 85.0              │
│ uas = 90.0              │
│ tugas = 88.0            │
│ kehadiran = 95.0        │
└─────────────────────────┘
```

---

### **STEP 8: Hitung Nilai Akhir**
```cpp
float nilaiAkhir = hitungNilaiAkhir(uts, uas, tugas, kehadiran);
```

**Eksekusi `hitungNilaiAkhir()`:**

1. **Parameter diterima:**
   ```
   uts = 85.0
   uas = 90.0
   tugas = 88.0
   kehadiran = 95.0
   ```

2. **Perhitungan:**
   ```
   nilaiAkhir = (uts × 0.3) + (uas × 0.4) + (tugas × 0.2) + (kehadiran × 0.1)
   nilaiAkhir = (85 × 0.3) + (90 × 0.4) + (88 × 0.2) + (95 × 0.1)
   nilaiAkhir = 25.5 + 36.0 + 17.6 + 9.5
   nilaiAkhir = 88.6
   ```

3. **Return 88.6**

**Memory:**
```
┌─────────────────────────┐
│ main()                  │
│ nilaiAkhir = 88.6       │ ← Variabel baru
└─────────────────────────┘
```

---

### **STEP 9: Tentukan Grade**
```cpp
char grade = tentukanGrade(nilaiAkhir);
```

**Eksekusi `tentukanGrade()`:**

1. **Parameter:** nilaiAkhir = 88.6
2. **Evaluasi kondisi:**
   ```
   if (88.6 >= 85)  → TRUE!
       return 'A';
   ```
3. **Return 'A'**

**Memory:**
```
┌─────────────────────────┐
│ main()                  │
│ grade = 'A'             │ ← Variabel baru
└─────────────────────────┘
```

---

### **STEP 10: Tentukan Status**
```cpp
string status = tentukanStatus(grade);
```

**Eksekusi `tentukanStatus()`:**

1. **Parameter:** grade = 'A'
2. **Evaluasi kondisi:**
   ```
   if (grade == 'D' || grade == 'E')  → FALSE
   else
       return "LULUS";  ← Eksekusi ini
   ```
3. **Return "LULUS"**

**Memory:**
```
┌─────────────────────────┐
│ main()                  │
│ status = "LULUS"        │ ← Variabel baru
└─────────────────────────┘
```

---

### **STEP 11: Tampilkan Hasil**
```cpp
tampilkanHasil(nama, nim, nilaiAkhir, grade, status);
```

**Eksekusi `tampilkanHasil()`:**

1. **Parameter diterima:**
   ```
   nama = "Budi Santoso"
   nim = "105220001"
   nilaiAkhir = 88.6
   grade = 'A'
   status = "LULUS"
   ```

2. **Proses tampilan:**
   - Cetak garis pemisah
   - Cetak header "HASIL PERHITUNGAN"
   - Cetak semua data mahasiswa
   - Cetak garis pemisah

3. **Return ke main()**

---

### **STEP 12: Program Selesai**
```cpp
return 0;
```

Program berakhir dengan sukses.

---

## Diagram Alur Lengkap:

```
main()
  │
  ├─→ tampilkanHeader()
  │     └─→ tampilkanGaris(50) × 2
  │
  ├─→ Input nama & nim
  │
  ├─→ inputNilai("UTS", 0, 100)     → return 85
  ├─→ inputNilai("UAS", 0, 100)     → return 90
  ├─→ inputNilai("Tugas", 0, 100)   → return 88
  ├─→ inputNilai("Kehadiran", 0, 100) → return 95
  │
  ├─→ hitungNilaiAkhir(85, 90, 88, 95) → return 88.6
  │
  ├─→ tentukanGrade(88.6)           → return 'A'
  │
  ├─→ tentukanStatus('A')           → return "LULUS"
  │
  ├─→ tampilkanHasil(...)
  │     └─→ tampilkanGaris(50) × 2
  │
  └─→ return 0
```

---

### 💡 **Poin Penting:**

> Perhatikan bagaimana setiap fungsi:
> 1. **Menerima** input (parameter)
> 2. **Memproses** data
> 3. **Mengembalikan** hasil (atau menampilkan)
> 4. **Return** ke pemanggil
> 
> Ini adalah flow normal eksekusi fungsi!

---

---

# BEST PRACTICES: NAMING CONVENTIONS

## Prinsip Penamaan yang Baik:

> **"Good naming is the foundation of clean code"**  
> Nama yang baik membuat kode lebih mudah dipahami tanpa perlu banyak komentar.

---

## 1. NAMA FUNGSI

### **Aturan Umum:**

#### **A. Gunakan Verb (Kata Kerja)**
Fungsi melakukan aksi, jadi gunakan kata kerja.

```cpp
// ✅ BAIK: Menggunakan verb
void hitungTotal()
void tampilkanMenu()
void simpanData()
void validasiInput()
void cetakLaporan()

// ❌ BURUK: Tidak jelas
void total()
void menu()
void data()
void input()
void laporan()
```

---

#### **B. Spesifik dan Deskriptif**

```cpp
// ✅ BAIK: Jelas apa yang dilakukan
float hitungLuasLingkaran(float radius)
bool cekEmailValid(string email)
void tampilkanDataMahasiswa(string nama, float ipk)

// ❌ BURUK: Terlalu umum
float hitung(float x)
bool cek(string s)
void tampilkan(string a, float b)
```

---

#### **C. Panjang yang Wajar**

```cpp
// ✅ BAIK: Panjang yang pas
void hitungRataRata()
void convertCelsiusToFahrenheit()

// ❌ TERLALU PENDEK: Tidak jelas
void calc()
void conv()

// ❌ TERLALU PANJANG: Susah dibaca
void hitungRataRataNilaiUjianAkhirSemesterMahasiswaTahunIni()
```

**Rekomendasi:** 2-4 kata untuk nama fungsi

---

#### **D. Konsisten dengan Convention**

**camelCase** (Direkomendasikan untuk C++)
```cpp
void hitungNilaiAkhir()
void tampilkanHasil()
int dapatkanInput()
```

**snake_case** (Alternatif)
```cpp
void hitung_nilai_akhir()
void tampilkan_hasil()
int dapatkan_input()
```

**PascalCase** (Untuk class/struct - nanti)
```cpp
void HitungNilaiAkhir()  // Biasanya untuk method di class
```

**⚠️ Pilih SATU style dan KONSISTEN di seluruh program!**

---

### **Pattern Penamaan Berdasarkan Fungsi:**

#### **1. Fungsi Perhitungan**
```cpp
// Pattern: hitung + Apa
int hitungTotal()
float hitungRataRata()
double hitungLuas()
float hitungDiskon()
```

#### **2. Fungsi Display/Output**
```cpp
// Pattern: tampilkan/cetak + Apa
void tampilkanMenu()
void cetakLaporan()
void tampilkanHasil()
void cetakStruk()
```

#### **3. Fungsi Input/Get**
```cpp
// Pattern: dapatkan/ambil/input + Apa
int dapatkanInput()
string ambilNama()
float inputNilai()
int getNilai()  // Alternatif dengan prefix 'get'
```

#### **4. Fungsi Validasi/Cek**
```cpp
// Pattern: cek/validasi + Apa atau is + Adjective
bool cekValid()
bool validasiEmail()
bool isPrima()
bool isGenap()
bool isPasswordKuat()
```

#### **5. Fungsi Konversi**
```cpp
// Pattern: convert + Dari + To + Tujuan
float convertCelsiusToFahrenheit()
int convertStringToInt()
string convertIntToString()

// Atau: dari + Ke + Tujuan
float celsiusKeFahrenheit()
```

#### **6. Fungsi Set (Mengubah Nilai)**
```cpp
// Pattern: set + Apa atau atur + Apa
void setNilai(int nilai)
void aturWarna(string warna)
void setDefault()
```

---

## 2. NAMA PARAMETER

### **Aturan Penamaan Parameter:**

#### **A. Deskriptif dan Relevan**

```cpp
// ✅ BAIK: Jelas maksud parameternya
float hitungLuas(float panjang, float lebar)
void tampilkanNilai(string namaSiswa, float nilai)
bool cekRange(int angka, int batasMin, int batasMax)

// ❌ BURUK: Tidak jelas
float hitungLuas(float x, float y)
void tampilkanNilai(string s, float n)
bool cekRange(int a, int b, int c)
```

---

#### **B. Singkat Tapi Jelas**

```cpp
// ✅ BAIK: Singkat dan jelas
int tambah(int angka1, int angka2)
float hitungBMI(float beratKg, float tinggiM)

// ❌ TERLALU PANJANG
int tambah(int angkaPertamaYangAkanDijumlahkan, 
           int angkaKeduaYangAkanDijumlahkan)
```

---

#### **C. Hindari Singkatan yang Ambigu**

```cpp
// ✅ BAIK: Jelas atau singkatan umum
void hitungGaji(int jamKerja, float upahPerJam)
float hitungBMI(float berat, float tinggi)  // BMI = singkatan umum

// ❌ BURUK: Singkatan tidak jelas
void hitungGaji(int jk, float uph)  // Apa itu jk dan uph?
float hitungX(float a, float b)
```

---

#### **D. Konsisten dalam Satu Fungsi**

```cpp
// ✅ BAIK: Konsisten menggunakan bahasa Indonesia
void hitungNilai(float uts, float uas, float tugas)

// ✅ BAIK: Konsisten menggunakan bahasa Inggris
void calculateScore(float midterm, float final, float assignment)

// ❌ BURUK: Campur bahasa
void hitungNilai(float uts, float final, float tugas)
```

---

## 3. NAMA VARIABEL LOKAL

### **Aturan Penamaan Variabel:**

#### **A. Meaningful Names**

```cpp
// ✅ BAIK: Nama yang bermakna
int jumlahSiswa = 30;
float totalHarga = 150000;
string namaLengkap = "Budi Santoso";

// ❌ BURUK: Nama tidak bermakna
int x = 30;
float y = 150000;
string s = "Budi Santoso";
```

---

#### **B. Hindari Nama Single-Letter (Kecuali Loop)**

```cpp
// ✅ BAIK untuk loop counter
for (int i = 0; i < 10; i++) { ... }
for (int j = 0; j < 5; j++) { ... }

// ❌ BURUK untuk variabel data
int a = 10;  // Apa itu 'a'?
float b = 3.14;  // Apa itu 'b'?

// ✅ BAIK untuk variabel data
int jumlahMahasiswa = 10;
float pi = 3.14;
```

---

#### **C. Boolean Variables**

```cpp
// ✅ BAIK: Gunakan is, has, can, should
bool isValid = true;
bool hasError = false;
bool canAccess = true;
bool shouldContinue = false;

// ❌ BURUK: Tidak jelas
bool valid = true;
bool error = false;
```

---

## 4. CONTOH PROGRAM DENGAN PENAMAAN YANG BAIK

```cpp
#include <iostream>
using namespace std;

// Function prototypes dengan nama yang baik
float hitungLuasLingkaran(float jariJari);
bool isPositif(int angka);
void tampilkanPesan(string pesan);
int dapatkanInputUser();

int main() {
    // Variabel dengan nama yang bermakna
    int pilihanUser;
    float radiusLingkaran;
    float luasLingkaran;
    
    // Input dengan nama yang jelas
    cout << "Pilih menu (1-3): ";
    pilihanUser = dapatkanInputUser();
    
    if (pilihanUser == 1) {
        cout << "Masukkan jari-jari: ";
        cin >> radiusLingkaran;
        
        // Validasi dengan fungsi bernama jelas
        if (isPositif(radiusLingkaran)) {
            luasLingkaran = hitungLuasLingkaran(radiusLingkaran);
            cout << "Luas: " << luasLingkaran << endl;
        } else {
            tampilkanPesan("Error: Jari-jari harus positif!");
        }
    }
    
    return 0;
}

// Implementasi dengan nama parameter yang jelas
float hitungLuasLingkaran(float jariJari) {
    const float PI = 3.14159;
    float luas = PI * jariJari * jariJari;
    return luas;
}

bool isPositif(int angka) {
    return (angka > 0);
}

void tampilkanPesan(string pesan) {
    cout << pesan << endl;
}

int dapatkanInputUser() {
    int input;
    cin >> input;
    return input;
}
```

---

### 📝 **Checklist Penamaan yang Baik:**

```
✅ Nama fungsi menggunakan kata kerja
✅ Nama deskriptif (tidak terlalu singkat)
✅ Nama tidak terlalu panjang (2-4 kata)
✅ Konsisten dengan naming convention
✅ Parameter bermakna dan relevan
✅ Variabel boolean menggunakan is/has/can
✅ Hindari singkatan yang ambigu
✅ Konsisten dalam satu program
```

---

### 💡 **Golden Rule:**

> **"Code is read more often than it is written"**
> 
> Tulis nama yang membuat orang lain (dan diri sendiri nanti) mudah memahami kode tanpa perlu banyak bertanya.

---

---

# BEST PRACTICES: FUNCTION DESIGN

## Prinsip Desain Fungsi yang Baik:

> **"A function should do one thing, do it well, and do it only."**  
> — Unix Philosophy

---

## 1. SINGLE RESPONSIBILITY PRINCIPLE

### **Konsep:**
> Satu fungsi hanya melakukan **SATU tugas spesifik**.

---

### **❌ BURUK: Fungsi Melakukan Banyak Hal**

```cpp
// Fungsi ini melakukan TERLALU BANYAK hal:
// 1. Input data
// 2. Validasi
// 3. Perhitungan
// 4. Output
void prosesNilai() {
    float uts, uas;
    
    // Input
    cout << "UTS: ";
    cin >> uts;
    cout << "UAS: ";
    cin >> uas;
    
    // Validasi
    if (uts < 0 || uts > 100) {
        cout << "Error!" << endl;
        return;
    }
    
    // Perhitungan
    float rataRata = (uts + uas) / 2.0;
    
    // Output
    cout << "Rata-rata: " << rataRata << endl;
}
```

**Masalah:**
- Sulit di-test
- Sulit di-reuse
- Sulit di-maintain
- Jika ada bug, susah mencari di bagian mana

---

### **✅ BAIK: Pisahkan Menjadi Fungsi Terpisah**

```cpp
// Setiap fungsi punya 1 tanggung jawab

// 1. Input (hanya untuk input)
float inputNilai(string komponen) {
    float nilai;
    cout << komponen << ": ";
    cin >> nilai;
    return nilai;
}

// 2. Validasi (hanya untuk validasi)
bool isNilaiValid(float nilai) {
    return (nilai >= 0 && nilai <= 100);
}

// 3. Perhitungan (hanya untuk hitung)
float hitungRataRata(float nilai1, float nilai2) {
    return (nilai1 + nilai2) / 2.0;
}

// 4. Output (hanya untuk output)
void tampilkanRataRata(float rataRata) {
    cout << "Rata-rata: " << rataRata << endl;
}

// Main orchestrates (mengatur)
int main() {
    float uts = inputNilai("UTS");
    float uas = inputNilai("UAS");
    
    if (isNilaiValid(uts) && isNilaiValid(uas)) {
        float rataRata = hitungRataRata(uts, uas);
        tampilkanRataRata(rataRata);
    } else {
        cout << "Error: Nilai tidak valid!" << endl;
    }
    
    return 0;
}
```

**Keuntungan:**
- ✅ Mudah di-test (test setiap fungsi terpisah)
- ✅ Reusable (fungsi dapat dipakai di tempat lain)
- ✅ Mudah di-maintain (jika ada bug, tahu di fungsi mana)
- ✅ Lebih readable

---

## 2. FUNCTION LENGTH (Panjang Fungsi)

### **Aturan Umum:**
> Fungsi tidak boleh **terlalu panjang**. Idealnya **10-30 baris**.

---

### **❌ BURUK: Fungsi Terlalu Panjang**

```cpp
void prosesTransaksi() {
    // 100+ baris kode di sini!
    // Input data
    // Validasi
    // Perhitungan diskon
    // Perhitungan pajak
    // Perhitungan total
    // Update stok
    // Cetak struk
    // Simpan ke database
    // Kirim email
    // Log transaksi
    // ... dan seterusnya
}
```

**Masalah:**
- Sangat sulit dipahami
- Sulit di-debug
- Tidak reusable
- Scroll terus!

---

### **✅ BAIK: Pecah Menjadi Fungsi Kecil**

```cpp
float inputHarga() { /* 3-5 baris */ }
float hitungDiskon(float harga) { /* 3-5 baris */ }
float hitungPajak(float harga) { /* 3-5 baris */ }
float hitungTotal(float harga, float diskon, float pajak) { /* 2-3 baris */ }
void updateStok(int idBarang, int jumlah) { /* 5-10 baris */ }
void cetakStruk(float total) { /* 10-15 baris */ }
void simpanTransaksi(float total) { /* 5-10 baris */ }

void prosesTransaksi() {
    // Fungsi ini hanya orchestration (15-20 baris)
    float harga = inputHarga();
    float diskon = hitungDiskon(harga);
    float pajak = hitungPajak(harga);
    float total = hitungTotal(harga, diskon, pajak);
    
    updateStok(idBarang, jumlah);
    cetakStruk(total);
    simpanTransaksi(total);
}
```

**Keuntungan:**
- ✅ Mudah dipahami
- ✅ Setiap fungsi fokus
- ✅ Mudah di-test dan di-debug

---

## 3. AVOID SIDE EFFECTS

### **Konsep:**
> Fungsi **tidak boleh** mengubah hal-hal yang tidak berhubungan dengan tugasnya.

---

### **❌ BURUK: Fungsi dengan Side Effects**

```cpp
int totalPembelian = 0;  // Global variable

// Fungsi ini punya SIDE EFFECT
int hitungHarga(int jumlah, int harga) {
    int total = jumlah * harga;
    
    // Side effect: mengubah variabel global!
    totalPembelian += total;  // ← BURUK!
    
    return total;
}
```

**Masalah:**
- Fungsi mengubah state global
- Tidak predictable (hasil tergantung state)
- Sulit di-test
- Bisa menyebabkan bug yang sulit dilacak

---

### **✅ BAIK: Fungsi Pure (Tanpa Side Effects)**

```cpp
// Fungsi pure: hanya menghitung dan return
int hitungHarga(int jumlah, int harga) {
    return jumlah * harga;
}

int main() {
    int totalPembelian = 0;
    
    // Update total secara eksplisit
    int harga1 = hitungHarga(5, 10000);
    totalPembelian += harga1;
    
    int harga2 = hitungHarga(3, 15000);
    totalPembelian += harga2;
    
    // Jelas bahwa totalPembelian diubah
}
```

**Keuntungan:**
- ✅ Predictable (input sama → output sama)
- ✅ Mudah di-test
- ✅ Tidak ada surprise

---

## 4. PARAMETER COUNT (Jumlah Parameter)

### **Aturan Umum:**
> Maksimal **3-5 parameter**. Jika lebih, pertimbangkan restructure.

---

### **❌ TERLALU BANYAK: Sulit Diingat**

```cpp
void buatMahasiswa(string nama, string nim, string jurusan, 
                   int semester, float ipk, string alamat, 
                   string telp, string email, int umur,
                   string kotaAsal) {
    // 10 parameter! Susah diingat urutannya!
}

// Pemanggilan: mudah tertukar urutan
buatMahasiswa("Budi", "105", "IF", 5, 3.5, 
              "Jl. ABC", "081234", "budi@mail.com", 
              20, "Makassar");
// Urutan telp dan email bisa tertukar!
```

---

### **✅ SOLUSI 1: Kelompokkan Data (Struct)**

```cpp
struct Mahasiswa {
    string nama;
    string nim;
    string jurusan;
    int semester;
    float ipk;
    // ... data lainnya
};

// Hanya 1 parameter!
void tampilkanMahasiswa(Mahasiswa mhs) {
    cout << mhs.nama << endl;
    // ...
}
```

---

### **✅ SOLUSI 2: Pecah Fungsi**

```cpp
// Alih-alih 1 fungsi dengan banyak parameter:
void prosesLengkap(int a, int b, int c, int d, int e) { }

// Pecah menjadi beberapa fungsi kecil:
void prosesDataUtama(int a, int b) { }
void prosesDataTambahan(int c, int d) { }
void finalisasi(int e) { }
```

---

## 5. RETURN EARLY

### **Konsep:**
> Return **segera** jika kondisi tertentu terpenuhi. Hindari nested if yang dalam.

---

### **❌ BURUK: Nested If yang Dalam**

```cpp
bool cekAksesUser(string username, string password, bool isActive) {
    if (username != "") {
        if (password.length() >= 8) {
            if (isActive) {
                return true;
            } else {
                return false;
            }
        } else {
            return false;
        }
    } else {
        return false;
    }
}
```

---

### **✅ BAIK: Return Early (Guard Clauses)**

```cpp
bool cekAksesUser(string username, string password, bool isActive) {
    // Return early jika gagal validasi
    if (username == "") {
        return false;
    }
    
    if (password.length() < 8) {
        return false;
    }
    
    if (!isActive) {
        return false;
    }
    
    // Jika sampai sini, semua valid
    return true;
}
```

**Keuntungan:**
- ✅ Lebih mudah dibaca
- ✅ Tidak ada nested if dalam
- ✅ Logika lebih jelas

---

## 6. DESCRIPTIVE HELPER FUNCTIONS

### **Gunakan Fungsi Helper untuk Klarifikasi:**

```cpp
// ❌ BURUK: Logika kompleks langsung di kode
if (nilai >= 80 && nilai <= 100 && kehadiran >= 75 && tugas >= 70) {
    // ...
}

// ✅ BAIK: Extract ke fungsi dengan nama deskriptif
bool memenuhuSyaratLulus(float nilai, float kehadiran, float tugas) {
    return (nilai >= 80 && nilai <= 100 && 
            kehadiran >= 75 && tugas >= 70);
}

// Penggunaan:
if (memenuhuSyaratLulus(nilai, kehadiran, tugas)) {
    // Lebih jelas maksudnya!
}
```

---

### 📝 **Checklist Function Design:**

```
✅ Satu fungsi = satu tanggung jawab
✅ Panjang fungsi <= 30 baris
✅ Hindari side effects
✅ Parameter maksimal 3-5
✅ Return early untuk validasi
✅ Gunakan helper functions untuk klarifikasi
✅ Nama fungsi deskriptif
✅ Fungsi dapat di-test secara independen
```

---

---

# DOKUMENTASI FUNGSI

## Mengapa Dokumentasi Penting?

> **"Code tells you HOW, comments tell you WHY"**

---

## Format Dokumentasi Fungsi:

```cpp
/*
 * [Deskripsi singkat fungsi]
 * 
 * Parameter:
 *   - nama_param1: [deskripsi param1]
 *   - nama_param2: [deskripsi param2]
 * 
 * Return: [deskripsi return value]
 * 
 * [Informasi tambahan jika perlu]
 */
```

---

## Contoh Dokumentasi yang Baik:

### **Contoh 1: Fungsi Perhitungan**

```cpp
/*
 * Menghitung luas lingkaran berdasarkan jari-jari
 * 
 * Parameter:
 *   - jariJari: jari-jari lingkaran dalam satuan cm (harus > 0)
 * 
 * Return: luas lingkaran dalam satuan cm² (float)
 * 
 * Rumus: Luas = π × r²
 * Menggunakan konstanta PI = 3.14159
 */
float hitungLuasLingkaran(float jariJari) {
    const float PI = 3.14159;
    return PI * jariJari * jariJari;
}
```

---

### **Contoh 2: Fungsi Validasi**

```cpp
/*
 * Validasi apakah email memiliki format yang benar
 * 
 * Parameter:
 *   - email: string email yang akan divalidasi
 * 
 * Return: 
 *   - true jika email valid (mengandung '@' dan '.')
 *   - false jika email tidak valid
 * 
 * Catatan: Validasi ini sederhana, hanya mengecek
 * keberadaan '@' dan '.' tanpa mengecek posisi atau pattern lengkap
 */
bool isEmailValid(string email) {
    bool hasAt = (email.find('@') != string::npos);
    bool hasDot = (email.find('.') != string::npos);
    return (hasAt && hasDot);
}
```

---

### **Contoh 3: Fungsi dengan Kondisi Khusus**

```cpp
/*
 * Menghitung pembagian dua bilangan dengan penanganan error
 * 
 * Parameter:
 *   - pembilang: bilangan yang akan dibagi
 *   - penyebut: bilangan pembagi
 * 
 * Return: hasil pembagian (float)
 * 
 * Error Handling:
 *   - Jika penyebut = 0, akan print error dan return 0
 *   - Hasil selalu dalam bentuk float meski input int
 * 
 * Contoh:
 *   bagi(10, 2) → 5.0
 *   bagi(10, 0) → print error, return 0
 */
float bagi(int pembilang, int penyebut) {
    if (penyebut == 0) {
        cout << "Error: Tidak bisa dibagi nol!" << endl;
        return 0;
    }
    return (float)pembilang / penyebut;
}
```

---

### **Contoh 4: Fungsi Void dengan Side Effects**

```cpp
/*
 * Menampilkan tabel perkalian hingga batas tertentu
 * 
 * Parameter:
 *   - angka: angka dasar untuk tabel perkalian
 *   - batas: batas maksimal perkalian
 * 
 * Return: void (tidak mengembalikan nilai)
 * 
 * Output: Mencetak ke console tabel perkalian
 * Format output: "angka x i = hasil"
 * 
 * Contoh:
 *   cetakTabelPerkalian(5, 3) akan output:
 *   5 x 1 = 5
 *   5 x 2 = 10
 *   5 x 3 = 15
 */
void cetakTabelPerkalian(int angka, int batas) {
    for (int i = 1; i <= batas; i++) {
        cout << angka << " x " << i << " = " 
             << (angka * i) << endl;
    }
}
```

---

## Template Dokumentasi:

```cpp
/*
 * [DESKRIPSI SINGKAT SATU KALIMAT]
 * 
 * [Deskripsi detail jika perlu - opsional]
 * 
 * Parameter:
 *   - param1: [tipe] [deskripsi] [constraint jika ada]
 *   - param2: [tipe] [deskripsi] [constraint jika ada]
 * 
 * Return: [tipe] [deskripsi return value]
 * 
 * [BAGIAN OPSIONAL:]
 * Error Handling: [jika ada penanganan error]
 * Catatan: [informasi penting lainnya]
 * Contoh: [contoh penggunaan]
 * Complexity: [Big O notation - untuk advanced]
 */
```

---

## Kapan Harus Dokumentasi?

### **✅ WAJIB Dokumentasi:**
1. Fungsi yang digunakan oleh orang lain
2. Fungsi dengan logika kompleks
3. Fungsi dengan parameter yang tidak jelas
4. Fungsi dengan return value yang perlu penjelasan
5. Fungsi dengan error handling khusus

---

### **❓ OPSIONAL Dokumentasi:**
1. Fungsi yang sangat sederhana dan self-explanatory
2. Fungsi private yang hanya dipakai internal

---

### **Contoh Fungsi yang TIDAK Perlu Dokumentasi:**

```cpp
// Fungsi ini sudah self-explanatory
int tambah(int a, int b) {
    return a + b;
}

// Nama fungsi sudah menjelaskan semuanya
void cetakPesan(string pesan) {
    cout << pesan << endl;
}
```

---

## Inline Comments untuk Logika Kompleks:

```cpp
float hitungPajakProgresif(float penghasilan) {
    float pajak = 0;
    
    // Tarif 5% untuk penghasilan <= 50 juta
    if (penghasilan <= 50000000) {
        pajak = penghasilan * 0.05;
    }
    // Tarif 15% untuk penghasilan 50-250 juta
    else if (penghasilan <= 250000000) {
        pajak = (50000000 * 0.05) + 
                ((penghasilan - 50000000) * 0.15);
    }
    // Tarif 25% untuk penghasilan > 250 juta
    else {
        pajak = (50000000 * 0.05) + 
                (200000000 * 0.15) + 
                ((penghasilan - 250000000) * 0.25);
    }
    
    return pajak;
}
```

---

### 💡 **Best Practices Dokumentasi:**

1. **Tulis dokumentasi saat membuat fungsi** (bukan nanti)
2. **Update dokumentasi jika fungsi berubah**
3. **Jelaskan WHY, bukan HOW** (kode sudah jelaskan HOW)
4. **Gunakan bahasa yang jelas dan sederhana**
5. **Berikan contoh jika perlu**

---

### ⚠️ **Hindari:**

```cpp
// ❌ BURUK: Dokumentasi yang tidak berguna
/*
 * Fungsi tambah
 * Parameter: a dan b
 * Return: hasil
 */
int tambah(int a, int b) {
    return a + b;  // return a + b
}
// Komentar tidak menambah informasi!
```

---

---

# RANGKUMAN BAGIAN 7

## Poin-Poin Penting:

### ✅ **Program Lengkap:**
- Struktur 3 bagian: Prototypes, Main, Implementations
- Modular, reusable, readable, maintainable
- Setiap fungsi punya tugas spesifik

### ✅ **Trace Execution:**
- Ikuti alur program step-by-step
- Perhatikan transfer nilai antar fungsi
- Pahami flow: main → fungsi → return → main

### ✅ **Naming Conventions:**
- Fungsi: gunakan verb (hitung, tampilkan, cek)
- Pattern berdasarkan jenis fungsi
- Konsisten dengan convention (camelCase/snake_case)
- Parameter dan variabel harus deskriptif

### ✅ **Function Design:**
- Single Responsibility (1 fungsi = 1 tugas)
- Panjang fungsi <= 30 baris
- Hindari side effects
- Parameter maksimal 3-5
- Return early untuk validasi

### ✅ **Dokumentasi:**
- Jelaskan tujuan fungsi
- Dokumentasikan parameter dan return
- Tambahkan error handling jika ada
- Update jika fungsi berubah

---

## Template Program Profesional:

```cpp
#include <iostream>
using namespace std;

// ============================
// FUNCTION PROTOTYPES
// ============================
// [Semua prototype di sini]

// ============================
// MAIN PROGRAM
// ============================
int main() {
    // Program utama
    return 0;
}

// ============================
// FUNCTION IMPLEMENTATIONS
// ============================

/*
 * [Dokumentasi fungsi]
 */
void fungsi1() {
    // Implementasi
}
```

---

## Checklist Program Berkualitas:

```
✅ Struktur terorganisir (prototype, main, implementation)
✅ Setiap fungsi punya tanggung jawab jelas
✅ Nama fungsi dan variabel deskriptif
✅ Fungsi tidak terlalu panjang (<30 baris)
✅ Tidak ada duplikasi kode
✅ Ada validasi input
✅ Ada error handling
✅ Ada dokumentasi untuk fungsi kompleks
✅ Konsisten dalam naming convention
✅ Mudah dibaca dan dipahami
```

---

## Transisi ke Praktikum:

> Sekarang kita sudah mempelajari **semua teori** tentang fungsi:
> - Anatomi fungsi
> - Jenis-jenis fungsi
> - Parameter & argument
> - Pass by value
> - Function prototype
> - Best practices
> 
> Saatnya **PRAKTIKUM** - menerapkan semua ilmu ini dalam program nyata! 💻

---

**Pastikan Anda memahami best practices sebelum melanjutkan ke praktikum!**

---
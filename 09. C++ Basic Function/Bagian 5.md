# BAGIAN 5: PARAMETER & ARGUMENT

## Pengenalan Pemrograman - Pekan 9

---

---

# PARAMETER vs ARGUMENT

## Apa Perbedaannya?

> Banyak programmer pemula yang **bingung** membedakan parameter dan argument. Padahal keduanya berbeda!

---

## Definisi:

### **PARAMETER (Formal Parameter)**
> **Parameter adalah variabel yang dideklarasikan dalam definisi fungsi untuk menerima nilai dari pemanggil.**

- Parameter ada di **DEFINISI** fungsi
- Parameter adalah **PLACEHOLDER** (tempat penampung)
- Parameter adalah **VARIABEL LOKAL** fungsi

---

### **ARGUMENT (Actual Parameter)**
> **Argument adalah nilai aktual yang dikirimkan ke fungsi saat fungsi dipanggil.**

- Argument ada di **PEMANGGILAN** fungsi
- Argument adalah **NILAI NYATA**
- Argument dapat berupa: literal, variabel, atau ekspresi

---

## Ilustrasi Visual:

```cpp
// DEFINISI FUNGSI
int tambah(int a, int b) {
    //         ↑      ↑
    //    PARAMETER  PARAMETER
    //    (placeholder)
    
    return a + b;
}

int main() {
    int x = 5;
    int y = 3;
    
    // PEMANGGILAN FUNGSI
    int hasil = tambah(x, y);
    //                 ↑  ↑
    //            ARGUMENT ARGUMENT
    //            (nilai nyata)
    
    return 0;
}
```

---

## Analogi Kehidupan Nyata:

### **Analogi: Formulir vs Data yang Diisi**

#### **PARAMETER = Formulir Kosong**
```
┌─────────────────────────────┐
│  FORMULIR PENDAFTARAN       │
│                             │
│  Nama    : [__________]  ← Parameter (kotak kosong)
│  Umur    : [__________]  ← Parameter (kotak kosong)
│  Alamat  : [__________]  ← Parameter (kotak kosong)
└─────────────────────────────┘
```

#### **ARGUMENT = Data yang Diisikan**
```
┌─────────────────────────────┐
│  FORMULIR PENDAFTARAN       │
│                             │
│  Nama    : [Budi Santoso]  ← Argument (data nyata)
│  Umur    : [20]            ← Argument (data nyata)
│  Alamat  : [Makassar]      ← Argument (data nyata)
└─────────────────────────────┘
```

---

### **Analogi: Resep vs Bahan**

#### **PARAMETER = Resep (Template)**
```
Resep Nasi Goreng:
- Bahan 1: nasi _______ gram     ← Parameter
- Bahan 2: telur _______ butir   ← Parameter
- Bahan 3: bawang _____ siung    ← Parameter
```

#### **ARGUMENT = Bahan Nyata**
```
Membuat Nasi Goreng:
- Bahan 1: nasi 300 gram         ← Argument
- Bahan 2: telur 2 butir         ← Argument
- Bahan 3: bawang 3 siung        ← Argument
```

---

## Tabel Perbandingan:

| Aspek | Parameter | Argument |
|-------|-----------|----------|
| **Lokasi** | Definisi fungsi | Pemanggilan fungsi |
| **Sifat** | Placeholder/template | Nilai aktual/nyata |
| **Bentuk** | Variabel dengan tipe data | Literal, variabel, ekspresi |
| **Jumlah** | Tetap (ditentukan saat definisi) | Harus sesuai jumlah parameter |
| **Fungsi** | Menerima nilai | Mengirim nilai |
| **Waktu** | Compile time | Runtime |

---

## Contoh Detail:

```cpp
#include <iostream>
using namespace std;

// DEFINISI FUNGSI
//                  ┌─ Parameter 1
//                  │      ┌─ Parameter 2
//                  ↓      ↓
int kali(int angka1, int angka2) {
    return angka1 * angka2;
}

int main() {
    // Contoh 1: Argument berupa LITERAL
    int hasil1 = kali(5, 3);
    //                ↑  ↑
    //           literal literal
    
    // Contoh 2: Argument berupa VARIABEL
    int x = 10;
    int y = 2;
    int hasil2 = kali(x, y);
    //                ↑  ↑
    //            variabel variabel
    
    // Contoh 3: Argument berupa EKSPRESI
    int hasil3 = kali(2 + 3, 4 * 2);
    //                ↑      ↑
    //            ekspresi ekspresi
    //              (5)     (8)
    
    cout << "Hasil 1: " << hasil1 << endl;  // Output: 15
    cout << "Hasil 2: " << hasil2 << endl;  // Output: 20
    cout << "Hasil 3: " << hasil3 << endl;  // Output: 40
    
    return 0;
}
```

---

## Proses Transfer Nilai:

```
PEMANGGILAN:  kali(5, 3)
                 ↓  ↓
             ARGUMENT ARGUMENT
                 
TRANSFER NILAI:
   5 → disalin ke parameter angka1
   3 → disalin ke parameter angka2

DI DALAM FUNGSI:
   int angka1 = 5;  // Menerima copy nilai
   int angka2 = 3;  // Menerima copy nilai
   return angka1 * angka2;  // 5 * 3 = 15

RETURN:
   15 → dikembalikan ke pemanggil
```

---

### 💡 **Cara Mudah Mengingatnya:**

> **PARAMETER = Pertanyaan**  
> **ARGUMENT = Jawaban**
> 
> Fungsi bertanya: "Berapa nilai a dan b?"  
> Pemanggil menjawab: "a = 5, b = 3"

---

### 📌 **Catatan Penting:**
> 1. Jumlah **argument** HARUS sama dengan jumlah **parameter**
> 2. Urutan **argument** HARUS sesuai urutan **parameter**
> 3. Tipe data **argument** HARUS kompatibel dengan tipe **parameter**

---

---

# PASS BY VALUE (PENGOPERAN BERDASARKAN NILAI)

## Apa Itu Pass by Value?

> **Pass by Value adalah mekanisme default di C++ dimana nilai argument di-COPY ke parameter fungsi. Perubahan parameter di dalam fungsi TIDAK mempengaruhi variabel asli di luar fungsi.**

---

## Konsep Dasar:

### **Saat Pass by Value:**
1. Nilai argument **disalin** ke parameter
2. Parameter mendapat **copy** dari nilai argument
3. Parameter dan argument ada di **memori berbeda**
4. Perubahan parameter **tidak mempengaruhi** argument asli

---

## Visualisasi Memory:

```
SEBELUM PEMANGGILAN FUNGSI:
┌─────────────────────┐
│   MAIN()            │
│                     │
│   int angka = 5;    │
│   ┌───────────┐     │
│   │ angka: 5  │     │ ← Variabel asli di alamat 0x100
│   └───────────┘     │
└─────────────────────┘

SAAT PEMANGGILAN: ubahNilai(angka)
┌─────────────────────┐
│   MAIN()            │
│   ┌───────────┐     │
│   │ angka: 5  │     │ ← Variabel asli (0x100)
│   └───────────┘     │
└─────────────────────┘
         │
         │ COPY nilai
         ↓
┌─────────────────────┐
│   ubahNilai()       │
│   ┌───────────┐     │
│   │   x: 5    │     │ ← Copy di alamat 0x200 (berbeda!)
│   └───────────┘     │
└─────────────────────┘

PERUBAHAN DI FUNGSI:
┌─────────────────────┐
│   MAIN()            │
│   ┌───────────┐     │
│   │ angka: 5  │     │ ← TIDAK BERUBAH!
│   └───────────┘     │
└─────────────────────┘

┌─────────────────────┐
│   ubahNilai()       │
│   ┌───────────┐     │
│   │   x: 100  │     │ ← Hanya copy yang berubah
│   └───────────┘     │
└─────────────────────┘

SETELAH FUNGSI SELESAI:
┌─────────────────────┐
│   MAIN()            │
│   ┌───────────┐     │
│   │ angka: 5  │     │ ← Masih 5 (TIDAK BERUBAH!)
│   └───────────┘     │
└─────────────────────┘
```

---

## Contoh Program: Pass by Value

```cpp
#include <iostream>
using namespace std;

// Fungsi mencoba mengubah nilai parameter
void ubahNilai(int x) {
    cout << "Nilai x sebelum diubah: " << x << endl;
    
    x = 100;  // Mengubah COPY, bukan aslinya!
    
    cout << "Nilai x setelah diubah: " << x << endl;
}

int main() {
    int angka = 5;
    
    cout << "=== SEBELUM PEMANGGILAN FUNGSI ===" << endl;
    cout << "Nilai angka di main: " << angka << endl;
    cout << endl;
    
    cout << "=== SAAT MEMANGGIL FUNGSI ===" << endl;
    ubahNilai(angka);  // Pass by value
    cout << endl;
    
    cout << "=== SETELAH PEMANGGILAN FUNGSI ===" << endl;
    cout << "Nilai angka di main: " << angka << endl;
    
    return 0;
}
```

---

## Output Program:

```
=== SEBELUM PEMANGGILAN FUNGSI ===
Nilai angka di main: 5

=== SAAT MEMANGGIL FUNGSI ===
Nilai x sebelum diubah: 5
Nilai x setelah diubah: 100

=== SETELAH PEMANGGILAN FUNGSI ===
Nilai angka di main: 5
```

---

## Analisis Output:

### **Perhatikan:**
- Di dalam fungsi, `x` berubah menjadi **100** ✓
- Di main(), `angka` masih **5** ← TIDAK BERUBAH!
- Ini karena `x` adalah **COPY** dari `angka`, bukan `angka` itu sendiri

---

## Trace Execution Step-by-Step:

```
STEP 1: Deklarasi di main()
   int angka = 5;
   Memory: [angka: 5] di alamat 0x100

STEP 2: Pemanggilan fungsi
   ubahNilai(angka);
   → Nilai 5 di-COPY ke parameter x
   Memory: [angka: 5] di 0x100
           [x: 5]     di 0x200  ← Copy baru!

STEP 3: Di dalam fungsi - sebelum diubah
   cout << x;  // Output: 5
   Memory: [angka: 5] di 0x100
           [x: 5]     di 0x200

STEP 4: Di dalam fungsi - mengubah x
   x = 100;
   Memory: [angka: 5]   di 0x100  ← Tidak berubah!
           [x: 100]     di 0x200  ← Hanya copy yang berubah

STEP 5: Di dalam fungsi - setelah diubah
   cout << x;  // Output: 100
   Memory: [angka: 5]   di 0x100
           [x: 100]     di 0x200

STEP 6: Fungsi selesai, kembali ke main()
   Parameter x DIHAPUS dari memory
   Memory: [angka: 5] di 0x100  ← Masih 5!

STEP 7: Cek nilai di main()
   cout << angka;  // Output: 5
```

---

## Analogi: Fotokopi Dokumen

### **Bayangkan:**

```
DOKUMEN ASLI (variabel angka):
┌─────────────────┐
│  Nilai: 5       │ ← Dokumen asli
└─────────────────┘

FOTOKOPI (parameter x):
┌─────────────────┐
│  Nilai: 5       │ ← Fotokopi dari aslinya
└─────────────────┘

MENGUBAH FOTOKOPI:
┌─────────────────┐
│  Nilai: 5       │ ← Dokumen asli TIDAK berubah
└─────────────────┘

┌─────────────────┐
│  Nilai: 100     │ ← Hanya fotokopi yang berubah
└─────────────────┘

HASIL AKHIR:
- Dokumen asli tetap: 5
- Fotokopi berubah: 100
- Tapi kita tidak peduli dengan fotokopi karena akan dibuang
```

---

## Keuntungan Pass by Value:

### **✅ Kelebihan:**

1. **Aman (Safe)**
   - Variabel asli dilindungi dari perubahan tidak sengaja
   - Fungsi tidak bisa merusak data di luar fungsi

2. **Mudah Dipahami**
   - Perilaku lebih predictable
   - Tidak ada efek samping (side effects)

3. **Data Integrity**
   - Data asli dijamin tetap sama
   - Cocok untuk data yang tidak boleh diubah

---

### **❌ Kekurangan:**

1. **Memory Overhead**
   - Memerlukan memory tambahan untuk copy
   - Tidak efisien untuk data besar (array, struct besar)

2. **Tidak Bisa Mengubah Variabel Asli**
   - Jika memang perlu mengubah, pass by value tidak cocok
   - Harus pakai pass by reference (akan dipelajari pekan depan)

---

## Contoh Lain: Multiple Variables

```cpp
#include <iostream>
using namespace std;

void tukarNilai(int a, int b) {
    cout << "Di fungsi sebelum tukar: a=" << a << ", b=" << b << endl;
    
    // Tukar nilai (hanya copy yang ditukar!)
    int temp = a;
    a = b;
    b = temp;
    
    cout << "Di fungsi setelah tukar: a=" << a << ", b=" << b << endl;
}

int main() {
    int x = 10;
    int y = 20;
    
    cout << "Di main sebelum: x=" << x << ", y=" << y << endl;
    
    tukarNilai(x, y);
    
    cout << "Di main sesudah: x=" << x << ", y=" << y << endl;
    // x dan y TIDAK BERTUKAR karena pass by value!
    
    return 0;
}
```

---

## Output:

```
Di main sebelum: x=10, y=20
Di fungsi sebelum tukar: a=10, b=20
Di fungsi setelah tukar: a=20, b=10
Di main sesudah: x=10, y=20
```

**Perhatikan:** x dan y di main **TIDAK** bertukar!

---

## ⚠️ Kesalahan Umum:

### **Kesalahan Konsep:**

Banyak pemula mengira jika mengubah parameter di dalam fungsi, maka variabel asli juga akan berubah. **INI SALAH!**

```cpp
void tambahSepuluh(int angka) {
    angka = angka + 10;  // Hanya mengubah copy!
}

int main() {
    int nilai = 5;
    tambahSepuluh(nilai);
    
    // ❌ Salah berpikir: nilai sekarang 15
    // ✅ Benar: nilai masih 5
    
    cout << nilai;  // Output: 5 (bukan 15!)
    
    return 0;
}
```

---

### **Solusi Jika Perlu Mengubah:**

**Gunakan Return Value:**
```cpp
int tambahSepuluh(int angka) {
    return angka + 10;  // Return hasil
}

int main() {
    int nilai = 5;
    nilai = tambahSepuluh(nilai);  // Tangkap return value
    
    cout << nilai;  // Output: 15 ✓
    
    return 0;
}
```

---

### 💡 **Prinsip Pass by Value:**

> **"Yang Dikirim adalah FOTOKOPI, Bukan ASLINYA"**
> 
> - Fungsi menerima **copy** nilai
> - Perubahan hanya pada **copy**
> - **Asli tetap aman** dan tidak berubah

---

### 📌 **Catatan Penting:**
> Pass by Value adalah default di C++. Jika ingin fungsi dapat mengubah variabel asli, gunakan **pass by reference** dengan tanda `&` (akan dipelajari pekan depan).

---

---

# MULTIPLE PARAMETERS (BANYAK PARAMETER)

## Fungsi dengan Banyak Parameter:

> **Fungsi dapat memiliki lebih dari satu parameter. Setiap parameter harus ditulis dengan tipe data yang lengkap dan dipisahkan dengan koma.**

---

## Syntax:

```cpp
return_type nama_fungsi(tipe1 param1, tipe2 param2, tipe3 param3, ...) {
    // body fungsi
}
```

---

## Aturan Penting:

### **1. Setiap Parameter Harus Punya Tipe Data**

```cpp
// ❌ SALAH: parameter kedua tidak punya tipe
int tambah(int a, b) {
    return a + b;
}

// ✅ BENAR: semua parameter punya tipe
int tambah(int a, int b) {
    return a + b;
}
```

---

### **2. Parameter Dipisahkan dengan Koma**

```cpp
// ❌ SALAH: tidak ada pemisah
float hitung(float x float y float z)

// ✅ BENAR: dipisah dengan koma
float hitung(float x, float y, float z)
```

---

### **3. Urutan Parameter Sangat Penting**

```cpp
void tampilkanNilai(string nama, int nilai) {
    cout << nama << ": " << nilai << endl;
}

int main() {
    // ✅ BENAR: urutan sesuai
    tampilkanNilai("Budi", 85);  // Output: Budi: 85
    
    // ❌ SALAH: urutan terbalik (compile error)
    // tampilkanNilai(85, "Budi");  // ERROR!
    
    return 0;
}
```

---

## Contoh 1: Fungsi dengan 3 Parameter

```cpp
// Fungsi menghitung rata-rata dari 3 angka
float hitungRataRata(float angka1, float angka2, float angka3) {
    float total = angka1 + angka2 + angka3;
    float rata = total / 3.0;
    return rata;
}
```

**Penggunaan:**
```cpp
int main() {
    float nilai1 = 80.0;
    float nilai2 = 85.0;
    float nilai3 = 90.0;
    
    float rataRata = hitungRataRata(nilai1, nilai2, nilai3);
    
    cout << "Rata-rata: " << rataRata << endl;
    // Output: Rata-rata: 85
    
    return 0;
}
```

---

## Contoh 2: Fungsi dengan Parameter Tipe Berbeda

```cpp
// Fungsi menghitung total harga dengan diskon
float hitungTotalHarga(int jumlahBarang, float hargaSatuan, float diskonPersen) {
    float subtotal = jumlahBarang * hargaSatuan;
    float diskon = subtotal * (diskonPersen / 100.0);
    float total = subtotal - diskon;
    return total;
}
```

**Penggunaan:**
```cpp
int main() {
    int jumlah = 5;           // int
    float harga = 50000.0;    // float
    float diskon = 10.0;      // float
    
    float totalBayar = hitungTotalHarga(jumlah, harga, diskon);
    
    cout << "Total bayar: Rp " << totalBayar << endl;
    // Output: Total bayar: Rp 225000
    
    // Subtotal: 5 × 50000 = 250000
    // Diskon: 250000 × 10% = 25000
    // Total: 250000 - 25000 = 225000
    
    return 0;
}
```

---

## Contoh 3: Fungsi dengan 5 Parameter

```cpp
// Fungsi menampilkan data mahasiswa lengkap
void tampilkanMahasiswa(string nama, string nim, int semester, 
                        float ipk, string jurusan) {
    cout << "====== DATA MAHASISWA ======" << endl;
    cout << "Nama      : " << nama << endl;
    cout << "NIM       : " << nim << endl;
    cout << "Semester  : " << semester << endl;
    cout << "IPK       : " << ipk << endl;
    cout << "Jurusan   : " << jurusan << endl;
    cout << "============================" << endl;
}
```

**Penggunaan:**
```cpp
int main() {
    tampilkanMahasiswa("Budi Santoso", "105220001", 5, 3.75, "Informatika");
    
    /* Output:
    ====== DATA MAHASISWA ======
    Nama      : Budi Santoso
    NIM       : 105220001
    Semester  : 5
    IPK       : 3.75
    Jurusan   : Informatika
    ============================
    */
    
    return 0;
}
```

---

## Mapping Parameter ke Argument:

```cpp
void tampilkanMahasiswa(string nama,  string nim,  int semester, float ipk, string jurusan)
                        ↓             ↓            ↓            ↓          ↓
tampilkanMahasiswa("Budi Santoso", "105220001", 5,           3.75,      "Informatika")
```

**Urutan harus PERSIS sama:**
- Parameter 1 (nama) ← Argument 1 ("Budi Santoso")
- Parameter 2 (nim) ← Argument 2 ("105220001")
- Parameter 3 (semester) ← Argument 3 (5)
- Parameter 4 (ipk) ← Argument 4 (3.75)
- Parameter 5 (jurusan) ← Argument 5 ("Informatika")

---

## Tips: Membuat Fungsi dengan Banyak Parameter

### **1. Beri Nama Parameter yang Jelas**

```cpp
// ❌ BURUK: nama tidak jelas
float calc(float a, float b, float c, float d)

// ✅ BAIK: nama menjelaskan maksud
float hitungNilaiAkhir(float uts, float uas, float tugas, float kehadiran)
```

---

### **2. Kelompokkan Parameter Sejenis**

```cpp
// ✅ BAIK: parameter dikelompokkan logis
void tampilkanData(string nama, string alamat, string kota,  // Data identitas
                   int umur, float tinggi,                   // Data fisik
                   bool menikah)                             // Status
```

---

### **3. Jangan Terlalu Banyak (Maksimal 5-7)**

```cpp
// ⚠️ TERLALU BANYAK: sulit dipahami dan prone to error
void fungsi(int a, int b, int c, int d, int e, int f, int g, int h, int i)

// ✅ LEBIH BAIK: pecah menjadi beberapa fungsi
// Atau gunakan struct/class (dipelajari nanti)
```

---

### **4. Parameter yang Sering Berubah di Awal**

```cpp
// ✅ BAIK: parameter yang sering berubah di depan
void cetakPesan(string pesan, char karakter = '*', int panjang = 40)

// Pesan: sering berubah (wajib)
// Karakter: kadang berubah (opsional)
// Panjang: jarang berubah (opsional)
```

---

## Contoh Program Lengkap:

```cpp
#include <iostream>
using namespace std;

// Fungsi menghitung BMI (Body Mass Index)
float hitungBMI(float beratKg, float tinggiM) {
    return beratKg / (tinggiM * tinggiM);
}

// Fungsi menentukan kategori BMI
string kategoriBMI(float bmi) {
    if (bmi < 18.5) {
        return "Underweight";
    } else if (bmi < 25.0) {
        return "Normal";
    } else if (bmi < 30.0) {
        return "Overweight";
    } else {
        return "Obese";
    }
}

// Fungsi menampilkan hasil dengan 4 parameter
void tampilkanHasil(string nama, float berat, float tinggi, float bmi) {
    cout << "\n====== HASIL PERHITUNGAN BMI ======" << endl;
    cout << "Nama         : " << nama << endl;
    cout << "Berat Badan  : " << berat << " kg" << endl;
    cout << "Tinggi Badan : " << tinggi << " m" << endl;
    cout << "BMI          : " << bmi << endl;
    cout << "Kategori     : " << kategoriBMI(bmi) << endl;
    cout << "===================================" << endl;
}

int main() {
    string nama = "Budi";
    float berat = 70.0;
    float tinggi = 1.75;
    
    // Hitung BMI
    float bmi = hitungBMI(berat, tinggi);
    
    // Tampilkan hasil dengan 4 argument
    tampilkanHasil(nama, berat, tinggi, bmi);
    
    /* Output:
    ====== HASIL PERHITUNGAN BMI ======
    Nama         : Budi
    Berat Badan  : 70 kg
    Tinggi Badan : 1.75 m
    BMI          : 22.8571
    Kategori     : Normal
    ===================================
    */
    
    return 0;
}
```

---

### 💡 **Best Practice:**

> 1. Gunakan **nama parameter yang deskriptif**
> 2. Jangan terlalu banyak parameter (max 5-7)
> 3. Kelompokkan parameter yang **sejenis**
> 4. Perhatikan **urutan** parameter dengan teliti
> 5. Dokumentasikan fungsi jika parameter banyak

---

---

# DEFAULT PARAMETER (PREVIEW)

## Apa Itu Default Parameter?

> **Default parameter adalah parameter yang memiliki nilai default. Jika argument tidak diberikan saat pemanggilan, parameter akan menggunakan nilai defaultnya.**

---

## ⚠️ **Catatan:**
> Topik ini adalah **PREVIEW** singkat. Detail lengkap akan dipelajari di **Pekan 10**.

---

## Contoh Sederhana:

```cpp
// Parameter 'karakter' dan 'panjang' punya nilai default
void cetakGaris(char karakter = '=', int panjang = 40) {
    for (int i = 0; i < panjang; i++) {
        cout << karakter;
    }
    cout << endl;
}
```

---

## Cara Pemanggilan:

```cpp
int main() {
    // 1. Tidak beri argument → gunakan semua default
    cetakGaris();
    // Output: ======================================== (40 tanda =)
    
    // 2. Beri 1 argument → gunakan untuk parameter pertama, sisanya default
    cetakGaris('*');
    // Output: **************************************** (40 tanda *)
    
    // 3. Beri 2 argument → tidak ada yang default
    cetakGaris('#', 20);
    // Output: #################### (20 tanda #)
    
    return 0;
}
```

---

## Aturan Default Parameter:

### **1. Default Parameter Harus di Akhir**

```cpp
// ❌ SALAH: parameter default di tengah
void fungsi(int a = 5, int b, int c)  // ERROR!

// ✅ BENAR: parameter default di akhir
void fungsi(int a, int b, int c = 5)  // OK
void fungsi(int a, int b = 3, int c = 5)  // OK
```

---

### **2. Hanya di Deklarasi (Jika Pakai Prototype)**

```cpp
// Prototype: default value DI SINI
void cetak(string teks = "Hello");

// Definisi: TIDAK ada default value
void cetak(string teks) {
    cout << teks << endl;
}
```

---

## Contoh Praktis:

```cpp
#include <iostream>
using namespace std;

// Fungsi dengan default parameter
void sapaNama(string nama, string salam = "Halo") {
    cout << salam << ", " << nama << "!" << endl;
}

int main() {
    sapaNama("Budi");              // Output: Halo, Budi!
    sapaNama("Ani", "Selamat pagi");  // Output: Selamat pagi, Ani!
    sapaNama("Citra", "Hi");       // Output: Hi, Citra!
    
    return 0;
}
```

---

### 📌 **Ingat:**
> Default parameter membuat fungsi lebih **fleksibel**. Kita akan pelajari lebih detail di pertemuan berikutnya!

---

---

# LATIHAN MINI #2

## Soal: Membuat Fungsi Volume Balok

### **Tugas:**
Buatlah fungsi untuk menghitung **volume balok** dengan spesifikasi berikut:

---

### **Spesifikasi Fungsi:**

1. **Nama fungsi:** `hitungVolume`
2. **Return type:** `float` (mengembalikan volume)
3. **Parameter:** 3 parameter
   - `float panjang` - panjang balok
   - `float lebar` - lebar balok
   - `float tinggi` - tinggi balok
4. **Rumus:** Volume = panjang × lebar × tinggi

---

### **Template Kode:**

```cpp
#include <iostream>
using namespace std;

// Tulis fungsi hitungVolume di sini
// ...

int main() {
    // Test fungsi dengan nilai:
    // panjang = 5.0
    // lebar = 3.0
    // tinggi = 2.0
    
    // Tulis kode test di sini
    // ...
    
    return 0;
}
```

---

## Langkah Pengerjaan:

### **Langkah 1: Tulis Signature Fungsi**
```cpp
float hitungVolume(float panjang, float lebar, float tinggi)
```

---

### **Langkah 2: Tulis Body Fungsi**
- Deklarasi variabel untuk menampung volume
- Hitung volume dengan rumus
- Return hasil

---

### **Langkah 3: Test di main()**
- Deklarasi variabel untuk panjang, lebar, tinggi
- Panggil fungsi dengan argument yang sesuai
- Tampilkan hasil

---

### **Expected Output:**
```
Volume balok: 30
```

(dengan panjang=5, lebar=3, tinggi=2 → volume = 5 × 3 × 2 = 30)

---

## Solusi:

<details>
<summary>Klik untuk melihat solusi (coba dulu sendiri!)</summary>

```cpp
#include <iostream>
using namespace std;

// Fungsi menghitung volume balok
float hitungVolume(float panjang, float lebar, float tinggi) {
    float volume = panjang * lebar * tinggi;
    return volume;
}

int main() {
    // Test data
    float p = 5.0;
    float l = 3.0;
    float t = 2.0;
    
    // Panggil fungsi
    float vol = hitungVolume(p, l, t);
    
    // Tampilkan hasil
    cout << "Volume balok: " << vol << endl;
    
    return 0;
}
```

**Output:**
```
Volume balok: 30
```

</details>

---

## Latihan Tambahan (Opsional):

### **Challenge 1:**
Modifikasi fungsi agar juga bisa menghitung **luas permukaan balok**:
- Rumus: 2 × (p×l + p×t + l×t)

---

### **Challenge 2:**
Buat fungsi baru `hitungVolumeKubus` yang:
- Hanya punya 1 parameter (sisi)
- Mengembalikan volume kubus (sisi³)

---

### **Challenge 3:**
Buat program lengkap dengan menu:
```
1. Hitung Volume Balok
2. Hitung Volume Kubus
3. Keluar
```

---

---

# RANGKUMAN BAGIAN 5

## Poin-Poin Penting:

### ✅ **Parameter vs Argument:**
- **Parameter** = placeholder di definisi fungsi
- **Argument** = nilai nyata saat pemanggilan
- Parameter adalah **pertanyaan**, argument adalah **jawaban**

### ✅ **Pass by Value:**
- Nilai argument di-**COPY** ke parameter
- Perubahan parameter **TIDAK mempengaruhi** variabel asli
- Seperti **fotokopi** - asli tetap aman
- Default mechanism di C++

### ✅ **Multiple Parameters:**
- Fungsi dapat punya banyak parameter
- Setiap parameter harus punya **tipe data**
- Dipisahkan dengan **koma**
- **Urutan** argument harus sesuai parameter

### ✅ **Default Parameter (Preview):**
- Parameter dengan nilai default
- Jika tidak diberi argument, gunakan default
- Harus di **akhir** parameter list
- Detail lengkap di Pekan 10

---

## Konsep Kunci:

```cpp
// DEFINISI FUNGSI
int tambah(int a, int b) {  // a, b = PARAMETER
    return a + b;
}

// PEMANGGILAN
int x = 5, y = 3;
int hasil = tambah(x, y);  // x, y = ARGUMENT

// PASS BY VALUE
// x dan y di-copy ke a dan b
// a dan b di memory berbeda dengan x dan y
```

---

## Transisi ke Materi Selanjutnya:

> Sekarang kita sudah memahami **parameter, argument, dan pass by value**.
> 
> Selanjutnya, kita akan mempelajari **FUNCTION PROTOTYPE** - cara mendeklarasikan fungsi sebelum mendefinisikannya! 🚀

---

### 🤔 **Pertanyaan untuk Refleksi:**

1. Apa perbedaan utama antara parameter dan argument?
2. Mengapa perubahan parameter tidak mempengaruhi variabel asli?
3. Apa yang terjadi jika urutan argument tidak sesuai parameter?
4. Kapan sebaiknya menggunakan banyak parameter?

---

**Pastikan Anda memahami konsep parameter & argument sebelum melanjutkan!**

---
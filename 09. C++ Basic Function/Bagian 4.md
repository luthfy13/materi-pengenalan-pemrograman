# BAGIAN 4: JENIS-JENIS FUNGSI

## Pengenalan Pemrograman - Pekan 9

---

---

# KLASIFIKASI FUNGSI

## Fungsi Dapat Diklasifikasikan Berdasarkan 2 Aspek:

### **1️⃣ Berdasarkan RETURN VALUE (Output):**

| Jenis | Karakteristik | Return Type |
|-------|---------------|-------------|
| **Fungsi dengan Return Value** | Mengembalikan nilai ke pemanggil | `int`, `float`, `double`, `char`, `bool`, `string`, dll |
| **Fungsi Void** | Tidak mengembalikan nilai | `void` |

---

### **2️⃣ Berdasarkan PARAMETER (Input):**

| Jenis | Karakteristik | Parameter List |
|-------|---------------|----------------|
| **Fungsi dengan Parameter** | Menerima input dari pemanggil | `(tipe_data param1, ...)` |
| **Fungsi Tanpa Parameter** | Tidak menerima input | `()` kosong |

---

## Kombinasi: 2 × 2 = 4 Jenis Fungsi

```
                    PARAMETER
                Ada  │  Tidak Ada
             ┼───────┼─────────────
         Ada │   1   │      2
RETURN       │       │
VALUE   ─────┼───────┼─────────────
      Tidak  │   3   │      4
        Ada  │       │
```

**Penjelasan Tabel:**
1. **Return Value + Parameter** - Fungsi menerima input dan mengembalikan output
2. **Return Value + Tanpa Parameter** - Fungsi tidak perlu input tapi mengembalikan output
3. **Void + Parameter** - Fungsi menerima input tapi tidak mengembalikan output
4. **Void + Tanpa Parameter** - Fungsi tidak menerima input dan tidak mengembalikan output

---

## Visualisasi 4 Jenis Fungsi:

```
┌─────────────────────────────────────────┐
│ JENIS 1: Return Value + Parameter       │
│ int tambah(int a, int b)                │
│ INPUT: ✓  │  OUTPUT: ✓                  │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ JENIS 2: Return Value + Tanpa Parameter │
│ int getRandomNumber()                   │
│ INPUT: ✗  │  OUTPUT: ✓                  │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ JENIS 3: Void + Parameter                │
│ void printAngka(int n)                  │
│ INPUT: ✓  │  OUTPUT: ✗                  │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ JENIS 4: Void + Tanpa Parameter         │
│ void clearScreen()                      │
│ INPUT: ✗  │  OUTPUT: ✗                  │
└─────────────────────────────────────────┘
```

---

### 📌 **Catatan Penting:**
> Setiap jenis fungsi memiliki kegunaan spesifik dalam programming. Pemilihan jenis fungsi tergantung pada **kebutuhan** program yang kita buat.

---

---

# FUNGSI DENGAN RETURN VALUE

## Karakteristik:

> **Fungsi dengan return value adalah fungsi yang mengembalikan nilai ke pemanggil setelah selesai eksekusi.**

### **Ciri-Ciri:**
- ✅ Return type **BUKAN** `void`
- ✅ **WAJIB** ada `return` statement
- ✅ Return value dapat **ditangkap** dalam variabel
- ✅ Dapat **langsung digunakan** dalam ekspresi

---

## Kapan Menggunakan Fungsi dengan Return Value?

### **Gunakan ketika:**
1. Fungsi melakukan **perhitungan** dan hasilnya perlu digunakan
2. Fungsi melakukan **validasi/pengecekan** dan hasilnya perlu diperiksa
3. Fungsi menghasilkan **data** yang perlu dikembalikan
4. Fungsi melakukan **transformasi data** dan hasilnya diperlukan

---

## Contoh 1: Fungsi Perhitungan Matematika

```cpp
// Fungsi menghitung luas persegi panjang
int hitungLuas(int panjang, int lebar) {
    int luas = panjang * lebar;
    return luas;  // Mengembalikan hasil perhitungan
}
```

**Penggunaan:**
```cpp
int main() {
    // Tangkap return value dalam variabel
    int hasil = hitungLuas(10, 5);
    cout << "Luas: " << hasil << " cm²" << endl;
    // Output: Luas: 50 cm²
    
    return 0;
}
```

**Analisis:**
- **Return type:** `int` (mengembalikan bilangan bulat)
- **Parameter:** 2 parameter (panjang dan lebar)
- **Return value:** hasil perhitungan luas
- **Kegunaan:** Hasil dapat disimpan dan digunakan kembali

---

## Contoh 2: Fungsi Validasi

```cpp
// Fungsi mengecek apakah password valid (minimal 8 karakter)
bool cekPasswordValid(string password) {
    if (password.length() >= 8) {
        return true;   // Password valid
    } else {
        return false;  // Password tidak valid
    }
}
```

**Penggunaan:**
```cpp
int main() {
    string pass;
    cout << "Masukkan password: ";
    cin >> pass;
    
    // Gunakan return value dalam kondisi
    if (cekPasswordValid(pass)) {
        cout << "Password valid!" << endl;
    } else {
        cout << "Password harus minimal 8 karakter!" << endl;
    }
    
    return 0;
}
```

**Analisis:**
- **Return type:** `bool` (mengembalikan true/false)
- **Parameter:** 1 parameter (password yang akan dicek)
- **Return value:** status validasi (valid atau tidak)
- **Kegunaan:** Hasil digunakan untuk pengambilan keputusan

---

## Contoh 3: Fungsi Konversi

```cpp
// Fungsi konversi Celsius ke Fahrenheit
float celsiusToFahrenheit(float celsius) {
    float fahrenheit = (celsius * 9.0 / 5.0) + 32.0;
    return fahrenheit;
}
```

**Penggunaan:**
```cpp
int main() {
    float suhuC = 37.0;
    
    // Tangkap hasil konversi
    float suhuF = celsiusToFahrenheit(suhuC);
    
    cout << suhuC << "°C = " << suhuF << "°F" << endl;
    // Output: 37°C = 98.6°F
    
    return 0;
}
```

**Analisis:**
- **Return type:** `float` (mengembalikan bilangan desimal)
- **Parameter:** 1 parameter (suhu dalam Celsius)
- **Return value:** suhu dalam Fahrenheit
- **Kegunaan:** Mengubah satuan pengukuran

---

## Contoh 4: Fungsi Pengambilan Data

```cpp
// Fungsi mendapatkan nama user
string getNamaUser() {
    string nama;
    cout << "Masukkan nama Anda: ";
    getline(cin, nama);
    return nama;  // Mengembalikan nama yang diinput
}
```

**Penggunaan:**
```cpp
int main() {
    // Fungsi langsung mengembalikan input user
    string namaLengkap = getNamaUser();
    
    cout << "Halo, " << namaLengkap << "!" << endl;
    
    return 0;
}
```

**Analisis:**
- **Return type:** `string` (mengembalikan teks)
- **Parameter:** tidak ada parameter
- **Return value:** nama yang diinput user
- **Kegunaan:** Mengambil dan mengembalikan input user

---

## Penggunaan Return Value dalam Ekspresi:

### **Langsung dalam Operasi Matematika:**
```cpp
int tambah(int a, int b) {
    return a + b;
}

int kali(int x, int y) {
    return x * y;
}

int main() {
    // Return value langsung digunakan dalam perhitungan
    int hasil = tambah(5, 3) + kali(2, 4);
    //          5 + 3 = 8  +  2 × 4 = 8
    //          hasil = 16
    
    cout << "Hasil: " << hasil << endl;
    // Output: Hasil: 16
    
    return 0;
}
```

---

### **Langsung dalam Output:**
```cpp
int kuadrat(int n) {
    return n * n;
}

int main() {
    // Return value langsung ditampilkan
    cout << "Kuadrat dari 5 adalah: " << kuadrat(5) << endl;
    // Output: Kuadrat dari 5 adalah: 25
    
    return 0;
}
```

---

### **Langsung dalam Kondisi:**
```cpp
bool isPositif(int angka) {
    return (angka > 0);
}

int main() {
    int x = -5;
    
    // Return value langsung digunakan dalam if
    if (isPositif(x)) {
        cout << "Positif" << endl;
    } else {
        cout << "Negatif atau nol" << endl;
    }
    // Output: Negatif atau nol
    
    return 0;
}
```

---

## ⚠️ Kesalahan Umum:

### **❌ Salah: Tidak Menangkap Return Value**
```cpp
int tambah(int a, int b) {
    return a + b;
}

int main() {
    tambah(5, 3);  // Return value tidak ditangkap! Sia-sia!
    // Hasil perhitungan hilang
    
    return 0;
}
```

### **✅ Benar: Tangkap Return Value**
```cpp
int main() {
    int hasil = tambah(5, 3);  // Return value ditangkap ✓
    cout << hasil << endl;
    
    return 0;
}
```

---

### 💡 **Prinsip Penting:**
> Fungsi dengan return value **menghasilkan** sesuatu. Hasil tersebut harus **ditangkap** (dalam variabel) atau **langsung digunakan** agar tidak sia-sia.

---

---

# FUNGSI VOID (TANPA RETURN VALUE)

## Karakteristik:

> **Fungsi void adalah fungsi yang TIDAK mengembalikan nilai ke pemanggil. Fungsi ini hanya melakukan aksi/proses tanpa menghasilkan output.**

### **Ciri-Ciri:**
- ✅ Return type adalah `void`
- ✅ **TIDAK** ada `return value` (atau `return;` tanpa nilai)
- ✅ **TIDAK** dapat ditangkap dalam variabel
- ✅ Dipanggil langsung tanpa assignment

---

## Kapan Menggunakan Fungsi Void?

### **Gunakan ketika:**
1. Fungsi hanya untuk **menampilkan** sesuatu (display/print)
2. Fungsi untuk **melakukan aksi** tanpa menghasilkan nilai (proses)
3. Fungsi untuk **mengubah state** sistem
4. Fungsi untuk **prosedural** operations

---

## Contoh 1: Fungsi Display/Print

```cpp
// Fungsi menampilkan pesan selamat datang
void tampilkanSelamatDatang() {
    cout << "================================" << endl;
    cout << "   SELAMAT DATANG DI PROGRAM   " << endl;
    cout << "================================" << endl;
}
```

**Penggunaan:**
```cpp
int main() {
    // Panggil langsung, tidak perlu variabel
    tampilkanSelamatDatang();
    
    /* Output:
    ================================
       SELAMAT DATANG DI PROGRAM   
    ================================
    */
    
    return 0;
}
```

**Analisis:**
- **Return type:** `void` (tidak mengembalikan nilai)
- **Parameter:** tidak ada
- **Kegunaan:** Menampilkan pesan ke layar
- **Catatan:** Tidak ada data yang perlu dikembalikan

---

## Contoh 2: Fungsi dengan Parameter (Print)

```cpp
// Fungsi mencetak angka sebanyak n kali
void cetakAngka(int angka, int jumlah) {
    for (int i = 0; i < jumlah; i++) {
        cout << angka << " ";
    }
    cout << endl;
}
```

**Penggunaan:**
```cpp
int main() {
    cetakAngka(5, 3);     // Output: 5 5 5
    cetakAngka(10, 2);    // Output: 10 10
    cetakAngka(7, 4);     // Output: 7 7 7 7
    
    return 0;
}
```

**Analisis:**
- **Return type:** `void`
- **Parameter:** 2 parameter (angka yang dicetak, jumlah pengulangan)
- **Kegunaan:** Menampilkan output berulang
- **Catatan:** Hanya print, tidak return

---

## Contoh 3: Fungsi Prosedural (Melakukan Aksi)

```cpp
// Fungsi menggambar garis pemisah
void gambarGaris(int panjang) {
    for (int i = 0; i < panjang; i++) {
        cout << "=";
    }
    cout << endl;
}

// Fungsi menampilkan menu
void tampilkanMenu() {
    gambarGaris(30);
    cout << "1. Tambah Data" << endl;
    cout << "2. Lihat Data" << endl;
    cout << "3. Hapus Data" << endl;
    cout << "4. Keluar" << endl;
    gambarGaris(30);
}
```

**Penggunaan:**
```cpp
int main() {
    tampilkanMenu();
    
    /* Output:
    ==============================
    1. Tambah Data
    2. Lihat Data
    3. Hapus Data
    4. Keluar
    ==============================
    */
    
    return 0;
}
```

---

## Contoh 4: Fungsi dengan Return (Tanpa Value)

```cpp
// Fungsi mencetak bilangan positif saja
void cetakJikaPositif(int angka) {
    if (angka <= 0) {
        cout << "Angka tidak positif, tidak dicetak." << endl;
        return;  // Keluar dari fungsi (tidak ada nilai)
    }
    
    cout << "Angka positif: " << angka << endl;
}
```

**Penggunaan:**
```cpp
int main() {
    cetakJikaPositif(10);   // Output: Angka positif: 10
    cetakJikaPositif(-5);   // Output: Angka tidak positif, tidak dicetak.
    cetakJikaPositif(7);    // Output: Angka positif: 7
    
    return 0;
}
```

**Penjelasan `return;` pada void:**
- `return;` (tanpa nilai) digunakan untuk **keluar dari fungsi lebih awal**
- Bukan untuk mengembalikan nilai, hanya untuk **stop eksekusi**
- Berguna untuk **early exit** jika kondisi tertentu terpenuhi

---

## Perbedaan Fungsi Return Value vs Void:

| Aspek | Fungsi Return Value | Fungsi Void |
|-------|---------------------|-------------|
| **Return type** | `int`, `float`, `bool`, dll | `void` |
| **Return statement** | Wajib ada `return nilai;` | Opsional `return;` (tanpa nilai) |
| **Cara panggil** | `var = fungsi();` | `fungsi();` |
| **Dapat disimpan** | ✅ Ya, dalam variabel | ❌ Tidak |
| **Dalam ekspresi** | ✅ Bisa digunakan | ❌ Tidak bisa |
| **Tujuan utama** | Menghasilkan nilai | Melakukan aksi |

---

## Contoh Perbandingan Langsung:

### **Dengan Return Value:**
```cpp
// Fungsi menghitung dan RETURN hasil
int hitungKuadrat(int x) {
    return x * x;
}

int main() {
    int hasil = hitungKuadrat(5);  // Tangkap hasil
    cout << "Kuadrat: " << hasil << endl;
    return 0;
}
```

### **Dengan Void:**
```cpp
// Fungsi menghitung dan PRINT langsung
void cetakKuadrat(int x) {
    int hasil = x * x;
    cout << "Kuadrat: " << hasil << endl;  // Print langsung
}

int main() {
    cetakKuadrat(5);  // Tidak perlu tangkap, langsung print
    return 0;
}
```

**Kapan pakai yang mana?**
- Gunakan **return value** jika hasil perlu **diproses lebih lanjut**
- Gunakan **void** jika hanya perlu **ditampilkan** saja

---

## ⚠️ Kesalahan Umum:

### **❌ Salah: Mencoba Tangkap Void Function**
```cpp
void cetakPesan() {
    cout << "Hello" << endl;
}

int main() {
    string hasil = cetakPesan();  // ERROR! void tidak return nilai
    return 0;
}
```

### **❌ Salah: Void dengan Return Value**
```cpp
void hitung(int x) {
    return x * 2;  // ERROR! void tidak boleh return nilai
}
```

### **✅ Benar: Panggil Void Langsung**
```cpp
void cetakPesan() {
    cout << "Hello" << endl;
}

int main() {
    cetakPesan();  // Panggil langsung ✓
    return 0;
}
```

---

### 💡 **Prinsip Penting:**
> Fungsi void **melakukan** sesuatu (action), bukan **menghasilkan** sesuatu (result). Fokus pada **proses**, bukan **output**.

---

---

# FUNGSI DENGAN PARAMETER

## Karakteristik:

> **Fungsi dengan parameter adalah fungsi yang menerima input (data) dari pemanggil untuk diproses di dalam fungsi.**

### **Ciri-Ciri:**
- ✅ Ada **parameter** dalam tanda kurung
- ✅ Parameter berfungsi sebagai **input**
- ✅ Saat dipanggil, harus diberi **argument**
- ✅ Jumlah dan tipe argument harus sesuai

---

## Kapan Menggunakan Fungsi dengan Parameter?

### **Gunakan ketika:**
1. Fungsi memerlukan **data dari luar** untuk diproses
2. Fungsi melakukan operasi pada **data yang bervariasi**
3. Fungsi perlu **fleksibilitas** input
4. Hasil fungsi tergantung pada **input** yang diberikan

---

## Jenis Berdasarkan Jumlah Parameter:

### **1. Single Parameter (1 Parameter)**

```cpp
// Fungsi menghitung kuadrat dari sebuah angka
int kuadrat(int angka) {
    return angka * angka;
}
```

**Penggunaan:**
```cpp
int main() {
    cout << kuadrat(5) << endl;   // Output: 25
    cout << kuadrat(10) << endl;  // Output: 100
    return 0;
}
```

---

### **2. Multiple Parameters (Banyak Parameter)**

```cpp
// Fungsi menghitung luas persegi panjang
int hitungLuas(int panjang, int lebar) {
    return panjang * lebar;
}

// Fungsi menampilkan biodata
void tampilkanBiodata(string nama, int umur, string kota) {
    cout << "Nama: " << nama << endl;
    cout << "Umur: " << umur << " tahun" << endl;
    cout << "Kota: " << kota << endl;
}
```

**Penggunaan:**
```cpp
int main() {
    // Fungsi dengan 2 parameter
    int luas = hitungLuas(10, 5);
    cout << "Luas: " << luas << endl;  // Output: Luas: 50
    
    // Fungsi dengan 3 parameter
    tampilkanBiodata("Budi", 20, "Makassar");
    /* Output:
    Nama: Budi
    Umur: 20 tahun
    Kota: Makassar
    */
    
    return 0;
}
```

---

## Contoh 1: Fungsi Validasi dengan Parameter

```cpp
// Fungsi mengecek apakah nilai memenuhi batas minimum
bool cekNilaiValid(int nilai, int batasMinimum) {
    return (nilai >= batasMinimum);
}
```

**Penggunaan:**
```cpp
int main() {
    int nilaiUjian = 75;
    int batasLulus = 70;
    
    if (cekNilaiValid(nilaiUjian, batasLulus)) {
        cout << "LULUS" << endl;
    } else {
        cout << "TIDAK LULUS" << endl;
    }
    // Output: LULUS
    
    return 0;
}
```

**Keuntungan:** Batas minimum dapat diubah-ubah (fleksibel)

---

## Contoh 2: Fungsi Perhitungan dengan Parameter

```cpp
// Fungsi menghitung gaji berdasarkan jam kerja dan upah per jam
float hitungGaji(int jamKerja, float upahPerJam) {
    float gajiTotal = jamKerja * upahPerJam;
    
    // Jika lembur (> 40 jam), tambah bonus 50%
    if (jamKerja > 40) {
        int jamLembur = jamKerja - 40;
        float bonusLembur = jamLembur * upahPerJam * 0.5;
        gajiTotal += bonusLembur;
    }
    
    return gajiTotal;
}
```

**Penggunaan:**
```cpp
int main() {
    float gaji1 = hitungGaji(40, 50000);  // Tanpa lembur
    cout << "Gaji 1: Rp " << gaji1 << endl;
    // Output: Gaji 1: Rp 2000000
    
    float gaji2 = hitungGaji(50, 50000);  // Dengan lembur 10 jam
    cout << "Gaji 2: Rp " << gaji2 << endl;
    // Output: Gaji 2: Rp 2750000
    
    return 0;
}
```

---

## Contoh 3: Fungsi Format dengan Parameter

```cpp
// Fungsi mencetak header dengan judul dan panjang tertentu
void cetakHeader(string judul, int panjangGaris) {
    // Cetak garis atas
    for (int i = 0; i < panjangGaris; i++) {
        cout << "=";
    }
    cout << endl;
    
    // Cetak judul
    cout << judul << endl;
    
    // Cetak garis bawah
    for (int i = 0; i < panjangGaris; i++) {
        cout << "=";
    }
    cout << endl;
}
```

**Penggunaan:**
```cpp
int main() {
    cetakHeader("MENU UTAMA", 30);
    /* Output:
    ==============================
    MENU UTAMA
    ==============================
    */
    
    cetakHeader("LAPORAN", 20);
    /* Output:
    ====================
    LAPORAN
    ====================
    */
    
    return 0;
}
```

**Keuntungan:** Judul dan panjang garis dapat disesuaikan

---

## Parameter dengan Tipe Data Berbeda:

```cpp
// Fungsi dengan parameter tipe data berbeda-beda
void tampilkanTransaksi(string namaBarang, int jumlah, float harga, bool isPajak) {
    float subtotal = jumlah * harga;
    float total = subtotal;
    
    cout << "Barang: " << namaBarang << endl;
    cout << "Jumlah: " << jumlah << endl;
    cout << "Harga satuan: Rp " << harga << endl;
    cout << "Subtotal: Rp " << subtotal << endl;
    
    if (isPajak) {
        float pajak = subtotal * 0.1;  // 10%
        total = subtotal + pajak;
        cout << "Pajak (10%): Rp " << pajak << endl;
    }
    
    cout << "Total: Rp " << total << endl;
}
```

**Penggunaan:**
```cpp
int main() {
    tampilkanTransaksi("Laptop", 2, 5000000, true);
    /* Output:
    Barang: Laptop
    Jumlah: 2
    Harga satuan: Rp 5000000
    Subtotal: Rp 10000000
    Pajak (10%): Rp 1000000
    Total: Rp 11000000
    */
    
    return 0;
}
```

---

## ⚠️ Aturan Penting:

### **1. Urutan Argument Harus Sesuai**
```cpp
void info(string nama, int umur) {
    cout << nama << " berumur " << umur << endl;
}

int main() {
    // ✅ BENAR
    info("Budi", 20);  // Output: Budi berumur 20
    
    // ❌ SALAH (tidak akan compile jika tipe berbeda)
    // info(20, "Budi");  // ERROR!
    
    return 0;
}
```

### **2. Jumlah Argument Harus Sesuai**
```cpp
int tambah(int a, int b) {
    return a + b;
}

int main() {
    // ✅ BENAR
    tambah(5, 3);
    
    // ❌ SALAH
    // tambah(5);        // ERROR! kurang argument
    // tambah(5, 3, 2);  // ERROR! kelebihan argument
    
    return 0;
}
```

---

### 💡 **Prinsip Penting:**
> Parameter membuat fungsi **fleksibel** dan **reusable**. Fungsi yang sama dapat digunakan dengan **input berbeda** untuk menghasilkan **output berbeda**.

---

---

# FUNGSI TANPA PARAMETER

## Karakteristik:

> **Fungsi tanpa parameter adalah fungsi yang TIDAK menerima input dari luar. Fungsi ini bekerja dengan data yang sudah ada di dalamnya atau menghasilkan sesuatu tanpa perlu input.**

### **Ciri-Ciri:**
- ✅ Tanda kurung **kosong** `()`
- ✅ **TIDAK** ada parameter list
- ✅ Dipanggil **tanpa** argument
- ✅ Data berasal dari dalam fungsi atau global

---

## Kapan Menggunakan Fungsi Tanpa Parameter?

### **Gunakan ketika:**
1. Fungsi tidak memerlukan **input eksternal**
2. Fungsi menggunakan **data tetap/konstan**
3. Fungsi menghasilkan **nilai acak/random**
4. Fungsi melakukan **aksi standar** yang tidak perlu kustomisasi

---

## Contoh 1: Fungsi Tanpa Parameter - Menampilkan Sesuatu

```cpp
// Fungsi menampilkan menu (selalu sama)
void tampilkanMenu() {
    cout << "===== MENU UTAMA =====" << endl;
    cout << "1. Input Data" << endl;
    cout << "2. Lihat Data" << endl;
    cout << "3. Hapus Data" << endl;
    cout << "4. Keluar" << endl;
    cout << "======================" << endl;
}
```

**Penggunaan:**
```cpp
int main() {
    tampilkanMenu();  // Panggil tanpa argument
    
    /* Output:
    ===== MENU UTAMA =====
    1. Input Data
    2. Lihat Data
    3. Hapus Data
    4. Keluar
    ======================
    */
    
    return 0;
}
```

**Analisis:**
- Tidak perlu parameter karena menu selalu **sama**
- Tidak ada yang perlu di-kustomisasi

---

## Contoh 2: Fungsi Tanpa Parameter - Menghasilkan Nilai

```cpp
// Fungsi menghasilkan angka acak 1-100
int getAngkaAcak() {
    return (rand() % 100) + 1;
}

// Fungsi mendapatkan tahun saat ini (contoh sederhana)
int getTahunSekarang() {
    return 2025;  // Dalam praktik nyata bisa pakai library time
}
```

**Penggunaan:**
```cpp
int main() {
    srand(time(0));  // Inisialisasi random seed
    
    // Fungsi dipanggil berkali-kali, hasilkan nilai berbeda
    cout << "Angka acak 1: " << getAngkaAcak() << endl;
    cout << "Angka acak 2: " << getAngkaAcak() << endl;
    cout << "Angka acak 3: " << getAngkaAcak() << endl;
    
    cout << "Tahun: " << getTahunSekarang() << endl;
    
    return 0;
}
```

---

## Contoh 3: Fungsi Tanpa Parameter - Interaksi User

```cpp
// Fungsi mengambil input nama dari user
string getNama() {
    string nama;
    cout << "Masukkan nama Anda: ";
    getline(cin, nama);
    return nama;
}

// Fungsi mengambil input umur dari user
int getUmur() {
    int umur;
    cout << "Masukkan umur Anda: ";
    cin >> umur;
    return umur;
}
```

**Penggunaan:**
```cpp
int main() {
    // Fungsi langsung mengambil input dari user
    string namaUser = getNama();
    int umurUser = getUmur();
    
    cout << "\nData Anda:" << endl;
    cout << "Nama: " << namaUser << endl;
    cout << "Umur: " << umurUser << endl;
    
    return 0;
}
```

**Analisis:**
- Tidak perlu parameter karena fungsi **sendiri** yang mengambil input
- Input berasal dari **dalam fungsi**, bukan dari argument

---

## Contoh 4: Fungsi Tanpa Parameter - Konstanta

```cpp
// Fungsi mengembalikan nilai konstanta PI
float getPi() {
    return 3.14159;
}

// Fungsi mengembalikan kecepatan cahaya (m/s)
long getKecepatanCahaya() {
    return 299792458;
}
```

**Penggunaan:**
```cpp
int main() {
    // Tidak perlu parameter karena nilai selalu sama
    float pi = getPi();
    cout << "Pi: " << pi << endl;
    
    long c = getKecepatanCahaya();
    cout << "Kecepatan cahaya: " << c << " m/s" << endl;
    
    return 0;
}
```

---

## Perbandingan: Dengan vs Tanpa Parameter

### **Fungsi DENGAN Parameter (Fleksibel):**
```cpp
// Dapat cetak pesan apa saja
void cetakPesan(string pesan) {
    cout << pesan << endl;
}

int main() {
    cetakPesan("Hello");      // Output: Hello
    cetakPesan("Selamat");    // Output: Selamat
    cetakPesan("Halo");       // Output: Halo
    return 0;
}
```

### **Fungsi TANPA Parameter (Tetap):**
```cpp
// Hanya bisa cetak "Hello World"
void cetakHelloWorld() {
    cout << "Hello World" << endl;
}

int main() {
    cetakHelloWorld();  // Output: Hello World
    cetakHelloWorld();  // Output: Hello World (selalu sama)
    return 0;
}
```

---

## Kapan Pakai Yang Mana?

| Situasi | Parameter | Tanpa Parameter |
|---------|-----------|-----------------|
| Output selalu sama | ❌ Tidak perlu | ✅ Cocok |
| Output bervariasi | ✅ Perlu | ❌ Tidak cocok |
| Butuh fleksibilitas | ✅ Perlu | ❌ Tidak cocok |
| Fungsi ambil input sendiri | ❌ Tidak perlu | ✅ Cocok |
| Data dari eksternal | ✅ Perlu | ❌ Tidak cocok |

---

## ⚠️ Kesalahan Umum:

### **❌ Salah: Beri Argument pada Fungsi Tanpa Parameter**
```cpp
void sapa() {
    cout << "Halo!" << endl;
}

int main() {
    sapa("Budi");  // ERROR! Fungsi tidak punya parameter
    return 0;
}
```

### **✅ Benar: Panggil Tanpa Argument**
```cpp
int main() {
    sapa();  // ✓ Benar
    return 0;
}
```

---

### 💡 **Prinsip Penting:**
> Fungsi tanpa parameter cocok untuk operasi yang **tidak memerlukan kustomisasi** atau **data sudah tersedia** di dalam fungsi.

---

---

# KOMBINASI 4 JENIS FUNGSI

## Tabel Klasifikasi Lengkap:

| No | Return Value | Parameter | Contoh Signature | Contoh Fungsi |
|----|--------------|-----------|------------------|---------------|
| **1** | ✅ Ada | ✅ Ada | `int tambah(int a, int b)` | Perhitungan, konversi |
| **2** | ✅ Ada | ❌ Tidak | `int getAngkaAcak()` | Generator, getter |
| **3** | ❌ Void | ✅ Ada | `void printAngka(int n)` | Display, print |
| **4** | ❌ Void | ❌ Tidak | `void clearScreen()` | Aksi standar |

---

## Contoh Implementasi Setiap Jenis:

### **JENIS 1: Return Value + Parameter**

```cpp
// Fungsi menghitung diskon berdasarkan total belanja
float hitungDiskon(float totalBelanja, float persenDiskon) {
    float diskon = totalBelanja * (persenDiskon / 100.0);
    return diskon;
}
```

**Penggunaan:**
```cpp
int main() {
    float total = 1000000;
    float persen = 10;
    
    float potongan = hitungDiskon(total, persen);
    cout << "Diskon: Rp " << potongan << endl;
    // Output: Diskon: Rp 100000
    
    return 0;
}
```

**Karakteristik:**
- ✅ Menerima input (total belanja dan persen)
- ✅ Mengembalikan hasil (nilai diskon)
- ✅ Paling fleksibel dan sering digunakan

---

### **JENIS 2: Return Value + Tanpa Parameter**

```cpp
// Fungsi menghasilkan nomor ID otomatis (auto increment)
int generateID() {
    static int lastID = 1000;  // Static: nilai bertahan antar pemanggilan
    lastID++;
    return lastID;
}
```

**Penggunaan:**
```cpp
int main() {
    cout << "ID 1: " << generateID() << endl;  // Output: ID 1: 1001
    cout << "ID 2: " << generateID() << endl;  // Output: ID 2: 1002
    cout << "ID 3: " << generateID() << endl;  // Output: ID 3: 1003
    
    return 0;
}
```

**Karakteristik:**
- ❌ Tidak perlu input
- ✅ Mengembalikan hasil
- ✅ Cocok untuk generator, factory function

---

### **JENIS 3: Void + Parameter**

```cpp
// Fungsi menggambar kotak dengan karakter tertentu
void gambarKotak(int panjang, int lebar, char karakter) {
    for (int i = 0; i < lebar; i++) {
        for (int j = 0; j < panjang; j++) {
            cout << karakter;
        }
        cout << endl;
    }
}
```

**Penggunaan:**
```cpp
int main() {
    gambarKotak(5, 3, '*');
    /* Output:
    *****
    *****
    *****
    */
    
    cout << endl;
    
    gambarKotak(8, 2, '#');
    /* Output:
    ########
    ########
    */
    
    return 0;
}
```

**Karakteristik:**
- ✅ Menerima input (ukuran dan karakter)
- ❌ Tidak mengembalikan nilai
- ✅ Fokus pada tampilan/output

---

### **JENIS 4: Void + Tanpa Parameter**

```cpp
// Fungsi menampilkan garis pemisah standar
void tampilkanGarisPemisah() {
    cout << "========================================" << endl;
}

// Fungsi membersihkan layar (konsep, tidak benar-benar clear)
void clearScreen() {
    for (int i = 0; i < 50; i++) {
        cout << endl;
    }
}
```

**Penggunaan:**
```cpp
int main() {
    cout << "Bagian 1" << endl;
    tampilkanGarisPemisah();
    
    cout << "Bagian 2" << endl;
    tampilkanGarisPemisah();
    
    /* Output:
    Bagian 1
    ========================================
    Bagian 2
    ========================================
    */
    
    return 0;
}
```

**Karakteristik:**
- ❌ Tidak perlu input
- ❌ Tidak mengembalikan nilai
- ✅ Aksi sederhana yang standar

---

## Program Lengkap Menggunakan Ke-4 Jenis:

```cpp
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

// JENIS 1: Return + Parameter
int tambah(int a, int b) {
    return a + b;
}

// JENIS 2: Return + Tanpa Parameter
int getAngkaRandom() {
    return (rand() % 10) + 1;
}

// JENIS 3: Void + Parameter
void tampilkanHasil(int hasil) {
    cout << "Hasil: " << hasil << endl;
}

// JENIS 4: Void + Tanpa Parameter
void tampilkanHeader() {
    cout << "===== PROGRAM KALKULATOR =====" << endl;
}

int main() {
    srand(time(0));
    
    // Gunakan JENIS 4
    tampilkanHeader();
    
    // Gunakan JENIS 2 (2x)
    int angka1 = getAngkaRandom();
    int angka2 = getAngkaRandom();
    
    cout << "Angka 1: " << angka1 << endl;
    cout << "Angka 2: " << angka2 << endl;
    
    // Gunakan JENIS 1
    int jumlah = tambah(angka1, angka2);
    
    // Gunakan JENIS 3
    tampilkanHasil(jumlah);
    
    return 0;
}

/* Contoh Output:
===== PROGRAM KALKULATOR =====
Angka 1: 7
Angka 2: 3
Hasil: 10
*/
```

---

### 💡 **Kesimpulan:**
> Keempat jenis fungsi memiliki **kegunaan spesifik**. Pemilihan jenis fungsi tergantung pada:
> 1. Apakah perlu **input** dari luar? → Tentukan parameter
> 2. Apakah perlu **output** untuk diproses? → Tentukan return type
> 
> Kombinasi keduanya memberikan **fleksibilitas maksimal** dalam programming!

---

---

# LATIHAN MINI: IDENTIFIKASI JENIS FUNGSI

## Soal:

Identifikasi **return type**, **parameter**, dan **jenis** masing-masing fungsi berikut:

---

### **Fungsi 1:**
```cpp
float hitungRataRata(float a, float b, float c) {
    return (a + b + c) / 3.0;
}
```

**Jawaban:**
- Return type: `float` ✅
- Parameter: 3 parameter (`float a, float b, float c`) ✅
- **JENIS: Return Value + Parameter**

---

### **Fungsi 2:**
```cpp
void cetakBintang(int jumlah) {
    for (int i = 0; i < jumlah; i++) {
        cout << "*";
    }
    cout << endl;
}
```

**Jawaban:**
- Return type: `void` ❌ (tidak return)
- Parameter: 1 parameter (`int jumlah`) ✅
- **JENIS: Void + Parameter**

---

### **Fungsi 3:**
```cpp
string getUsername() {
    string nama;
    cout << "Masukkan username: ";
    cin >> nama;
    return nama;
}
```

**Jawaban:**
- Return type: `string` ✅
- Parameter: tidak ada parameter ❌
- **JENIS: Return Value + Tanpa Parameter**

---

### **Fungsi 4:**
```cpp
void tampilkanMenu() {
    cout << "1. Input" << endl;
    cout << "2. Output" << endl;
    cout << "3. Exit" << endl;
}
```

**Jawaban:**
- Return type: `void` ❌ (tidak return)
- Parameter: tidak ada parameter ❌
- **JENIS: Void + Tanpa Parameter**

---

## Pertanyaan Lanjutan:

### **Pertanyaan 1:**
Jenis fungsi mana yang paling cocok untuk:
- Menghitung luas lingkaran?
- Menampilkan logo aplikasi?
- Generate password random?
- Print data mahasiswa?

**Jawaban:**
- Menghitung luas lingkaran → **Jenis 1** (return + parameter)
- Menampilkan logo aplikasi → **Jenis 4** (void + tanpa parameter)
- Generate password random → **Jenis 2** (return + tanpa parameter)
- Print data mahasiswa → **Jenis 3** (void + parameter)

---

### 🎯 **Challenge:**
Coba buat sendiri **4 fungsi** (masing-masing 1 untuk setiap jenis) untuk sistem **perpustakaan**!

---

---

# RANGKUMAN BAGIAN 4

## Poin-Poin Penting:

### ✅ **Klasifikasi Fungsi:**
Fungsi diklasifikasikan berdasarkan:
1. **Return Value** → Ada (int, float, dll) atau Tidak (void)
2. **Parameter** → Ada atau Tidak Ada

### ✅ **4 Jenis Fungsi:**
1. **Return + Parameter** - Paling fleksibel
2. **Return + Tanpa Parameter** - Generator, getter
3. **Void + Parameter** - Display, print
4. **Void + Tanpa Parameter** - Aksi standar

### ✅ **Fungsi Return Value:**
- Menghasilkan nilai yang bisa digunakan
- Wajib ada `return` statement
- Dapat ditangkap dalam variabel

### ✅ **Fungsi Void:**
- Tidak menghasilkan nilai
- Fokus pada aksi/proses
- Dipanggil langsung tanpa assignment

### ✅ **Fungsi dengan Parameter:**
- Fleksibel, dapat menerima input berbeda
- Jumlah dan urutan argument harus sesuai

### ✅ **Fungsi Tanpa Parameter:**
- Untuk operasi yang tidak butuh input
- Data berasal dari dalam fungsi

---

## Transisi ke Materi Selanjutnya:

> Sekarang kita sudah memahami **jenis-jenis fungsi** berdasarkan return value dan parameter.
> 
> Selanjutnya, kita akan mempelajari lebih dalam tentang **PARAMETER & ARGUMENT** dan konsep **PASS BY VALUE**! 🚀

---

### 🤔 **Pertanyaan untuk Refleksi:**

1. Jika fungsi perlu menerima input dan mengembalikan hasil, jenis apa yang cocok?
2. Kapan sebaiknya menggunakan fungsi void?
3. Apa keuntungan fungsi dengan parameter dibanding tanpa parameter?
4. Bisakah fungsi void memiliki parameter? Berikan contoh!

---

**Pastikan Anda memahami jenis-jenis fungsi sebelum melanjutkan!**

---
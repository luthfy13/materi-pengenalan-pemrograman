# BAGIAN 3: ANATOMI FUNGSI

## Pengenalan Pemrograman - Pekan 9

---

---

# STRUKTUR DASAR FUNGSI DALAM C++

## Template Umum Fungsi:

```cpp
return_type nama_fungsi(parameter_list) {
    // body fungsi (isi fungsi)
    // ... instruksi-instruksi ...
    return value;  // jika ada return value
}
```

---

## Penjelasan Setiap Komponen:

### 1️⃣ **return_type** 
→ Tipe data yang dikembalikan fungsi

### 2️⃣ **nama_fungsi** 
→ Identitas/nama fungsi (harus unik)

### 3️⃣ **parameter_list** 
→ Daftar parameter (input fungsi)

### 4️⃣ **body fungsi** 
→ Kode yang dijalankan fungsi

### 5️⃣ **return value** 
→ Nilai yang dikembalikan (jika ada)

---

## Visualisasi dengan Warna:

```cpp
[return_type] [nama_fungsi]([parameter_list]) {
    ↑              ↑              ↑
    │              │              └─ INPUT
    │              └─ IDENTITAS
    └─ OUTPUT TYPE
    
    // [body fungsi]
    //    ↑
    //    └─ PROSES
    
    return [value];
           ↑
           └─ OUTPUT
}
```

---

### 📌 **Catatan Penting:**
> Kelima komponen ini membentuk struktur lengkap sebuah fungsi. Setiap komponen memiliki peran penting dan harus ditulis dengan benar sesuai aturan sintaks C++.

---

---

# KOMPONEN FUNGSI #1: RETURN TYPE

## Apa Itu Return Type?

> **Return type adalah tipe data dari nilai yang dikembalikan oleh fungsi.**

---

## Penjelasan Detail:

### **Return type menentukan:**
- Jenis data apa yang akan dikembalikan fungsi
- Harus ditulis di **paling awal** sebelum nama fungsi
- Harus sesuai dengan tipe data yang di-return di body fungsi

---

## Jenis-Jenis Return Type:

### 1. **Tipe Data Primitif:**

| Return Type | Artinya | Contoh Penggunaan |
|-------------|---------|-------------------|
| `int` | Mengembalikan bilangan bulat | Fungsi hitung, fungsi counter |
| `float` | Mengembalikan bilangan desimal presisi rendah | Fungsi perhitungan sederhana |
| `double` | Mengembalikan bilangan desimal presisi tinggi | Fungsi perhitungan ilmiah |
| `char` | Mengembalikan satu karakter | Fungsi konversi, fungsi validasi |
| `bool` | Mengembalikan true/false | Fungsi pengecekan, fungsi validasi |

### 2. **Tipe Data Khusus:**

| Return Type | Artinya | Kapan Digunakan |
|-------------|---------|-----------------|
| `void` | **Tidak mengembalikan nilai** | Fungsi untuk display, print, atau proses tanpa output |
| `string` | Mengembalikan teks/string | Fungsi manipulasi teks |

---

## Contoh Return Type dalam Deklarasi Fungsi:

```cpp
// Return type: int (mengembalikan bilangan bulat)
int tambah(int a, int b) {
    return a + b;  // harus return int
}

// Return type: float (mengembalikan bilangan desimal)
float hitungRataRata(float a, float b) {
    return (a + b) / 2.0;  // harus return float
}

// Return type: bool (mengembalikan true/false)
bool cekGenap(int angka) {
    return (angka % 2 == 0);  // harus return bool
}

// Return type: void (tidak mengembalikan nilai)
void tampilkanPesan() {
    cout << "Hello World!" << endl;
    // tidak ada return value
}
```

---

## ⚠️ **Aturan Penting:**

### 1. **Return type HARUS sesuai dengan nilai yang di-return**

```cpp
// ✅ BENAR: return type dan return value sesuai
int kali(int a, int b) {
    return a * b;  // return int ✓
}

// ❌ SALAH: return type dan return value tidak sesuai
int bagi(int a, int b) {
    return (float)a / b;  // return float, tapi dideklarasi int ✗
}
// Solusi: ubah return type menjadi float
```

### 2. **Jika return type void, tidak perlu return statement**

```cpp
// ✅ BENAR: void tanpa return
void cetak(int x) {
    cout << x << endl;
}

// ✅ BENAR: void dengan return tanpa nilai (untuk exit)
void cetak(int x) {
    if (x < 0) return;  // keluar dari fungsi
    cout << x << endl;
}

// ❌ SALAH: void dengan return value
void cetak(int x) {
    return x;  // ERROR! void tidak boleh return nilai
}
```

### 3. **Jika return type bukan void, WAJIB ada return statement**

```cpp
// ❌ SALAH: tidak ada return
int tambah(int a, int b) {
    int hasil = a + b;
    // tidak ada return! ERROR!
}

// ✅ BENAR: ada return
int tambah(int a, int b) {
    int hasil = a + b;
    return hasil;  // ✓
}
```

---

### 💡 **Tips Memilih Return Type:**

1. **Jika fungsi menghasilkan nilai** → gunakan tipe data sesuai nilai (int, float, bool, dll)
2. **Jika fungsi hanya menampilkan/mencetak** → gunakan `void`
3. **Jika fungsi untuk validasi/pengecekan** → gunakan `bool`
4. **Jika fungsi menghasilkan teks** → gunakan `string`

---

---

# KOMPONEN FUNGSI #2: NAMA FUNGSI

## Apa Itu Nama Fungsi?

> **Nama fungsi adalah identitas unik yang digunakan untuk memanggil fungsi tersebut.**

---

## Aturan Penamaan Fungsi dalam C++:

### ✅ **Aturan WAJIB (Sintaks):**

1. **Harus dimulai dengan huruf atau underscore (_)**
   - ✅ `hitungLuas`, `_fungsi`, `Fungsi123`
   - ❌ `123fungsi`, `@fungsi`, `fungsi-saya`

2. **Hanya boleh berisi huruf, angka, dan underscore**
   - ✅ `hitung_luas`, `fungsi2`, `myFunction`
   - ❌ `fungsi-ku`, `fungsi@1`, `fungsi ku`

3. **Case-sensitive (huruf besar/kecil dibedakan)**
   - `hitungLuas` ≠ `HitungLuas` ≠ `hitungluas`

4. **Tidak boleh menggunakan reserved keywords C++**
   - ❌ `int`, `return`, `for`, `while`, `if`
   - ✅ `getInt`, `returnValue`, `loopFor`

---

## 📝 **Convention (Konvensi) Penamaan:**

Meskipun tidak wajib, berikut adalah praktik penamaan yang baik:

### **1. Gunakan Nama yang Deskriptif**

```cpp
// ❌ BURUK: nama tidak jelas
int f(int x, int y) {
    return x * y;
}

// ✅ BAIK: nama menjelaskan fungsi
int hitungLuas(int panjang, int lebar) {
    return panjang * lebar;
}
```

### **2. Gunakan Verb (Kata Kerja) untuk Fungsi yang Melakukan Aksi**

```cpp
// ✅ Contoh yang BAIK:
void tampilkanMenu()      // menampilkan
int hitungTotal()         // menghitung
bool cekValid()           // mengecek
void cetakLaporan()       // mencetak
void simpanData()         // menyimpan
```

### **3. Gunakan Noun (Kata Benda) untuk Fungsi yang Mengembalikan Nilai**

```cpp
// ✅ Contoh yang BAIK:
int jumlahSiswa()         // mendapatkan jumlah siswa
float nilaiRataRata()     // mendapatkan nilai rata-rata
string namaUser()         // mendapatkan nama user
```

### **4. Pilih Salah Satu Style dan Konsisten**

#### **a) camelCase** (huruf kecil di awal, huruf besar di kata berikutnya)
```cpp
void hitungRataRata()
void tampilkanHasil()
int dapatkanNilai()
```

#### **b) snake_case** (semua huruf kecil, dipisah underscore)
```cpp
void hitung_rata_rata()
void tampilkan_hasil()
int dapatkan_nilai()
```

#### **c) PascalCase** (huruf besar di setiap kata)
```cpp
void HitungRataRata()
void TampilkanHasil()
int DapatkanNilai()
```

> 💡 **Rekomendasi untuk course ini:** Gunakan **camelCase** karena lebih umum di C++

---

## Contoh Penamaan yang BAIK vs BURUK:

| Tujuan Fungsi | ❌ Nama BURUK | ✅ Nama BAIK |
|---------------|---------------|--------------|
| Menjumlahkan 2 angka | `func1`, `j` | `tambah`, `jumlahkanAngka` |
| Mengecek bilangan genap | `cek`, `f2` | `cekGenap`, `isEven` |
| Menampilkan menu | `show`, `m` | `tampilkanMenu`, `displayMenu` |
| Menghitung luas lingkaran | `hitung`, `calc` | `hitungLuasLingkaran`, `luasLingkaran` |
| Mendapatkan input user | `get`, `input` | `getInputUser`, `bacaInput` |

---

## Contoh dalam Kode:

```cpp
// ❌ BURUK: Nama tidak informatif
int f(int x) {
    return x * x;
}

void p(string s) {
    cout << s;
}

// ✅ BAIK: Nama deskriptif dan jelas
int hitungKuadrat(int angka) {
    return angka * angka;
}

void cetakPesan(string pesan) {
    cout << pesan;
}
```

---

### 🎯 **Prinsip Penamaan yang Baik:**

> **"Nama fungsi harus dapat menjelaskan apa yang dilakukan fungsi tanpa perlu membaca isinya."**

Jika orang lain (atau Anda di masa depan) membaca nama fungsi dan langsung paham fungsinya, berarti penamaan Anda sudah baik!

---

---

# KOMPONEN FUNGSI #3: PARAMETER

## Apa Itu Parameter?

> **Parameter adalah variabel yang dideklarasikan dalam tanda kurung fungsi untuk menerima input dari pemanggil fungsi.**

---

## Penjelasan Detail:

### **Parameter berfungsi sebagai:**
- **Input** untuk fungsi
- **Placeholder** untuk nilai yang akan dikirim saat fungsi dipanggil
- **Variabel lokal** yang hanya dapat diakses di dalam fungsi

---

## Format Penulisan Parameter:

```cpp
// Format umum:
return_type nama_fungsi(tipe_data nama_parameter) {
    // ...
}

// Contoh:
int tambah(int angka1, int angka2) {
    //         ↑         ↑
    //      parameter  parameter
}
```

---

## Jenis Parameter Berdasarkan Jumlah:

### **1. Tanpa Parameter (Zero Parameter)**

```cpp
// Fungsi tanpa parameter: tanda kurung kosong
void tampilkanSalam() {
    cout << "Selamat datang!" << endl;
}

int ambilAngkaAcak() {
    return rand() % 100;
}
```

**Kapan digunakan?**
- Fungsi tidak memerlukan input dari luar
- Fungsi menggunakan data yang sudah ada di dalam fungsi

---

### **2. Satu Parameter (Single Parameter)**

```cpp
// Fungsi dengan 1 parameter
void cetakAngka(int angka) {
    cout << "Angka: " << angka << endl;
}

int hitungKuadrat(int bilangan) {
    return bilangan * bilangan;
}

bool cekGenap(int num) {
    return (num % 2 == 0);
}
```

**Format:** `tipe_data nama_parameter`

---

### **3. Banyak Parameter (Multiple Parameters)**

```cpp
// Fungsi dengan 2 parameter
int tambah(int a, int b) {
    return a + b;
}

// Fungsi dengan 3 parameter
float hitungLuasSegitiga(float alas, float tinggi, float sisi) {
    // ...
}

// Fungsi dengan 4 parameter
void tampilkanMahasiswa(string nama, string nim, int semester, float ipk) {
    cout << "Nama: " << nama << endl;
    cout << "NIM: " << nim << endl;
    cout << "Semester: " << semester << endl;
    cout << "IPK: " << ipk << endl;
}
```

**Format:** parameter dipisahkan dengan **koma (,)**

**Sintaks:**
```cpp
tipe_data1 param1, tipe_data2 param2, tipe_data3 param3
```

---

## Aturan Penulisan Parameter:

### ✅ **Aturan WAJIB:**

1. **Setiap parameter HARUS memiliki tipe data**
   ```cpp
   // ❌ SALAH: tipe data tidak lengkap
   int tambah(int a, b) {  // b tidak punya tipe data!
       return a + b;
   }
   
   // ✅ BENAR: setiap parameter punya tipe data
   int tambah(int a, int b) {
       return a + b;
   }
   ```

2. **Parameter dipisahkan dengan koma**
   ```cpp
   // ✅ BENAR
   float hitung(float x, float y, float z)
   
   // ❌ SALAH
   float hitung(float x y z)  // tidak ada koma
   ```

3. **Nama parameter tidak boleh sama dalam satu fungsi**
   ```cpp
   // ❌ SALAH: nama parameter duplikat
   int kali(int x, int x) {
       return x * x;  // bingung x yang mana?
   }
   
   // ✅ BENAR: nama parameter unik
   int kali(int x, int y) {
       return x * y;
   }
   ```

---

## Parameter dengan Tipe Data Berbeda:

```cpp
// Parameter dapat memiliki tipe data yang berbeda-beda
void tampilkanProfil(string nama, int umur, float tinggi, bool menikah) {
    //                  ↑ string   ↑ int   ↑ float   ↑ bool
    cout << "Nama: " << nama << endl;
    cout << "Umur: " << umur << " tahun" << endl;
    cout << "Tinggi: " << tinggi << " cm" << endl;
    cout << "Status: " << (menikah ? "Menikah" : "Belum") << endl;
}
```

---

## Parameter sebagai Variabel Lokal:

```cpp
int hitungLuas(int panjang, int lebar) {
    // panjang dan lebar adalah variabel lokal
    // hanya dapat diakses di dalam fungsi ini
    
    int luas = panjang * lebar;
    return luas;
}

int main() {
    int hasil = hitungLuas(5, 3);
    
    // ❌ ERROR: panjang dan lebar tidak dapat diakses di sini
    cout << panjang;  // ERROR!
}
```

---

### 💡 **Tips Penamaan Parameter:**

1. **Gunakan nama yang deskriptif**
   ```cpp
   // ❌ BURUK
   float f(float a, float b) { ... }
   
   // ✅ BAIK
   float hitungLuas(float panjang, float lebar) { ... }
   ```

2. **Sesuaikan dengan konteks fungsi**
   ```cpp
   void hitungNilaiAkhir(float uts, float uas, float tugas) {
       // nama parameter sesuai dengan konteks nilai akademik
   }
   ```

3. **Konsisten dengan convention**
   ```cpp
   // camelCase
   void hitungGaji(int jamKerja, int upahPerJam) { ... }
   
   // snake_case
   void hitung_gaji(int jam_kerja, int upah_per_jam) { ... }
   ```

---

### 📌 **Kesimpulan:**
> Parameter adalah cara fungsi menerima input dari luar. Jumlah dan tipe parameter harus sesuai dengan kebutuhan fungsi.

---

---

# KOMPONEN FUNGSI #4: BODY FUNGSI & RETURN STATEMENT

## Apa Itu Body Fungsi?

> **Body fungsi adalah blok kode yang berisi instruksi-instruksi yang akan dijalankan ketika fungsi dipanggil.**

---

## Struktur Body Fungsi:

```cpp
return_type nama_fungsi(parameter_list) {
    // ← Buka kurung kurawal: AWAL body fungsi
    
    // Instruksi 1
    // Instruksi 2
    // Instruksi 3
    // ...
    
    return value;  // (jika ada)
    
}   // ← Tutup kurung kurawal: AKHIR body fungsi
```

---

## Isi Body Fungsi:

Body fungsi dapat berisi **semua jenis statement** yang sudah kita pelajari:

### 1️⃣ **Deklarasi Variabel Lokal**
```cpp
int hitungLuas(int p, int l) {
    int luas;  // variabel lokal
    luas = p * l;
    return luas;
}
```

### 2️⃣ **Operasi Aritmatika**
```cpp
float hitungRataRata(float a, float b, float c) {
    float total = a + b + c;
    float rata = total / 3.0;
    return rata;
}
```

### 3️⃣ **Struktur Kontrol (if-else, switch)**
```cpp
string tentukanGrade(int nilai) {
    if (nilai >= 80) {
        return "A";
    } else if (nilai >= 70) {
        return "B";
    } else {
        return "C";
    }
}
```

### 4️⃣ **Loop (for, while, do-while)**
```cpp
int hitungFaktorial(int n) {
    int hasil = 1;
    for (int i = 1; i <= n; i++) {
        hasil *= i;
    }
    return hasil;
}
```

### 5️⃣ **Input/Output**
```cpp
void inputData() {
    int angka;
    cout << "Masukkan angka: ";
    cin >> angka;
    cout << "Anda memasukkan: " << angka << endl;
}
```

### 6️⃣ **Memanggil Fungsi Lain**
```cpp
int hitungTotalHarga(int jumlah, int harga) {
    int subtotal = jumlah * harga;
    float pajak = hitungPajak(subtotal);  // panggil fungsi lain
    return subtotal + pajak;
}
```

---

## Return Statement: Pengertian dan Aturan

### **Apa Itu Return Statement?**

> **Return statement adalah perintah untuk mengembalikan nilai dari fungsi ke pemanggil dan menghentikan eksekusi fungsi.**

---

### **Format Return Statement:**

```cpp
return nilai_yang_dikembalikan;
```

atau

```cpp
return ekspresi;
```

---

### **Cara Kerja Return:**

```cpp
int tambah(int a, int b) {
    int hasil = a + b;
    return hasil;       // ← Eksekusi fungsi BERHENTI di sini
    
    cout << "Text ini tidak akan pernah dijalankan!";  // Unreachable code
}
```

---

## Aturan Return Statement:

### ✅ **Aturan 1: Return Type Harus Sesuai**

```cpp
// ✅ BENAR: return int, fungsi return type int
int kali(int x, int y) {
    return x * y;  // x * y menghasilkan int ✓
}

// ❌ SALAH: return float, fungsi return type int
int bagi(int x, int y) {
    return (float)x / y;  // (float)x/y menghasilkan float ✗
}
// Solusi: ubah return type menjadi float
```

---

### ✅ **Aturan 2: Fungsi Non-Void WAJIB Punya Return**

```cpp
// ❌ SALAH: tidak ada return
int tambah(int a, int b) {
    int hasil = a + b;
    // tidak return! ERROR!
}

// ✅ BENAR: ada return
int tambah(int a, int b) {
    int hasil = a + b;
    return hasil;  ✓
}
```

---

### ✅ **Aturan 3: Fungsi Void TIDAK Return Nilai**

```cpp
// ✅ BENAR: void tanpa return value
void cetak(int x) {
    cout << x << endl;
}

// ✅ BENAR: void dengan return; (untuk exit awal)
void cetak(int x) {
    if (x < 0) {
        return;  // keluar dari fungsi tanpa nilai
    }
    cout << x << endl;
}

// ❌ SALAH: void return nilai
void cetak(int x) {
    return x;  // ERROR! void tidak boleh return nilai
}
```

---

### ✅ **Aturan 4: Semua Path Harus Ada Return (untuk non-void)**

```cpp
// ❌ SALAH: tidak semua kondisi ada return
int cekNilai(int x) {
    if (x > 0) {
        return 1;
    } else if (x < 0) {
        return -1;
    }
    // Bagaimana jika x == 0? Tidak ada return! ERROR!
}

// ✅ BENAR: semua kondisi ada return
int cekNilai(int x) {
    if (x > 0) {
        return 1;
    } else if (x < 0) {
        return -1;
    } else {
        return 0;  // handle semua kemungkinan ✓
    }
}

// ✅ ALTERNATIF: return di akhir sebagai default
int cekNilai(int x) {
    if (x > 0) {
        return 1;
    } else if (x < 0) {
        return -1;
    }
    return 0;  // default return
}
```

---

### ✅ **Aturan 5: Return Menghentikan Eksekusi Fungsi**

```cpp
int fungsiDemo(int x) {
    if (x < 0) {
        return -1;  // Jika ini dieksekusi, fungsi LANGSUNG berhenti
    }
    
    // Kode di bawah hanya dijalankan jika x >= 0
    int hasil = x * 2;
    return hasil;
}
```

**Contoh dengan penjelasan:**
```cpp
void contohReturn() {
    cout << "Baris 1" << endl;
    cout << "Baris 2" << endl;
    return;  // ← Fungsi berhenti di sini
    
    // Kode di bawah ini TIDAK AKAN PERNAH dijalankan (unreachable code)
    cout << "Baris 3" << endl;  // ✗ Tidak dieksekusi
    cout << "Baris 4" << endl;  // ✗ Tidak dieksekusi
}
```

---

## Jenis-Jenis Return:

### **1. Return Literal (Nilai Langsung)**
```cpp
int getAngka() {
    return 42;  // return nilai langsung
}

bool getStatus() {
    return true;  // return boolean langsung
}
```

### **2. Return Variabel**
```cpp
int hitung(int x) {
    int hasil = x * 2;
    return hasil;  // return variabel
}
```

### **3. Return Ekspresi**
```cpp
int tambah(int a, int b) {
    return a + b;  // return hasil operasi langsung
}

bool cekGenap(int x) {
    return (x % 2 == 0);  // return hasil kondisi
}
```

### **4. Multiple Return (Lebih dari 1 Return)**
```cpp
int maksimal(int a, int b) {
    if (a > b) {
        return a;  // return pertama
    } else {
        return b;  // return kedua
    }
    // Salah satu return pasti dieksekusi
}
```

---

### 📌 **Kesimpulan:**

> **Body fungsi** berisi semua instruksi yang akan dijalankan.
> 
> **Return statement** mengembalikan hasil dan menghentikan fungsi.
> 
> Return type, return value, dan return statement harus **konsisten dan sesuai**.

---

---

# CONTOH FUNGSI SEDERHANA #1

## Fungsi: Menjumlahkan Dua Angka

```cpp
// Fungsi untuk menjumlahkan 2 angka
int tambah(int a, int b) {
    int hasil = a + b;
    return hasil;
}
```

---

## Analisis Komponen Fungsi:

### 📦 **Annotasi dengan Label:**

```cpp
    int           tambah        (int a, int b)        {
    ↑             ↑             ↑                     ↑
[Return Type]  [Nama Fungsi]  [Parameter List]   [Buka Body]


    int hasil = a + b;
    ↑         ↑
[Variabel   [Operasi
  Lokal]     Aritmatika]


    return hasil;
    ↑      ↑
[Keyword] [Return Value]

}
↑
[Tutup Body]
```

---

## Penjelasan Detail Setiap Baris:

### **Baris 1: Deklarasi Fungsi**
```cpp
int tambah(int a, int b) {
```

| Komponen | Nilai | Penjelasan |
|----------|-------|------------|
| Return type | `int` | Fungsi akan mengembalikan bilangan bulat |
| Nama fungsi | `tambah` | Identitas fungsi, menjelaskan fungsi menjumlahkan |
| Parameter 1 | `int a` | Input pertama bertipe int dengan nama `a` |
| Parameter 2 | `int b` | Input kedua bertipe int dengan nama `b` |

---

### **Baris 2: Proses Perhitungan**
```cpp
    int hasil = a + b;
```

- **Deklarasi variabel lokal** `hasil` bertipe `int`
- **Operasi aritmatika:** `a + b` (menjumlahkan parameter)
- **Assignment:** hasil penjumlahan disimpan di variabel `hasil`

---

### **Baris 3: Return Statement**
```cpp
    return hasil;
```

- **Return** nilai yang tersimpan di variabel `hasil`
- Nilai dikembalikan ke pemanggil fungsi
- Eksekusi fungsi **berhenti** di sini

---

### **Baris 4: Penutup**
```cpp
}
```

- **Tanda kurung kurawal tutup** menandai akhir body fungsi

---

## Cara Menggunakan Fungsi:

```cpp
int main() {
    // Memanggil fungsi dengan argument 5 dan 3
    int hasil = tambah(5, 3);
    
    cout << "Hasil: " << hasil << endl;
    // Output: Hasil: 8
    
    return 0;
}
```

---

## Trace Execution (Pelacakan Eksekusi):

### **Step-by-Step:**

```
1. main() memanggil: tambah(5, 3)
   
2. Masuk ke fungsi tambah:
   - a = 5
   - b = 3
   
3. Eksekusi body:
   - int hasil = a + b
   - hasil = 5 + 3
   - hasil = 8
   
4. Return statement:
   - return hasil
   - mengembalikan nilai 8
   
5. Kembali ke main():
   - int hasil = 8  (menerima return value)
   
6. Output:
   - cout << "Hasil: " << 8 << endl
   - Tampil di layar: Hasil: 8
```

---

## Visualisasi Memory:

```
SEBELUM pemanggilan:
┌─────────────────┐
│   MAIN()        │
│  hasil = ?      │
└─────────────────┘

SAAT pemanggilan tambah(5, 3):
┌─────────────────┐
│   MAIN()        │
│  hasil = ?      │
└─────────────────┘
        ↓ memanggil
┌─────────────────┐
│  TAMBAH()       │
│  a = 5          │
│  b = 3          │
│  hasil = 8      │
└─────────────────┘
        ↓ return 8

SETELAH return:
┌─────────────────┐
│   MAIN()        │
│  hasil = 8      │ ← menerima return value
└─────────────────┘
```

---

### 💡 **Poin Penting:**

> Fungsi `tambah()` dapat dipanggil **berkali-kali** dengan nilai yang berbeda:

```cpp
int x = tambah(10, 20);   // x = 30
int y = tambah(100, 50);  // y = 150
int z = tambah(7, 8);     // z = 15
```

Tidak perlu menulis ulang logika penjumlahan!

---

---

# CONTOH FUNGSI SEDERHANA #2

## Fungsi: Mengecek Bilangan Genap

```cpp
// Fungsi untuk mengecek apakah bilangan genap
bool cekGenap(int angka) {
    if (angka % 2 == 0) {
        return true;
    } else {
        return false;
    }
}
```

---

## Analisis Komponen Fungsi:

### 📦 **Annotasi dengan Label:**

```cpp
    bool          cekGenap      (int angka)           {
    ↑             ↑             ↑                     ↑
[Return Type]  [Nama Fungsi]  [Parameter]        [Buka Body]
 (Boolean)      (Verb+Noun)    (1 parameter)


    if (angka % 2 == 0) {
    ↑   ↑
[Kondisi] [Operasi Modulo: cek sisa bagi 2]


        return true;
        ↑      ↑
    [Keyword] [Return boolean TRUE]
        
    } else {
    
        return false;
        ↑      ↑
    [Keyword] [Return boolean FALSE]
        
    }

}
```

---

## Penjelasan Detail:

### **Return Type: bool**
```cpp
bool cekGenap(int angka)
```

- Return type adalah `bool` (boolean)
- Fungsi akan mengembalikan `true` atau `false`
- Cocok untuk fungsi pengecekan/validasi

---

### **Nama Fungsi: cekGenap**
- Menggunakan **verb** (cek) + **noun** (genap)
- Nama menjelaskan tujuan: mengecek bilangan genap
- Alternatif nama: `isEven`, `isGenap`, `apakahGenap`

---

### **Parameter: int angka**
- Hanya 1 parameter
- Tipe data: `int` (bilangan bulat)
- Nama: `angka` (deskriptif)

---

### **Body Fungsi: Logika Pengecekan**

```cpp
if (angka % 2 == 0) {
    return true;
} else {
    return false;
}
```

**Cara kerja:**
1. `angka % 2` → menghasilkan **sisa bagi** angka dengan 2
2. Jika sisa bagi == 0 → angka genap → return `true`
3. Jika sisa bagi != 0 → angka ganjil → return `false`

**Contoh:**
- `10 % 2 = 0` → genap → return `true`
- `7 % 2 = 1` → ganjil → return `false`

---

### **Alternative: Versi Lebih Ringkas**

```cpp
// Versi original (lebih verbose)
bool cekGenap(int angka) {
    if (angka % 2 == 0) {
        return true;
    } else {
        return false;
    }
}

// Versi ringkas (lebih efisien)
bool cekGenap(int angka) {
    return (angka % 2 == 0);
    // Ekspresi (angka % 2 == 0) sudah menghasilkan true/false
}
```

**Kedua versi menghasilkan output yang sama!**

---

## Cara Menggunakan Fungsi:

```cpp
int main() {
    int bilangan = 10;
    
    // Memanggil fungsi cekGenap
    bool isGenap = cekGenap(bilangan);
    
    if (isGenap) {
        cout << bilangan << " adalah bilangan genap" << endl;
    } else {
        cout << bilangan << " adalah bilangan ganjil" << endl;
    }
    // Output: 10 adalah bilangan genap
    
    return 0;
}
```

---

### **Penggunaan Langsung dalam Kondisi:**

```cpp
int main() {
    int angka = 7;
    
    // Panggil fungsi langsung di dalam if
    if (cekGenap(angka)) {
        cout << "Genap" << endl;
    } else {
        cout << "Ganjil" << endl;
    }
    // Output: Ganjil
    
    return 0;
}
```

---

## Trace Execution dengan Input 10:

### **Step-by-Step:**

```
1. main() memanggil: cekGenap(10)

2. Masuk ke fungsi cekGenap:
   - angka = 10

3. Evaluasi kondisi if:
   - angka % 2
   - 10 % 2 = 0
   - 0 == 0 → TRUE

4. Masuk ke blok if (kondisi true):
   - return true

5. Kembali ke main():
   - bool isGenap = true

6. Evaluasi if di main:
   - if (true) → masuk blok if
   - Output: "10 adalah bilangan genap"
```

---

## Trace Execution dengan Input 7:

### **Step-by-Step:**

```
1. main() memanggil: cekGenap(7)

2. Masuk ke fungsi cekGenap:
   - angka = 7

3. Evaluasi kondisi if:
   - angka % 2
   - 7 % 2 = 1
   - 1 == 0 → FALSE

4. Masuk ke blok else (kondisi false):
   - return false

5. Kembali ke main():
   - bool isGenap = false

6. Evaluasi if di main:
   - if (false) → masuk blok else
   - Output: "7 adalah bilangan ganjil"
```

---

## Contoh Penggunaan Multiple Call:

```cpp
int main() {
    cout << "2 genap? " << (cekGenap(2) ? "Ya" : "Tidak") << endl;
    cout << "5 genap? " << (cekGenap(5) ? "Ya" : "Tidak") << endl;
    cout << "8 genap? " << (cekGenap(8) ? "Ya" : "Tidak") << endl;
    cout << "11 genap? " << (cekGenap(11) ? "Ya" : "Tidak") << endl;
    
    return 0;
}

/* Output:
2 genap? Ya
5 genap? Tidak
8 genap? Ya
11 genap? Tidak
*/
```

---

### 💡 **Poin Penting:**

1. **Fungsi boolean** sangat berguna untuk validasi dan pengecekan
2. **Return type bool** menghasilkan `true` atau `false`
3. Dapat digunakan **langsung dalam kondisi if**
4. Membuat kode lebih **readable** dan **maintainable**

---

### 📝 **Tips:**
> Untuk fungsi boolean, gunakan nama yang menunjukkan pertanyaan:
> - `cekGenap()`, `isEven()` → "Apakah genap?"
> - `isValid()` → "Apakah valid?"
> - `isPrima()` → "Apakah prima?"

---

---

# MEMANGGIL FUNGSI (FUNCTION CALL)

## Apa Itu Function Call?

> **Function call (pemanggilan fungsi) adalah proses mengeksekusi fungsi yang sudah didefinisikan dengan memberikan nilai argumen (jika diperlukan).**

---

## Syntax Pemanggilan Fungsi:

### **Format Umum:**
```cpp
nama_fungsi(argument1, argument2, ...);
```

### **Jika Fungsi Mengembalikan Nilai:**
```cpp
variabel = nama_fungsi(argument1, argument2, ...);
```

---

## Contoh Program Lengkap:

```cpp
#include <iostream>
using namespace std;

// DEFINISI FUNGSI (ditulis sebelum main)
int tambah(int a, int b) {
    int hasil = a + b;
    return hasil;
}

int main() {
    int x = 5;
    int y = 3;
    
    // PEMANGGILAN FUNGSI
    int jumlah = tambah(x, y);  // ← Function call
    //           ↑      ↑  ↑
    //      nama fungsi│  │
    //           argument1 │
    //              argument2
    
    cout << "Hasil: " << jumlah << endl;
    // Output: Hasil: 8
    
    return 0;
}
```

---

## Alur Eksekusi Program:

```
┌─────────────────────────────────────────┐
│ 1. Program mulai dari main()            │
└─────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│ 2. Deklarasi variabel: x=5, y=3         │
└─────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│ 3. Memanggil fungsi: tambah(5, 3)       │
│    - Eksekusi PINDAH ke fungsi tambah   │
└─────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│ 4. Di dalam fungsi tambah:              │
│    - a = 5 (copy dari x)                │
│    - b = 3 (copy dari y)                │
│    - hasil = a + b = 8                  │
│    - return 8                           │
└─────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│ 5. Kembali ke main():                   │
│    - jumlah = 8 (terima return value)   │
└─────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│ 6. Output: Hasil: 8                     │
└─────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│ 7. Program selesai                      │
└─────────────────────────────────────────┘
```

---

## Jenis-Jenis Pemanggilan Fungsi:

### **1. Fungsi dengan Return Value**

```cpp
// Definisi
int kali(int x, int y) {
    return x * y;
}

// Pemanggilan dengan menangkap return value
int hasil = kali(4, 5);  // hasil = 20

// Pemanggilan langsung dalam cout
cout << "Hasil: " << kali(4, 5) << endl;  // Output: 20

// Pemanggilan dalam ekspresi
int total = kali(3, 4) + 10;  // total = 22
```

---

### **2. Fungsi Void (Tanpa Return Value)**

```cpp
// Definisi
void tampilkanPesan() {
    cout << "Hello World!" << endl;
}

// Pemanggilan: langsung panggil, tidak perlu variabel
tampilkanPesan();  // Output: Hello World!

// ❌ SALAH: tidak bisa tangkap return value (tidak ada!)
int x = tampilkanPesan();  // ERROR!
```

---

### **3. Fungsi Tanpa Parameter**

```cpp
// Definisi
int getAngkaRandom() {
    return rand() % 100;
}

// Pemanggilan: tanda kurung tetap ada (kosong)
int angka = getAngkaRandom();
```

---

### **4. Fungsi dengan Multiple Parameter**

```cpp
// Definisi
void tampilkanData(string nama, int umur, float tinggi) {
    cout << "Nama: " << nama << endl;
    cout << "Umur: " << umur << endl;
    cout << "Tinggi: " << tinggi << endl;
}

// Pemanggilan: URUTAN argument HARUS sesuai parameter
tampilkanData("Budi", 20, 170.5);
//            ↑      ↑    ↑
//          string  int  float
```

---

## ⚠️ **Aturan Penting dalam Function Call:**

### **1. Urutan Argument Harus Sesuai Parameter**

```cpp
// Definisi fungsi
float bagi(float pembilang, float penyebut) {
    return pembilang / penyebut;
}

// ✅ BENAR: urutan sesuai
float hasil = bagi(10.0, 2.0);  // 10.0 / 2.0 = 5.0

// ❌ SALAH: urutan terbalik (logika salah)
float hasil = bagi(2.0, 10.0);  // 2.0 / 10.0 = 0.2 (salah!)
```

---

### **2. Jumlah Argument Harus Sesuai Parameter**

```cpp
// Definisi: 2 parameter
int tambah(int a, int b) {
    return a + b;
}

// ✅ BENAR: 2 argument
int hasil = tambah(5, 3);

// ❌ SALAH: hanya 1 argument
int hasil = tambah(5);  // ERROR! kurang argument

// ❌ SALAH: 3 argument
int hasil = tambah(5, 3, 2);  // ERROR! terlalu banyak argument
```

---

### **3. Tipe Data Argument Harus Sesuai (atau Compatible)**

```cpp
// Definisi: parameter int
int kali(int x, int y) {
    return x * y;
}

// ✅ BENAR: argument int
int hasil = kali(5, 3);

// ✅ OK: int compatible dengan float (implicit conversion)
int hasil = kali(5.0, 3.0);  // 5.0 dan 3.0 dikonversi ke 5 dan 3

// ⚠️ WARNING: data mungkin berubah (5.7 → 5, 3.9 → 3)
int hasil = kali(5.7, 3.9);  // hasil = 15 (bukan 22.23)
```

---

## Contoh Pemanggilan Berulang:

```cpp
#include <iostream>
using namespace std;

// Definisi fungsi
int kuadrat(int angka) {
    return angka * angka;
}

int main() {
    // Panggil fungsi berkali-kali dengan input berbeda
    cout << "Kuadrat dari 2: " << kuadrat(2) << endl;    // Output: 4
    cout << "Kuadrat dari 5: " << kuadrat(5) << endl;    // Output: 25
    cout << "Kuadrat dari 10: " << kuadrat(10) << endl;  // Output: 100
    
    // Gunakan dalam loop
    for (int i = 1; i <= 5; i++) {
        cout << i << "^2 = " << kuadrat(i) << endl;
    }
    /* Output:
    1^2 = 1
    2^2 = 4
    3^2 = 9
    4^2 = 16
    5^2 = 25
    */
    
    return 0;
}
```

---

## Nested Function Call (Fungsi Memanggil Fungsi):

```cpp
#include <iostream>
using namespace std;

int tambah(int a, int b) {
    return a + b;
}

int kali(int x, int y) {
    return x * y;
}

int main() {
    // Fungsi dipanggil di dalam fungsi lain
    int hasil = kali(tambah(2, 3), 4);
    //               ↑
    //          1. tambah(2,3) = 5
    //          2. kali(5, 4) = 20
    
    cout << "Hasil: " << hasil << endl;
    // Output: Hasil: 20
    
    return 0;
}
```

**Urutan evaluasi:**
1. Evaluasi fungsi paling dalam dulu: `tambah(2, 3)` → `5`
2. Gunakan hasil untuk fungsi luar: `kali(5, 4)` → `20`

---

### 💡 **Poin Penting:**

1. **Function call** mengeksekusi fungsi yang sudah didefinisikan
2. **Argument** adalah nilai aktual yang dikirim ke fungsi
3. **Urutan, jumlah, dan tipe** argument harus sesuai parameter
4. Fungsi dapat dipanggil **berkali-kali** dengan argument berbeda
5. **Return value** dapat langsung digunakan dalam ekspresi

---

### 📝 **Analogi:**
> Fungsi seperti **mesin vending**:
> - Anda memasukkan **uang** (argument)
> - Pilih **tombol** (function call)
> - Mesin **memproses**
> - Keluar **produk** (return value)
> 
> Anda bisa menggunakan mesin yang sama berkali-kali!

---

---

# RANGKUMAN BAGIAN 3

## Poin-Poin Penting:

### ✅ **Struktur Dasar Fungsi:**
```cpp
return_type nama_fungsi(parameter_list) {
    // body fungsi
    return value;
}
```

### ✅ **5 Komponen Fungsi:**
1. **Return Type** - tipe data output
2. **Nama Fungsi** - identitas unik
3. **Parameter** - input fungsi
4. **Body Fungsi** - instruksi yang dijalankan
5. **Return Statement** - mengembalikan nilai

### ✅ **Return Type:**
- Menentukan jenis data yang dikembalikan
- `void` = tidak mengembalikan nilai
- Harus sesuai dengan return value

### ✅ **Nama Fungsi:**
- Harus deskriptif dan jelas
- Gunakan verb untuk aksi
- Konsisten dengan naming convention

### ✅ **Parameter:**
- Input untuk fungsi
- Dapat 0, 1, atau banyak parameter
- Setiap parameter harus punya tipe data

### ✅ **Body & Return:**
- Body berisi semua instruksi
- Return mengembalikan nilai dan stop eksekusi
- Non-void function WAJIB punya return

### ✅ **Function Call:**
- Memanggil fungsi dengan nama dan argument
- Urutan, jumlah, tipe argument harus sesuai
- Dapat dipanggil berkali-kali

---

## Persiapan Materi Selanjutnya:

> Sekarang kita sudah memahami **anatomi** dan **cara kerja** fungsi secara detail.
> 
> Selanjutnya, kita akan mempelajari **JENIS-JENIS FUNGSI** berdasarkan return value dan parameter! 🚀

---

### 🤔 **Pertanyaan untuk Refleksi:**

1. Apa yang terjadi jika return type tidak sesuai dengan return value?
2. Mengapa urutan argument penting dalam function call?
3. Bisakah sebuah fungsi memiliki 0 parameter? Berikan contoh!
4. Apa perbedaan antara parameter dan argument?

---

**Pastikan Anda memahami anatomi fungsi sebelum melanjutkan!**

---
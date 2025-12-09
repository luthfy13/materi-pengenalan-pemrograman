# 7. Aplikasi Praktis

---

## Validasi String

### Apa itu Validasi String?
Proses **memeriksa** apakah string memenuhi kriteria tertentu sebelum diproses/disimpan.

### Jenis-jenis Validasi Umum:

1. **Validasi Panjang** - Cek min/max karakter
2. **Validasi Format** - Cek pola tertentu (email, NIM, telepon)
3. **Validasi Karakter** - Cek jenis karakter (huruf, angka, simbol)
4. **Validasi Konten** - Cek kata terlarang, profanity

### Kenapa Penting?
- ✅ Mencegah input yang tidak valid
- ✅ Meningkatkan keamanan aplikasi
- ✅ Memastikan data consistency
- ✅ User experience lebih baik

**💡 "Garbage In, Garbage Out" - Validasi input = Kualitas data!**

---

## Validasi Panjang String

### Contoh 1: Validasi Password
```cpp
#include <iostream>
#include <string>
using namespace std;

bool validasiPassword(string password) {
    if (password.length() < 8) {
        cout << "Password minimal 8 karakter!" << endl;
        return false;
    }
    if (password.length() > 20) {
        cout << "Password maksimal 20 karakter!" << endl;
        return false;
    }
    return true;
}

int main() {
    string password;
    
    cout << "Masukkan password (8-20 karakter): ";
    getline(cin, password);
    
    if (validasiPassword(password)) {
        cout << "Password valid!" << endl;
    }
    
    return 0;
}
```

---

## Validasi Format - Email

### Contoh: Validasi Email Sederhana
```cpp
#include <iostream>
#include <string>
using namespace std;

bool validasiEmail(string email) {
    // Cek panjang minimal
    if (email.length() < 5) {
        return false;
    }
    
    // Cek ada '@'
    size_t atPos = email.find('@');
    if (atPos == string::npos || atPos == 0) {
        return false;
    }
    
    // Cek ada '.' setelah '@'
    size_t dotPos = email.find('.', atPos);
    if (dotPos == string::npos || dotPos <= atPos + 1) {
        return false;
    }
    
    // Cek tidak berakhir dengan '.'
    if (email[email.length() - 1] == '.') {
        return false;
    }
    
    return true;
}
```

---

## Validasi Format - Email (lanjutan)

### Program Lengkap
```cpp
int main() {
    string email;
    
    cout << "Masukkan email: ";
    getline(cin, email);
    
    if (validasiEmail(email)) {
        cout << "✓ Email valid!" << endl;
    } else {
        cout << "✗ Format email tidak valid!" << endl;
        cout << "Contoh valid: user@umi.ac.id" << endl;
    }
    
    return 0;
}
```

**Test Cases:**
- ✅ `lutfi@umi.ac.id` → Valid
- ✅ `student123@gmail.com` → Valid
- ❌ `userumi.ac.id` → Invalid (tidak ada @)
- ❌ `@umi.ac.id` → Invalid (tidak ada username)
- ❌ `user@.ac.id` → Invalid (tidak ada domain sebelum .)
- ❌ `user@umi.` → Invalid (berakhir dengan .)

---

## Validasi Karakter - Cek Jenis Karakter

### Fungsi Helper dari `<cctype>`
```cpp
#include <cctype>  // Untuk isdigit, isalpha, dll

isdigit(char)   // Cek apakah digit (0-9)
isalpha(char)   // Cek apakah huruf (a-z, A-Z)
isalnum(char)   // Cek apakah huruf atau angka
isspace(char)   // Cek apakah whitespace
isupper(char)   // Cek apakah uppercase
islower(char)   // Cek apakah lowercase
```

### Contoh: Validasi NIM (Hanya Angka)
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;

bool validasiNIM(string nim) {
    // Cek panjang
    if (nim.length() != 8) {
        cout << "NIM harus 8 digit!" << endl;
        return false;
    }
    
    // Cek semua karakter adalah digit
    for (int i = 0; i < nim.length(); i++) {
        if (!isdigit(nim[i])) {
            cout << "NIM hanya boleh angka!" << endl;
            return false;
        }
    }
    
    return true;
}
```

---

## Validasi Karakter - Password Kuat

### Contoh: Password Harus Ada Huruf & Angka
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;

bool validasiPasswordKuat(string password) {
    bool adaHuruf = false;
    bool adaAngka = false;
    
    // Cek panjang minimal
    if (password.length() < 8) {
        cout << "Password minimal 8 karakter!" << endl;
        return false;
    }
    
    // Cek ada huruf dan angka
    for (int i = 0; i < password.length(); i++) {
        if (isalpha(password[i])) {
            adaHuruf = true;
        }
        if (isdigit(password[i])) {
            adaAngka = true;
        }
    }
    
    if (!adaHuruf) {
        cout << "Password harus ada huruf!" << endl;
        return false;
    }
    if (!adaAngka) {
        cout << "Password harus ada angka!" << endl;
        return false;
    }
    
    return true;
}
```

---

## Validasi Karakter - No Whitespace

### Contoh: Username Tanpa Spasi
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;

bool validasiUsername(string username) {
    // Cek panjang
    if (username.length() < 3 || username.length() > 20) {
        cout << "Username 3-20 karakter!" << endl;
        return false;
    }
    
    // Cek tidak ada spasi
    for (int i = 0; i < username.length(); i++) {
        if (isspace(username[i])) {
            cout << "Username tidak boleh ada spasi!" << endl;
            return false;
        }
        // Opsional: Hanya huruf dan angka
        if (!isalnum(username[i])) {
            cout << "Username hanya huruf dan angka!" << endl;
            return false;
        }
    }
    
    return true;
}
```

**Test Cases:**
- ✅ `rizki123` → Valid
- ❌ `rizki 123` → Invalid (ada spasi)
- ❌ `ri` → Invalid (terlalu pendek)
- ❌ `rizki@123` → Invalid (ada simbol)

---

## String dalam Array - Array of C-Strings

### Deklarasi 2D Char Array
```cpp
char names[5][50];  // Array 5 nama, masing-masing max 50 karakter
```

**Visualisasi:**
```
names[0]: │ M │ u │ h │ a │ m │ m │ a │ d │ \0 │   │ ... │
names[1]: │ R │ i │ z │ k │ i │ \0 │   │   │   │   │ ... │
names[2]: │ S │ i │ t │ i │ \0 │   │   │   │   │   │ ... │
names[3]: │ B │ u │ d │ i │ \0 │   │   │   │   │   │ ... │
names[4]: │ A │ h │ m │ a │ d │ \0 │   │   │   │   │ ... │
```

### Contoh Penggunaan
```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char names[3][50];
    
    // Input
    cout << "=== Input 3 Nama Mahasiswa ===" << endl;
    for (int i = 0; i < 3; i++) {
        cout << "Nama " << (i+1) << ": ";
        cin.getline(names[i], 50);
    }
    
    // Output
    cout << "\n=== Daftar Mahasiswa ===" << endl;
    for (int i = 0; i < 3; i++) {
        cout << (i+1) << ". " << names[i] << endl;
    }
    
    return 0;
}
```

---

## String dalam Array - Array of C++ Strings

### Deklarasi Array of String Objects
```cpp
string names[5];  // Array 5 string objects
```

**Keuntungan:**
- ✅ Ukuran dinamis (setiap element bisa beda panjang)
- ✅ Tidak perlu tentukan max size
- ✅ Lebih mudah digunakan

### Contoh Penggunaan
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string names[3];
    
    // Input
    cout << "=== Input 3 Nama Mahasiswa ===" << endl;
    for (int i = 0; i < 3; i++) {
        cout << "Nama " << (i+1) << ": ";
        getline(cin, names[i]);
    }
    
    // Output dengan panjang
    cout << "\n=== Daftar Mahasiswa ===" << endl;
    for (int i = 0; i < 3; i++) {
        cout << (i+1) << ". " << names[i];
        cout << " (" << names[i].length() << " karakter)" << endl;
    }
    
    return 0;
}
```

---

## Aplikasi: Sorting Array of Strings

### Bubble Sort untuk String Array
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string names[5];
    int n = 5;
    
    // Input
    cout << "Masukkan 5 nama:" << endl;
    for (int i = 0; i < n; i++) {
        cout << "Nama " << (i+1) << ": ";
        getline(cin, names[i]);
    }
    
    // Bubble Sort
    for (int i = 0; i < n-1; i++) {
        for (int j = 0; j < n-i-1; j++) {
            if (names[j] > names[j+1]) {  // Perbandingan string
                // Swap
                string temp = names[j];
                names[j] = names[j+1];
                names[j+1] = temp;
            }
        }
    }
    
    // Output sorted
    cout << "\n=== Daftar Terurut ===" << endl;
    for (int i = 0; i < n; i++) {
        cout << (i+1) << ". " << names[i] << endl;
    }
    
    return 0;
}
```

---

## Aplikasi: Searching dalam Array of Strings

### Linear Search untuk Nama
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string students[5] = {"Budi", "Siti", "Ahmad", "Rina", "Dedi"};
    string search;
    bool found = false;
    int position = -1;
    
    cout << "=== Daftar Mahasiswa ===" << endl;
    for (int i = 0; i < 5; i++) {
        cout << (i+1) << ". " << students[i] << endl;
    }
    
    cout << "\nCari nama: ";
    getline(cin, search);
    
    // Search
    for (int i = 0; i < 5; i++) {
        if (students[i] == search) {
            found = true;
            position = i;
            break;
        }
    }
    
    // Output
    if (found) {
        cout << "✓ " << search << " ditemukan di posisi " << (position+1) << endl;
    } else {
        cout << "✗ " << search << " tidak ditemukan!" << endl;
    }
    
    return 0;
}
```

---

## Aplikasi: Manipulasi Teks - Word Counter

### Menghitung Jumlah Kata dalam Kalimat
```cpp
#include <iostream>
#include <string>
using namespace std;

int countWords(string text) {
    int count = 0;
    bool inWord = false;
    
    for (int i = 0; i < text.length(); i++) {
        if (text[i] != ' ' && text[i] != '\t' && text[i] != '\n') {
            if (!inWord) {
                count++;
                inWord = true;
            }
        } else {
            inWord = false;
        }
    }
    
    return count;
}

int main() {
    string text;
    
    cout << "Masukkan kalimat: ";
    getline(cin, text);
    
    int words = countWords(text);
    int chars = text.length();
    
    cout << "\n=== Statistik Teks ===" << endl;
    cout << "Jumlah karakter: " << chars << endl;
    cout << "Jumlah kata: " << words << endl;
    
    return 0;
}
```

---

## Aplikasi: Palindrome Checker

### Cek Apakah String Palindrome
```cpp
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;

bool isPalindrome(string text) {
    // Hapus spasi dan konversi ke lowercase
    string clean = "";
    for (int i = 0; i < text.length(); i++) {
        if (text[i] != ' ') {
            clean += tolower(text[i]);
        }
    }
    
    // Cek palindrome
    int left = 0;
    int right = clean.length() - 1;
    
    while (left < right) {
        if (clean[left] != clean[right]) {
            return false;
        }
        left++;
        right--;
    }
    
    return true;
}

int main() {
    string text;
    
    cout << "Masukkan kata/kalimat: ";
    getline(cin, text);
    
    if (isPalindrome(text)) {
        cout << "✓ '" << text << "' adalah palindrome!" << endl;
    } else {
        cout << "✗ '" << text << "' bukan palindrome!" << endl;
    }
    
    return 0;
}
```

**Test Cases:**
- ✅ `katak` → Palindrome
- ✅ `kasur rusak` → Palindrome
- ✅ `Ibu Ratna antar ubi` → Palindrome
- ❌ `hello` → Bukan palindrome

---

## Aplikasi: Text Analysis - Hitung Vokal & Konsonan

### Program Analisis Huruf
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;

void analyzeText(string text) {
    int vowels = 0, consonants = 0, digits = 0, spaces = 0, others = 0;
    string vowelList = "aeiouAEIOU";
    
    for (int i = 0; i < text.length(); i++) {
        char ch = text[i];
        
        if (vowelList.find(ch) != string::npos) {
            vowels++;
        } else if (isalpha(ch)) {
            consonants++;
        } else if (isdigit(ch)) {
            digits++;
        } else if (isspace(ch)) {
            spaces++;
        } else {
            others++;
        }
    }
    
    cout << "\n=== ANALISIS TEKS ===" << endl;
    cout << "Vokal: " << vowels << endl;
    cout << "Konsonan: " << consonants << endl;
    cout << "Angka: " << digits << endl;
    cout << "Spasi: " << spaces << endl;
    cout << "Lainnya: " << others << endl;
    cout << "Total karakter: " << text.length() << endl;
}
```

---

## Aplikasi: Text Analysis (lanjutan)

### Program Lengkap
```cpp
int main() {
    string text;
    
    cout << "Masukkan teks: ";
    getline(cin, text);
    
    analyzeText(text);
    
    return 0;
}
```

**Contoh Output:**
```
Masukkan teks: Hello World 2024!

=== ANALISIS TEKS ===
Vokal: 3
Konsonan: 7
Angka: 4
Spasi: 2
Lainnya: 1
Total karakter: 18
```

---

## Perbandingan: C-String vs C++ String dalam Array

| Aspek | Array of C-String | Array of C++ String |
|-------|------------------|---------------------|
| **Deklarasi** | `char arr[5][50];` | `string arr[5];` |
| **Memory** | Fixed (5×50 bytes) | Dynamic per element |
| **Ukuran max** | Harus ditentukan | Otomatis |
| **Input** | `cin.getline(arr[i], 50)` | `getline(cin, arr[i])` |
| **Comparison** | `strcmp(arr[i], arr[j])` | `arr[i] == arr[j]` |
| **Copy** | `strcpy(arr[i], src)` | `arr[i] = src` |
| **Kemudahan** | ⭐⭐ | ⭐⭐⭐⭐⭐ |

**💡 Rekomendasi:** Gunakan array of C++ string untuk kemudahan!

---

## Best Practices - Validasi & Manipulasi String

### ✅ DO (Lakukan):
1. **Selalu validasi input** sebelum diproses
2. **Berikan feedback** yang jelas untuk user
3. **Handle edge cases** (empty string, special chars)
4. **Gunakan fungsi modular** untuk validasi
5. **Sanitize input** untuk keamanan

```cpp
// Good: Fungsi validasi terpisah
bool validasiNama(string nama) {
    if (nama.empty()) return false;
    if (nama.length() > 50) return false;
    return true;
}
```

### ❌ DON'T (Jangan):
1. Jangan langsung percaya input user
2. Jangan lupa handle empty string
3. Jangan hardcode magic numbers
4. Jangan mix validation logic dengan business logic

---

## Rangkuman Aplikasi Praktis

### Yang Sudah Dipelajari:

1. **Validasi String**
   - Validasi panjang, format, karakter
   - Fungsi helper dari `<cctype>`

2. **String dalam Array**
   - Array of C-strings (2D array)
   - Array of C++ strings (lebih mudah)

3. **Aplikasi Praktis**
   - Sorting dan searching string
   - Word counter
   - Palindrome checker
   - Text analysis

### 💡 Key Takeaway:
String processing adalah **fundamental skill** dalam programming. Master ini, dan Anda bisa handle berbagai macam input/output text!

**Next:** Praktikum untuk hands-on experience!

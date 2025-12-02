# Input & Display Array 2D

## Input Array 2D dari User

### Menggunakan Nested Loop untuk Input

```cpp
#include <iostream>
using namespace std;

int main() {
    int matriks[3][4];
    
    cout << "Masukkan elemen matriks 3x4:" << endl;
    
    // Input menggunakan nested loop
    for(int i = 0; i < 3; i++) {           // Loop baris
        for(int j = 0; j < 4; j++) {       // Loop kolom
            cout << "Elemen [" << i << "][" << j << "]: ";
            cin >> matriks[i][j];
        }
    }
    
    return 0;
}
```

**Proses input:**
```
Masukkan elemen matriks 3x4:
Elemen [0][0]: 10
Elemen [0][1]: 20
Elemen [0][2]: 30
...
```

---

## Display Array 2D dalam Format Matriks

### Menampilkan dengan Format Rapi

```cpp
#include <iostream>
#include <iomanip>  // Untuk setw()
using namespace std;

int main() {
    int matriks[3][4] = {
        {10, 20, 30, 40},
        {50, 60, 70, 80},
        {90, 100, 110, 120}
    };
    
    cout << "Matriks 3x4:" << endl;
    
    // Display menggunakan nested loop
    for(int i = 0; i < 3; i++) {
        for(int j = 0; j < 4; j++) {
            cout << setw(5) << matriks[i][j];  // Lebar 5 karakter
        }
        cout << endl;
    }
    
    return 0;
}
```

**Output:**
```
Matriks 3x4:
   10   20   30   40
   50   60   70   80
   90  100  110  120
```

---

## Program Lengkap: Input & Display

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int baris = 3, kolom = 4;
    int matriks[3][4];
    
    // INPUT
    cout << "=== INPUT MATRIKS ===" << endl;
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            cout << "Elemen [" << i << "][" << j << "]: ";
            cin >> matriks[i][j];
        }
    }
    
    // DISPLAY
    cout << "\n=== MATRIKS YANG DIINPUT ===" << endl;
    for(int i = 0; i < baris; i++) {
        for(int j = 0; j < kolom; j++) {
            cout << setw(5) << matriks[i][j];
        }
        cout << endl;
    }
    
    return 0;
}
```

---

## Penggunaan setw() untuk Format Rapi

**`setw(n)`** = Set Width, mengatur lebar output menjadi n karakter

```cpp
#include <iomanip>

cout << setw(5) << 10;    // Output: "   10" (3 spasi + 10)
cout << setw(5) << 1000;  // Output: " 1000" (1 spasi + 1000)
```

**Contoh perbandingan:**

**Tanpa setw():**
```
10 20 30 40
50 60 700 80
900 100 11 120
```

**Dengan setw(5):**
```
   10   20   30   40
   50   60  700   80
  900  100   11  120
```

✓ **Lebih rapi dan mudah dibaca!**

---

## Variasi Display: Dengan Label Baris/Kolom

```cpp
cout << "\nMatriks dengan label:" << endl;
cout << "     ";
for(int j = 0; j < 4; j++) {
    cout << "Col" << j << " ";
}
cout << endl;

for(int i = 0; i < 3; i++) {
    cout << "Row" << i << " ";
    for(int j = 0; j < 4; j++) {
        cout << setw(5) << matriks[i][j];
    }
    cout << endl;
}
```

**Output:**
```
     Col0 Col1 Col2 Col3 
Row0    10   20   30   40
Row1    50   60   70   80
Row2    90  100  110  120
```

---
# Iterasi Array dengan Loop

## Traversing Array

**Loop** digunakan untuk mengakses semua elemen array secara berurutan
```cpp
int nilai[5] = {85, 90, 78, 92, 88};

for (int i = 0; i < 5; i++) {
    cout << "Nilai[" << i << "] = " << nilai[i] << endl;
}
```

**Output:**
```
Nilai[0] = 85
Nilai[1] = 90
Nilai[2] = 78
Nilai[3] = 92
Nilai[4] = 88
```

---

## Contoh: Input Array
```cpp
int nilai[5];
int n = 5;

cout << "Masukkan " << n << " nilai: " << endl;
for (int i = 0; i < n; i++) {
    cout << "Nilai[" << i << "]: ";
    cin >> nilai[i];
}
```

**Tips:** Gunakan variabel untuk ukuran array agar lebih fleksibel!

---

## Contoh: Display Array
```cpp
void displayArray(int arr[], int size) {
    cout << "Isi array: ";
    for (int i = 0; i < size; i++) {
        cout << arr[i];
        if (i < size - 1) cout << ", ";
    }
    cout << endl;
}

// Penggunaan:
int nilai[5] = {85, 90, 78, 92, 88};
displayArray(nilai, 5);
```

**Output:**
```
Isi array: 85, 90, 78, 92, 88
```

---

## Loop Alternatif

### While Loop
```cpp
int i = 0;
while (i < 5) {
    cout << nilai[i] << " ";
    i++;
}
```

### Do-While Loop
```cpp
int i = 0;
do {
    cout << nilai[i] << " ";
    i++;
} while (i < 5);
```

**Best Practice:** Gunakan **for loop** untuk iterasi array (paling umum & jelas)
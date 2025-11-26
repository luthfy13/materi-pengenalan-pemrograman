# Operasi Dasar Array

## 1. Mencari Nilai Minimum
```cpp
int cariMin(int arr[], int size) {
    int min = arr[0];
    for (int i = 1; i < size; i++) {
        if (arr[i] < min) {
            min = arr[i];
        }
    }
    return min;
}

// Contoh:
int nilai[5] = {85, 90, 78, 92, 88};
cout << "Nilai minimum: " << cariMin(nilai, 5);  // Output: 78
```

---

## 2. Menghitung Total (Sum)
```cpp
int hitungTotal(int arr[], int size) {
    int total = 0;
    for (int i = 0; i < size; i++) {
        total += arr[i];
    }
    return total;
}

// Contoh:
int nilai[5] = {85, 90, 78, 92, 88};
cout << "Total: " << hitungTotal(nilai, 5);  // Output: 433
```

---

## 3. Reverse Array
```cpp
void reverseArray(int arr[], int size) {
    int temp;
    for (int i = 0; i < size/2; i++) {
        // Swap elemen dari depan dan belakang
        temp = arr[i];
        arr[i] = arr[size - 1 - i];
        arr[size - 1 - i] = temp;
    }
}

// Contoh:
int nilai[5] = {85, 90, 78, 92, 88};
reverseArray(nilai, 5);
// Hasil: {88, 92, 78, 90, 85}
```

---

## 4. Copy Array
```cpp
void copyArray(int source[], int dest[], int size) {
    for (int i = 0; i < size; i++) {
        dest[i] = source[i];
    }
}

// Contoh:
int asli[5] = {85, 90, 78, 92, 88};
int salinan[5];

copyArray(asli, salinan, 5);
// salinan sekarang: {85, 90, 78, 92, 88}
```

**⚠️ Perhatian:** `salinan = asli;` **TIDAK BEKERJA** untuk array!  
Harus copy elemen satu per satu.
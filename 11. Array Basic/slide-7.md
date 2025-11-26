# Array sebagai Parameter Fungsi

## Cara Passing Array ke Fungsi

**Syntax:**
```cpp
tipe_kembalian namaFungsi(tipe_data namaArray[], int ukuran) {
    // isi fungsi
}
```

**Penting:** Array **tidak membawa informasi ukuran**, jadi ukuran harus di-pass sebagai parameter terpisah!

---

## Contoh: Fungsi Hitung Rata-rata
```cpp
float hitungRataRata(int arr[], int size) {
    int total = 0;
    for (int i = 0; i < size; i++) {
        total += arr[i];
    }
    return (float)total / size;
}

// Penggunaan:
int main() {
    int nilai[5] = {85, 90, 78, 92, 88};
    float rata = hitungRataRata(nilai, 5);
    cout << "Rata-rata: " << rata << endl;  // Output: 86.6
    return 0;
}
```

---

## Contoh: Fungsi Cari Nilai Maksimum
```cpp
int cariMax(int arr[], int size) {
    int max = arr[0];  // Anggap elemen pertama = max
    
    for (int i = 1; i < size; i++) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    return max;
}

// Penggunaan:
int nilai[5] = {85, 90, 78, 92, 88};
int nilaiMax = cariMax(nilai, 5);
cout << "Nilai maksimum: " << nilaiMax << endl;  // Output: 92
```

---

## ⚠️ Penting: Array Passed by Reference
```cpp
void ubahArray(int arr[], int size) {
    arr[0] = 100;  // Mengubah array asli!
}

int main() {
    int nilai[3] = {10, 20, 30};
    ubahArray(nilai, 3);
    cout << nilai[0];  // Output: 100 (berubah!)
    return 0;
}
```

**Catatan:** Berbeda dengan variabel biasa, **array otomatis passed by reference**  
→ Perubahan di dalam fungsi **mempengaruhi array asli**
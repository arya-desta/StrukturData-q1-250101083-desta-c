# StrukturData-q1-250101083-desta-c
Berikut penjelasan setiap soal dengan fokus pada **konsep dasar struktur data** dan **analisis kompleksitas waktu/ruang**:

---

## **1. Karakteristik Memori dan Akses Data**

**Array → O(1)**
Array disimpan dalam **memori kontinu (contiguous memory)**. Artinya, setiap elemen berada pada alamat memori yang berurutan.

* Jika alamat awal array = `base_address`, maka elemen ke-`i` bisa diakses dengan rumus:
  [
  address = base_address + (i \times ukuran_elemen)
  ]
* Karena alamat bisa dihitung langsung tanpa traversal, maka:

  * **Akses elemen = O(1)** (konstan)

**Singly Linked List → O(n)**
Linked List disimpan dalam **memori non-kontinu**. Setiap node memiliki:

* data
* pointer ke node berikutnya

Untuk mengakses elemen ke-`i`:

* Harus mulai dari head
* Mengikuti pointer satu per satu

Sehingga:

* **Akses elemen = O(n)** (linear)

**Kesimpulan konsep:**

* Array: cepat dalam akses karena **random access berbasis indeks**
* Linked List: lambat karena **sequential access berbasis pointer traversal**

---

## **2. Analisis Efisiensi Operasi Manipulasi**

Linked List lebih unggul dibanding Array dalam kondisi:

### **a. Penyisipan (Insertion)**

* **Array:**

  * Harus menggeser elemen setelah posisi target
  * Kompleksitas: **O(n)**

* **Linked List:**

  * Cukup ubah pointer:

    * node sebelumnya → node baru
    * node baru → node berikutnya
  * Kompleksitas: **O(1)** (jika posisi sudah diketahui)

### **b. Penghapusan (Deletion)**

* **Array:**

  * Harus menggeser elemen setelah yang dihapus
  * Kompleksitas: **O(n)**

* **Linked List:**

  * Cukup ubah pointer
  * Kompleksitas: **O(1)** (jika node sudah ditemukan)

### **Kapan Linked List lebih unggul?**

* Data sering mengalami **insert/delete di tengah atau awal**
* Ukuran data **dinamis (tidak tetap)**
* Tidak membutuhkan akses acak cepat

---

## **3. Konsep Doubly Linked List**

### **Struktur Node**

Setiap node memiliki:

* `prev` → pointer ke node sebelumnya
* `data` → nilai
* `next` → pointer ke node berikutnya

```
[prev | data | next]
```

### **Dampak terhadap Memori**

* Singly Linked List: 1 pointer
* Doubly Linked List: 2 pointer
* ⇒ **Penggunaan memori lebih besar (≈ 2x pointer)**

### **Dampak terhadap Fleksibilitas**

**Keunggulan:**

* Bisa traversal dua arah (maju & mundur)
* Penghapusan node lebih mudah (tidak perlu cari node sebelumnya)

**Kompleksitas:**

* Traversal: tetap **O(n)**
* Insert/Delete: bisa **O(1)** jika node diketahui

---

## **4. Mekanisme Circular Linked List**

### **Perbedaan utama**

* Linked List biasa: node terakhir → `NULL`
* Circular Linked List: node terakhir → kembali ke **head**

```
(head) → ... → (last) ──┐
   ↑____________________|
```

### **Karakteristik**

* Tidak ada nilai NULL
* Traversal bisa dimulai dari node mana saja
* Struktur bersifat siklis

### **Use Case**

Contoh: **Round Robin Scheduling (CPU Scheduling)**

* Setiap proses dieksekusi bergiliran
* Setelah proses terakhir, kembali ke proses pertama
* Circular Linked List memudahkan looping tanpa reset manual

---

## **5. Array Dinamis di Python**

Python `list` adalah **Dynamic Array**.

### **Apa yang terjadi saat append & kapasitas penuh?**

1. Array lama penuh
2. Python:

   * Mengalokasikan memori baru dengan kapasitas lebih besar (biasanya **growth factor ~1.5x atau 2x**)
3. Menyalin semua elemen lama ke array baru
4. Menambahkan elemen baru

### **Kompleksitas**

* **Append normal:** O(1) (amortized)
* **Resize:** O(n) (karena copy semua elemen)

### **Amortized Analysis**

Walaupun resize mahal:

* Tidak terjadi setiap saat
* Rata-rata biaya per append tetap:

  * **O(1) amortized**

### **Dampak Ruang**

* Ada **over-allocation memory**
* Tujuannya untuk mengurangi frekuensi resizing

---

## **Ringkasan Perbandingan**

| Operasi       | Array   | Linked List |
| ------------- | ------- | ----------- |
| Akses         | O(1)    | O(n)        |
| Insert/Delete | O(n)    | O(1)*       |
| Memori        | Kontinu | Non-kontinu |
| Fleksibilitas | Rendah  | Tinggi      |

* jika posisi/node sudah diketahui

---

Kalau mau, saya bisa bantu:

* Formatkan jawaban ini langsung jadi **README.md siap upload ke GitHub**
* Atau bantu bikin struktur repository sesuai instruksi dosen 👍

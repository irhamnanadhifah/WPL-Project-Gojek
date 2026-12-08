# GoFood Mini — Sistem Pemesanan Makanan (Java Swing)

Aplikasi desktop pemesanan makanan berbasis **Java Swing GUI** yang dibuat menggunakan **Apache NetBeans IDE (GUI Builder / Drag & Drop)** untuk memenuhi tugas mata kuliah **Workshop Pemrograman Lanjut**.

## Fitur Utama
### 1. Login Pengguna (`FrameLogin`)
- Halaman login sebagai akses awal untuk masuk ke aplikasi.
- Validasi data pengguna sebelum masuk ke halaman utama.

### 2. Halaman Utama (`FrameUtama`)
- Menampilkan daftar 7 outlet/restoran.
- Menampilkan informasi dan deskripsi singkat setiap restoran.
- Pengguna dapat memilih restoran untuk melihat menu yang tersedia.
- Menyediakan navigasi menuju fitur pesanan, riwayat pesanan, dan saldo GoPay Mini.

### 3. Pemilihan Restoran dan Menu
- Menampilkan daftar makanan dan minuman berdasarkan restoran yang dipilih.
- Menu menyesuaikan outlet/restoran.
- Menyediakan pilihan variasi menu, seperti:
  - Bumbu dan sambal gratis.
  - Varian adonan.
  - Topping berbayar.
- Harga menu dan biaya tambahan digunakan dalam perhitungan pesanan.

### 4. Form Pemesanan (`FramePesan`)
- Pengguna dapat memasukkan jumlah pesanan.
- Validasi input jumlah pesanan menggunakan Exception Handling (`try-catch`).
- Menampilkan daftar item yang dipesan.
- Menampilkan rincian harga dan subtotal.
- Menyediakan fitur:
  - Tambah ke Pesanan.
  - Ubah jumlah item.
  - Hapus item dari keranjang.
  - Clear Pesanan.
  - Kembali ke halaman sebelumnya.

### 5. Keranjang Pesanan
- Menampung beberapa item makanan dan minuman sebelum checkout.
- Menampilkan nama item, jumlah, dan harga.
- Memungkinkan pengguna mengubah jumlah pesanan.
- Memungkinkan pengguna menghapus item tertentu.
- Menghitung subtotal secara otomatis.
- Data keranjang tetap tersedia ketika pengguna kembali dari halaman struk.

### 6. Checkout dan Perhitungan Ongkos Kirim
- Memeriksa apakah keranjang pesanan kosong sebelum checkout.
- Menyediakan input jarak pengantaran.
- Melakukan validasi jarak pengantaran.
- Menghitung ongkos kirim menggunakan simulasi:
  - Biaya dasar Rp3.000.
  - Tambahan Rp2.000 untuk setiap kilometer yang dihitung.
- Menghitung total pembayaran berdasarkan subtotal dan ongkos kirim.

### 7. Metode Pembayaran
Pengguna dapat memilih beberapa metode pembayaran:
- **Tunai (COD):** pembayaran secara tunai.
- **GoPay Mini:** pembayaran menggunakan saldo simulasi.
- **Transfer Bank:** pilihan pembayaran melalui transfer.
- **QRIS:** menampilkan barcode QRIS untuk simulasi pembayaran.

### 8. Saldo GoPay Mini
- Menampilkan saldo GoPay Mini pengguna.
- Menyediakan fitur top up saldo.
- Pilihan nominal top up:
  - Rp50.000
  - Rp100.000
  - Rp150.000
  - Rp200.000
  - Rp250.000
  - Rp300.000
  - Rp1.000.000
  - Rp2.000.000
- Memperbarui saldo setelah transaksi top up.
- Memeriksa kecukupan saldo sebelum pembayaran.
- Saldo menggunakan sistem simulasi dan penyimpanan lokal.

### 9. Struk Pemesanan (`FrameStruk`)
- Menampilkan rincian transaksi setelah checkout.
- Menampilkan nama restoran dan item pesanan.
- Menampilkan jumlah dan harga setiap item.
- Menampilkan biaya tambahan topping atau varian adonan.
- Menampilkan subtotal pesanan.
- Menampilkan ongkos kirim.
- Menampilkan total pembayaran.
- Menyediakan tombol Kembali dan Selesai.

### 10. Pelacakan Pesanan (`FrameLacak`)
- Menampilkan halaman informasi status pesanan setelah transaksi.
- Memberikan gambaran proses pengantaran pesanan melalui simulasi.
- Tidak menggunakan GPS atau pelacakan lokasi secara real-time.

### 11. Riwayat Pesanan (`FrameRiwayat`)
- Menyimpan transaksi yang telah dilakukan.
- Menampilkan informasi tanggal pesanan.
- Menampilkan total pembayaran.
- Menampilkan metode pembayaran.
- Menampilkan status pesanan.
- Memungkinkan pengguna melihat kembali transaksi sebelumnya.

### 12. Penyimpanan Data
- Menyimpan riwayat pesanan secara lokal.
- Menyimpan informasi saldo GoPay Mini secara lokal.
- Memungkinkan data tertentu tetap tersedia setelah aplikasi ditutup dan dibuka kembali.

### 13. Antarmuka dan Navigasi
- Menggunakan Java Swing untuk membangun antarmuka desktop.
- Menggunakan beberapa JFrame untuk memisahkan halaman aplikasi.
- Menggunakan tombol dan event handling untuk menjalankan setiap fungsi.
- Menggunakan perpindahan data antarhalaman melalui constructor.
- Menggunakan JTextArea dengan font Monospaced untuk menampilkan rincian keranjang dan struk.

## Daftar Outlet / Restoran
1. **Geprek Maszeh** — Paket ayam geprek dengan pilihan bumbu & sambal gratis serta minuman ukuran jumbo.
2. **Mie Nusantara** — Aneka mie ayam (original, bakso, jamur) dan minuman teh/jeruk.
3. **Ayam Malay** — Ayam bumbu khas Malay (ayam saja / plus nasi) dengan pilihan sambal gratis.
4. **Cibus** — Aneka geprek kekinian dan oseng (daging sapi, paru, ayam, tongkol, cumi).
5. **Ayam Geprek Gokil** — Menu geprek dengan 5 pilihan sambal gratis, *topping* berbayar, dan minuman.
6. **Martabak Nganenin** — 12 pilihan menu martabak manis dengan 5 varian adonan dan 6 *topping* berbayar.
7. **Nasi Goreng Jawa** — Aneka nasi/mie goreng/mawut khas Jawa dengan tambahan telur/tetelan dan es degan.

## Struktur Proyek
```text
AppGoFood/
└── src/
    ├── appgofood/
    │   └── AppGoFood.java       # Entry point aplikasi (Look & Feel Nimbus)
    ├── model/
    │   ├── IHitungHarga.java    # Interface perhitungan subtotal & ringkasan
    │   ├── MenuItem.java        # Superclass item menu (Encapsulation & Overloading)
    │   ├── Makanan.java         # Subclass MenuItem
    │   ├── Minuman.java         # Subclass MenuItem
    │   ├── Topping.java         # Subclass MenuItem (varian adonan & topping)
    │   ├── ItemPesanan.java     # Implementasi IHitungHarga untuk item keranjang
    │   ├── Restoran.java        # Model data outlet & array menunya
    │   └── DataRestoran.java    # Penyedia data 7 restoran berbasis Array
    └── view/
        ├── FrameUtama.java      # Frame 1: Pilih Restoran
        ├── FramePesan.java      # Frame 2: Pemesanan & Keranjang
        └── FrameStruk.java      # Frame 3: Struk Pembayaran
```

## Konsep Pemrograman yang Diterapkan
- **Struktur Data Array (`[]`)** tanpa Collection Framework (`ArrayList`/`HashMap`).
- **OOP**: *Encapsulation* (`private`, *getter*/*setter*), *Constructor Overloading* (`this()`), *Inheritance* (`extends`, `super()`), dan *Interface* (`implements`).
- **Exception Handling**: Validasi input angka dan pencegahan keranjang kosong dengan `try-catch` & `JOptionPane`.
- **Java Swing GUI**: `JFrame`, `JPanel`, `JComboBox`, `JCheckBox`, `JTextField`, `JTextArea`, `JScrollPane`, dan `JOptionPane` dengan tema **Nimbus**.

## Cara Menjalankan di NetBeans
1. *Clone* repository ini atau klik **Code → Download ZIP** lalu ekstrak:
   ```bash
   git clone git@github.com:vynxprb/AppGoFood.git
   ```
2. Buka **Apache NetBeans IDE**.
3. Pilih **File → Open Project...** lalu arahkan ke folder `AppGoFood`.
4. Klik kanan proyek **AppGoFood** → **Run** (atau tekan **`F6`**).

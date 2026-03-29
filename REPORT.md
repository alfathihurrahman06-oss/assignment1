# Laporan Programming Assignment 1: Basic C++

## Deskripsi Program

Program ini dirancang untuk menghitung usia seseorang secara presisi berdasarkan tanggal lahir yang diinput oleh pengguna. Program membandingkan tanggal input dengan waktu sistem saat ini (real-time).

Note : perhitungan tahun dimulai dari 1900, sehingga jika input tahun 2026 maka outputnya:
```markdown
input :
-DD/MM/2026

output: 
126 <total_bulan> <hari>
```

## Penerapan Logika Fungsi

* Perhitungan tahun **(yearsOld)**
    
    Perhiungan tahun diambil dari selisih tanggal sekarang dengan input tanggal. 
    ```
    selisih_tahun = tahun_sekarang - tahun_lahir
    ```

    Kemudian, ditambahkan logika pengecekan jika bulan sekarang lebih kecil dari bulan lahir, atau bulannya sama tapi tanggal sekarang lebih kecil, maka selisih dikurangi 1.

* Perhitungan total bulan **(monthsOld)**

    Umur total dalam bulan dihitung dengan selisih tahun dikali 12 ditambah dengan selisih bulan sekarang dengan input.
    ```
    total_bulan = (selisih_tahun * 12) + (bulan_sekarang - bulan_lahir)
    ```
    Serupa dengan perhitungan tahun, ditambahkan logika pengecekan dengan kondisi jika hari pada bulan berjalan belum mencapai tanggal lahir, maka total bulan dikurangi 1 karena bulan terakhir belum dianggap satu bulan penuh.

* Penentuan hari **(dayOfDate)**
    
    Menggunakan fungsi bawaan dari library **ctime**, **mktime()** untuk melakukan sinkronisasi struktur data tm. Fungsi ini secara otomatis menghitung nilai **tm_wday (0-6)** berdasarkan tanggal yang diberikan, yang kemudian dikonversi menjadi nama hari menggunakan **switch-case**



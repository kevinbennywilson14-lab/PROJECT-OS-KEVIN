# PROJECT-OS-KEVIN

# Project Based Learning 1

# NO. 1
# LANGKAH 1 — Membuat Struktur Direktori Proyek

Kita mulai dengan membuat folder utama yang akan digunakan sebagai proyek sistem operasi. Folder ini akan menjadi tempat semua file dan subfolder.

Perintah:
```

mkdir proyek_sistem_operasi

```

(https://drive.google.com/file/d/1VrifpuUz2Jp4Wfr1SlaVp5pgvdoRKswu/view?usp=sharing)


Penjelasan: Perintah mkdir (make directory) digunakan untuk membuat folder baru bernama proyek_sistem_operasi. Folder ini akan menjadi wadah utama seluruh file proyek.


---

# LANGKAH 2 — Masuk ke Direktori Proyek

Setelah folder dibuat, kita masuk ke dalam folder tersebut agar bisa bekerja di dalamnya.

Perintah:
```

cd proyek_sistem_operasi

```

Penjelasan: Perintah cd (change directory) digunakan untuk berpindah ke direktori proyek_sistem_operasi yang baru saja dibuat.


---

# LANGKAH 3 — Membuat Subdirektori di Dalam Proyek

Kita buat beberapa folder tambahan untuk menampung berbagai jenis file proyek seperti dokumen, gambar, arsip, dan log.

Perintah:
```

mkdir documents images archives logs
```

Penjelasan: Perintah ini membuat empat folder sekaligus:

documents → tempat file teks atau laporan

images → tempat menyimpan gambar

archives → tempat menyimpan file arsip (.zip, .tar, dll)

logs → tempat menyimpan file log atau catatan aktivitas



---

# LANGKAH 4 — Masuk ke Folder Documents dan Membuat File Teks

Sekarang kita berpindah ke folder documents dan membuat beberapa file teks di dalamnya.

Perintah:
```
cd documents
touch doc1.txt doc2.txt doc3.txt doc4.txt doc5.txt
```
Penjelasan:

cd documents → masuk ke folder documents

touch → digunakan untuk membuat file kosong baru.
Di sini dibuat 5 file: doc1.txt, doc2.txt, doc3.txt, doc4.txt, dan doc5.txt.



---

# LANGKAH 5 — Masuk ke Folder Images dan Membuat File Gambar Dummy

Selanjutnya buat file gambar simulasi di dalam folder images.

Perintah:
```
cd ../images
touch img1.jpg img2.jpg img3.jpg img4.jpg img5.jpg
```
Penjelasan:

cd ../images → naik satu folder (..) lalu masuk ke folder images

touch → membuat 5 file gambar kosong dengan ekstensi .jpg



---

# LANGKAH 6 — Masuk ke Folder Archives dan Membuat File Arsip

Kita buat contoh file arsip untuk latihan.

Perintah:
```
cd ../archives
touch file1.zip file2.tar file3.tar file4.zip file5.tar
```
Penjelasan:

cd ../archives → berpindah ke folder archives

touch → membuat file arsip simulasi (.zip dan .tar)



---

# LANGKAH 7 — Masuk ke Folder Logs dan Membuat File Catatan

Terakhir, kita buat beberapa file log yang biasanya berisi catatan aktivitas sistem.

Perintah:
```
cd ../logs
touch log1.txt log2.txt log3.txt log4.txt log5.txt
```
Penjelasan:

cd ../logs → berpindah ke folder logs

touch → membuat 5 file log kosong bernama log1.txt sampai log5.txt



---

# LANGKAH 8 — Mengecek Struktur Folder Secara Keseluruhan

Setelah semua dibuat, kita bisa memeriksa isi struktur proyek menggunakan perintah:

Perintah:

tree

Penjelasan: Perintah tree (jika belum ada bisa diinstal dengan sudo apt install tree) digunakan untuk menampilkan struktur folder dan file secara hierarki seperti pohon.
Contoh hasilnya:

proyek_sistem_operasi/
├── archives/
│   ├── file1.zip
│   ├── file2.tar
│   ├── file3.tar
│   ├── file4.zip
│   └── file5.tar
├── documents/
│   ├── doc1.txt
│   ├── doc2.txt
│   ├── doc3.txt
│   ├── doc4.txt
│   └── doc5.txt
├── images/
│   ├── img1.jpg
│   ├── img2.jpg
│   ├── img3.jpg
│   ├── img4.jpg
│   └── img5.jpg
└── logs/
    ├── log1.txt
    ├── log2.txt
    ├── log3.txt
    ├── log4.txt
    └── log5.txt

BERIKUT LINK DESKRIPSI HASIL DOKUMENTASI GAMBAR DARI LANGKAH 1-8
(https://drive.google.com/file/d/1VrifpuUz2Jp4Wfr1SlaVp5pgvdoRKswu/view?usp=sharing)

# BERIKUT LINK DESKRIPSI HASIL DOKUMENTASI GAMBAR "Perintah membuat 20 file"
(https://drive.google.com/drive/folders/1ZMS2Xhjdq6FYEykEurEjgZ5ndSkbtVS_)

---




# NO. 2
# LANGKAH 2 SCRIPT ORGANISASI FILE
# PROYEK: MENYORTIR FILE MENGGUNAKAN PERINTAH LINUX

Berikut ini langkah-langkah pembuatan dan penjelasan kode yang terlihat pada gambar:


---

#LANGKAH 1: BUAT STRUKTUR DIREKTORI

Pertama, kita membuat sebuah direktori bernama sorted_Files untuk menampung file hasil penyortiran.

vboxuser@toriqubuntu:~$ mkdir sorted_Files

Penjelasan:

mkdir (make directory) digunakan untuk membuat folder/direktori baru.

sorted_Files adalah nama folder yang akan dibuat.

Setelah perintah dijalankan, di dalam direktori kerja (home) akan muncul folder bernama sorted_Files.



---

#LANGKAH 2: MENCARI FILE BERDASARKAN EKSTENSI

Gunakan perintah find untuk mencari semua file berakhiran .txt di dalam direktori saat ini.

vboxuser@toriqubuntu:~$ find . -type f -name "*.txt"

Penjelasan:

find . berarti mencari di direktori saat ini (titik . menandakan direktori aktif).

-type f artinya hanya mencari file (bukan folder).

-name "*.txt" berarti mencari semua file dengan ekstensi .txt.

Hasilnya akan menampilkan daftar file teks seperti files1.txt, files2.txt, report.txt, dan sebagainya.



---

#LANGKAH 3: MEMINDAHKAN FILE .txt KE FOLDER sorted_Files

Gunakan perintah find dengan opsi -exec mv untuk memindahkan semua file .txt yang ditemukan ke dalam folder sorted_Files.

vboxuser@toriqubuntu:~$ find . -type f -name "*.txt" -exec mv {} sorted_Files/ \;

Penjelasan:

-exec mv {} sorted_Files/ \; artinya setiap file yang ditemukan oleh find akan dieksekusi dengan perintah mv (move).

{} adalah placeholder yang mewakili nama file yang ditemukan.

\; menandakan akhir dari perintah -exec.

Semua file .txt akan dipindahkan ke dalam folder sorted_Files.



---

#LANGKAH 4: MENCARI FILE GAMBAR (.jpg dan .png)

Setelah file teks dipindahkan, sekarang cari file dengan ekstensi .jpg dan .png.

vboxuser@toriqubuntu:~$ find . -type f -name "*.jpg" -o -name "*.png"

Penjelasan:

-name "*.jpg" mencari file dengan ekstensi .jpg.

-o berarti OR, digunakan untuk menambahkan kondisi lain.

-name "*.png" mencari file dengan ekstensi .png.

Dengan perintah ini, sistem akan menampilkan semua file gambar di direktori aktif.



---

#LANGKAH 5: MENYALIN FILE GAMBAR KE FOLDER sorted_Files

Gunakan perintah find dan cp (copy) agar file gambar disalin (bukan dipindahkan) ke dalam folder sorted_Files.

vboxuser@toriqubuntu:~$ find . -type f \( -name "*.jpg" -o -name "*.png" \) -exec cp {} sorted_Files/ \;

Penjelasan:

cp digunakan untuk menyalin file (tidak menghapus file aslinya).

Tanda kurung \( ... \) digunakan agar ekspresi -name digabung dengan benar.

File .jpg dan .png yang ditemukan akan disalin ke folder sorted_Files.



---

#LANGKAH 6: MEMVERIFIKASI FILE DI DALAM FOLDER

Setelah semua perintah dijalankan, kita bisa melihat isi folder sorted_Files dengan perintah:

vboxuser@toriqubuntu:~$ ls sorted_Files

Penjelasan:

ls menampilkan daftar isi folder.

Folder sorted_Files sekarang berisi file .txt, .jpg, dan .png hasil sortir.



---

# BERIKUT LINK DESKRIPSI HASIL DOKUMENTASI GAMBAR :
(https://drive.google.com/file/d/1fnGEoYtiRf5M9vJGNVS4jW9OGJs0tzFC/view?usp=drivesdk)




# No. 3
# LANGKAH 3 FUNGSI PENCARIAN

# PROYEK SISTEM OPERASI – PENGELOLAAN FILE DAN PENCARIAN

---

# LANGKAH 1: BUAT STRUKTUR DIREKTORI

Buka terminal, lalu buat folder proyek utama bernama proyek_sistem_operasi.

mkdir proyek_sistem_operasi

Masuk ke dalam direktori proyek:

cd proyek_sistem_operasi

Kemudian buat beberapa subdirektori untuk menyimpan berbagai jenis file:

mkdir images documents logs sorted_files archives

Penjelasan:

mkdir → membuat direktori baru.

images → folder untuk gambar.

documents → folder untuk dokumen teks.

logs → folder untuk file catatan sistem.

sorted_files → folder untuk file yang sudah diurutkan.

archives → folder arsip atau cadangan file.



---

# LANGKAH 2: CEK ISI DIREKTORI

Gunakan perintah ls untuk melihat daftar folder yang sudah dibuat:

ls

Hasilnya:

images  documents  logs  sorted_files  archives


---

# LANGKAH 3: MENCARI FILE BERDASARKAN NAMA

Misalkan kamu ingin mencari file bernama doc1.txt di dalam direktori ini, gunakan:

find . -name "doc1.txt"

Penjelasan:

find → digunakan untuk mencari file atau direktori.

. → artinya pencarian dilakukan mulai dari direktori saat ini.

-name → menentukan bahwa pencarian berdasarkan nama file.

"doc1.txt" → nama file yang ingin dicari.



---

# LANGKAH 4: MENCARI FILE BERDASARKAN UKURAN

Untuk mencari file yang berukuran lebih besar dari 1 kilobyte, jalankan:

find . -size +1k

Penjelasan:

find → perintah pencarian.

-size +1k → menampilkan semua file yang ukurannya lebih dari 1 kilobyte (1024 byte).

Tanda + berarti “lebih besar dari”.



---

# LANGKAH 5: MENCARI TEKS DI DALAM FILE DENGAN grep

Jika kamu ingin mencari kata “log” di semua file yang ada di dalam folder documents, gunakan:

grep "log" -r documents/

Penjelasan:

grep → mencari teks tertentu di dalam file.

"log" → kata yang ingin dicari.

-r → pencarian secara rekursif (mencari ke seluruh subdirektori di dalam documents).

documents/ → folder tempat melakukan pencarian.

# BERIKUT LINK DESKRIPSI HASIL DOKUMENTASI GAMBAR :
(https://drive.google.com/file/d/1ObKk4hT8h1ugm4lPuWHx5-1tK9upfoYj/view?usp=drivesdk)





# No. 4
# Langkah 4 – Generate Laporan File Sistem

# Berikut langkah penulisan syntax nya
1.  echo "=== LAPORAN FILE SISTEM ===" > report.txt 
- Perintah  echo  digunakan untuk mencetak teks.
-  "=== LAPORAN FILE SISTEM ==="  adalah teks yang akan dicetak.
-  >  adalah operator pengalihan (redirection). Dalam hal ini, ia mengalihkan output dari perintah  echo  ke file  report.txt . Jika file  report.txt  sudah ada, isinya akan ditimpa.
2.  echo "Jumlah File :" >> report.txt 
- Sama seperti sebelumnya,  echo  mencetak teks.
-  "Jumlah File :"  adalah teks yang akan dicetak.
-  >>  adalah operator pengalihan yang menambahkan output ke file  report.txt . Jika file  report.txt  sudah ada, teks akan ditambahkan di akhir file.
3.  find . -type f | wc -l >> report.txt 
-  find . -type f  mencari semua file (  -type f ) di direktori saat ini ( . ).
-  |  adalah pipe, yang mengalihkan output dari perintah  find  ke perintah  wc .
-  wc -l  menghitung jumlah baris (lines) yang diterima dari input (dalam hal ini, daftar file dari perintah  find ).
-  >> report.txt  menambahkan jumlah file ke file  report.txt .
- Catatan: Pada gambar yang Anda berikan, ada kesalahan pada perintah ini ( wc: invalid option '1' ). Opsi yang benar untuk menghitung baris adalah  -l  (huruf L kecil), bukan  -1  (angka satu).
4.  echo "Jumlah folder :" >> report.txt 
- Sama seperti sebelumnya, mencetak teks ke file  report.txt .
5.  find . -type d | wc -l >> report.txt 
-  find . -type d  mencari semua direktori (  -type d ) di direktori saat ini ( . ).
-  wc -l  menghitung jumlah direktori.
-  >> report.txt  menambahkan jumlah direktori ke file  report.txt .
6.  echo "Ukuran total direktori :" >> report.txt 
- Mencetak teks ke file  report.txt .
7.  du -sh >> report.txt 
-  du -sh  menghitung penggunaan disk dari direktori saat ini ( . ) dalam format yang mudah dibaca (human-readable).
-  >> report.txt  menambahkan output dari perintah  du  ke file  report.txt .
8.  echo "Daftar file :" >> report.txt 
- Mencetak teks ke file  report.txt .
9.  ls -lhr >> report.txt 
-  ls -lhr  mencantumkan semua file dan direktori di direktori saat ini dalam format long listing (  -l ), human-readable sizes (  -h ), dan terbalik urutannya (  -r ).
-  >> report.txt  menambahkan daftar file ke file  report.txt .
 
# BERIKUT LINK DESKRIPSI HASIL DOKUMENTASI GAMBAR :
(https://drive.google.com/file/d/1fxJ8IM45mF7IbiB3dVOjzs-BtTumgayJ/view?usp=drivesdk)

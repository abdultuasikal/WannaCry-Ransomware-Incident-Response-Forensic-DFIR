# WannaCry-Ransomware-Incident-Response-Forensic-DFIR

Dokumentasi investigasi forensik digital dan respons insiden (Digital Forensics and Incident Response — DFIR) pada simulasi penanganan insiden ransomware WannaCry (Wana Decrypt0r 2.0). Repositori portofolio ini mencatat observasi dampak infeksi pada host Windows, akuisisi bit-by-bit menggunakan Guymager 0.8.13, pemetaan partisi dan evidence locker di Autopsy Forensic Browser 2.24, penelusuran artefak file, strings dan manifest biner serta berkas .WNCRY, hingga ekstraksi sampel malware secara terisolasi.

---

## Ringkasan Eksekutif

Simulasi penanganan insiden dilakukan setelah host Windows terdampak eksekusi ransomware WannaCry. Aktivitas serangan teramati melalui jendela Wana Decrypt0r 2.0, pesan tebusan pada wallpaper, berkas @Please_Read_Me@ dan @WanaDecryptor@, serta enkripsi berkas pada direktori data menjadi ekstensi .WNCRY.

Untuk menjaga keutuhan barang bukti, disk /dev/sda dikloning secara bit-by-bit dengan Guymager 0.8.13 ke format EnCase .Exx (2047 MiB per segmen) dengan verifikasi integritas hingga status Finished - Verified & ok. Selanjutnya, image diproses di Autopsy Forensic Browser 2.24 (Investigasi_WannaCry / PC_Korban_Windows), artefak pada partisi D:/ dan F:/ dianalisis melalui File Browsing Mode dan Deleted File Recovery Mode, serta sampel biner diekstraksi menggunakan icat ke direktori kerja sebagai WanaDecryptor.exe.bin (240K / 245,760 bytes).

---

## Profil Target, Akuisisi & Artefak

- Perangkat Sumber: /dev/sda — ST250DM000-1BD141, Serial 9VYG3Y97, 250,059,350,016 bytes (233GiB / 250GB), Sector size 512 bytes
- Akuisisi Guymager: GUYMAGER 0.8.13, format .Exx (2047 MiB), Case Wannacry, Examiner Tuasikal, status Finished - Verified & ok
- Lokasi Hasil Kloning: /media/ventoy_rw/datakorban/Abdul (MD5 dan SHA-256 aktif, verifikasi image aktif, durasi 02:46:57, 0 bad sectors)
- Autopsy Case & Host: Investigasi_WannaCry (Tuasikal_Abdul), Host PC_Korban_Windows (Asia/Jakarta, timeskew 0)
- Konfigurasi Host Autopsy: /var/lib/autopsy/Investigasi_WannaCry/PC_Korban_Windows/host.aut (img1 -> images/ewf1, vol1 dos, vol2–vol5 ntfs)
- Volume Terpilih di Autopsy: D:/ (ewf1-104448-132049380, ntfs) pada menu Open Image
- Artefak Utama di Image: @WanaDecryptor@.bmp (1,440,054 bytes), @WanaDecryptor@.exe (245,760 bytes), WannaCrypt0r.exe (3,514,368 bytes), t.wnry (65,816 bytes), u.wnry (245,760 bytes), taskdl.exe (20,480 bytes), taskse.exe (20,480 bytes), @Please_Read_Me@.txt (933 bytes), Screenshot (1).png (365,323 bytes), Screenshot (2).png (178,823 bytes), Screenshot (3).png (154,613 bytes), serta berkas .WNCRY
- Sampel Biner Terekstrak: /home/kali/Documents/WanaDecryptor.exe.bin (240K / 240.0 KiB / 245,760 bytes, diekstrak via icat dari offset 104448 pada inode 109886-128-1)

---

## Tahapan Investigasi & Temuan

### 1. Observasi Dampak & Artefak pada Host Windows
- Jendela & Wallpaper Ransom Note: Wana Decrypt0r 2.0 tampil menuntut pembayaran $600 dalam Bitcoin ke alamat 12t9YDPgwueZ9NyMgw519p7AA8isjr6SMw beserta instruksi pada latar belakang desktop.
- Artefak & Berkas .WNCRY: Teramati berkas @Please_Read_Me@ dan @WanaDecryptor@ serta berkas berakhiran .WNCRY pada direktori Local Disk (D:) \ Berkas (23 items) dan Local Disk (D:) \ Hasil Pentest Juli 2022 (10 items).

### 2. Akuisisi & Verifikasi Disk dengan Guymager
- Kloning /dev/sda (9VYG3Y97) dikonfigurasi ke format Expert Witness Format (.Exx, split 2047 MiB) ke /media/ventoy_rw/datakorban/Abdul dengan kalkulasi MD5 & SHA-256 serta verifikasi image aktif.
- Proses terpantau saat verifikasi berjalan (65%) hingga selesai 100% (0 bad sectors, durasi 02:46:57) dengan status Finished - Verified & ok.

### 3. Pemrosesan Case, Partisi & Pemilihan Volume di Autopsy 2.24
- Layanan Autopsy Forensic Browser 2.24 dijalankan melalui sudo autopsy dan diakses di http://localhost:9999/autopsy untuk membuat case Investigasi_WannaCry dan host PC_Korban_Windows.
- Image diimpor sebagai Disk dengan metode Symlink menjadi img1 (images/ewf1), dan berdasarkan detail file system, mmls, serta isi host.aut, terpetakan empat volume partisi (vol2–vol5):
  - vol2 (C:): sektor 2048 – 104447 (ntfs, ewf1-2048-104447)
  - vol3 (D:): sektor 104448 – 132049380 (ntfs, ewf1-104448-132049380)
  - vol4 (E:): sektor 132050944 – 133119999 (ntfs, ewf1-132050944-133119999)
  - vol5 (F:): sektor 133122048 – 488394751 (ntfs, ewf1-133122048-488394751)
- Pada halaman pemilihan volume (Open Image), volume D:/ (ewf1-104448-132049380, ntfs) dipilih untuk analisis lebih lanjut bersama opsi Case Gallery, Host Gallery, Host Manager, File Activity Time Lines, Image Integrity, dan Hash Databases.

### 4. Analisis Artefak File, Biner & Berkas Terenkripsi di Autopsy
Melalui File Browsing Mode dan tampilan konten/metadata pada Autopsy, teridentifikasi beberapa artefak penting:
- Artefak & Komponen Biner Terkait WannaCry: Pada partisi D:/ dan folder Downloads (D:/Users/Cybersecurity/Downloads), ditemukan @WanaDecryptor@.bmp (1,440,054 bytes), @WanaDecryptor@.exe (245,760 bytes), t.wnry (65,816 bytes), TaskData/, taskdl.exe (20,480 bytes), taskse.exe (20,480 bytes), u.wnry (245,760 bytes), serta WannaCrypt0r.exe (3,514,368 bytes, teridentifikasi sebagai PE32 executable for MS Windows 4.00 (GUI), Intel i386, 4 sections dengan header MZ dan pesan This program cannot be run in DOS mode.).
- Tangkapan Layar & Berkas Gambar (D:/Users/Cybersecurity/Pictures/Screenshots): Terlihat berkas Screenshot (1).png (365,323 bytes), Screenshot (2).png (178,823 bytes), dan Screenshot (3).png (154,613 bytes, PNG image data, 1360 x 768, 8-bit/color RGBA, non-interlaced) yang memuat thumbnail tampilan ransom note / jendela Wana Decrypt0r 2.0.
- Analisis Strings / Manifest Biner: Pada tampilan ASCII Strings biner PE32 executable for MS Windows 4.00 (GUI), Intel i386, 4 sections, teramati manifest XML (encoding="UTF-8" standalone="yes") dengan assemblyIdentity name="Hola", version="1.0.0.1", processorArchitecture="X86", dan ketergantungan Microsoft.Windows.Common-Controls (6.0.0.0).
- Artefak pada Volume F:/ & Berkas .WNCRY: Pada mode pemulihan dan penelusuran direktori F:/ teramati berkas @Please_Read_Me@.txt (933 bytes), @WanaDecryptor@.exe (245,760 bytes), serta berkas terenkripsi .WNCRY (ABDUL_RAHMAN_TUASIKAL_CV.pdf.WNCRY berukuran 159,592 bytes dan Bug Report YesWeHack.pdf.WNCRY berukuran 1,784,376 bytes), selain entri dokumen pada Deleted File Recovery Mode.

### 5. Ekstraksi Sampel Biner Malware (WanaDecryptor.exe.bin)
- Dari image yang terhubung ke case (/var/lib/autopsy/Investigasi_WannaCry/PC_Korban_Windows/images/ewf1), sampel biner diekstraksi menggunakan sudo icat -o 104448 /var/lib/autopsy/Investigasi_WannaCry/PC_Korban_Windows/images/ewf1 109886-128-1 > ~/Documents/WanaDecryptor.exe.bin.
- Hasil ekstraksi terkonfirmasi di /home/kali/Documents/WanaDecryptor.exe.bin dengan ukuran 240K (240.0 KiB / 245,760 bytes), baik di terminal maupun file manager Thunar.

---

## Daftar 28 Bukti Visual 

- 01-windows-wannacry-desktop.jpg — Jendela Wana Decrypt0r 2.0 dan pesan tebusan pada latar belakang desktop host Windows[cite: 3]
- 02-windows-d-berkas-wncry.png — Berkas @Please_Read_Me@, @WanaDecryptor@, dan berkas .WNCRY pada direktori Local Disk (D:) \ Berkas[cite: 4]
- 03-windows-d-hasil-pentest-wncry.png — Berkas @Please_Read_Me@, @WanaDecryptor@, dan berkas .WNCRY pada direktori Local Disk (D:) \ Hasil Pentest Juli 2022[cite: 5]
- 04-guymager-device-selection.jpg — Pemilihan perangkat sumber /dev/sda (ST250DM000-1BD141, 9VYG3Y97, 250GB) pada Guymager 0.8.13[cite: 6]
- 05-guymager-acquisition-config.jpg — Konfigurasi akuisisi format .Exx (2047 MiB) ke /media/ventoy_rw/datakorban/Abdul dengan MD5 dan SHA-256[cite: 7]
- 06-guymager-verifying-65.jpg — Proses verifikasi image /dev/sda berjalan pada progres 65% dengan 0 bad sectors[cite: 8]
- 07-guymager-finished-verified-ok.jpg — Status akuisisi dan verifikasi selesai 100% (Finished - Verified & ok, durasi 02:46:57)[cite: 9]
- 08-autopsy-cli-launch.png — Menjalankan Autopsy Forensic Browser 2.24 melalui sudo autopsy pada port 9999[cite: 10]
- 09-autopsy-browser-home.png — Tampilan awal Autopsy Forensic Browser 2.24 di http://localhost:9999/autopsy[cite: 11]
- 10-autopsy-create-new-case.png — Form pembuatan case baru Investigasi_WannaCry oleh investigator Tuasikal_Abdul[cite: 12]
- 11-autopsy-case-created-add-host.png — Konfirmasi pembuatan direktori dan file konfigurasi case.aut lalu lanjut ke Add Host[cite: 13]
- 12-autopsy-add-new-host.png — Pengisian host PC_Korban_Windows dengan time zone Asia/Jakarta dan timeskew 0[cite: 14]
- 13-autopsy-host-created-add-image.png — Konfirmasi pembuatan direktori host dan host.aut lalu lanjut ke Add Image[cite: 15]
- 14-autopsy-add-new-image-path.png — Penentuan lokasi image /mnt/ewf_abdul/ewf1 dengan tipe Disk dan metode Symlink[cite: 16]
- 15-autopsy-image-details-partitions-1-2.png — Detail image images/ewf1 serta pemetaan Partition 1 (C:) dan Partition 2 (D:)[cite: 17]
- 16-autopsy-partitions-2-4-and-mmls.png — Pemetaan partisi lanjutan (D:, E:, F:) beserta output tabel partisi mmls[cite: 18]
- 17-autopsy-volumes-added-evidence-locker.png — Penautan image ke evidence locker sebagai img1 serta penambahan volume vol1 hingga vol5[cite: 19]
- 18-autopsy-open-image-select-d.png — Halaman Open Image dengan pemilihan volume D:/ (ewf1-104448-132049380, ntfs)[cite: 20]
- 19-autopsy-d-wanadecryptor-bmp-exe.png — File Browsing Mode pada D:/ menampilkan @WanaDecryptor@.bmp dan @WanaDecryptor@.exe

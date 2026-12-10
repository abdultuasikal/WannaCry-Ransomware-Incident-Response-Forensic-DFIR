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

### 1. Observasi Dampak & Akuisisi Disk (Batch 1 — 10 Gambar)
- Jendela & Wallpaper Ransom Note: Wana Decrypt0r 2.0 tampil menuntut pembayaran $600 dalam Bitcoin ke alamat 12t9YDPgwueZ9NyMgw519p7AA8isjr6SMw beserta instruksi pada latar belakang desktop.
- Artefak & Berkas .WNCRY: Teramati berkas @Please_Read_Me@ dan @WanaDecryptor@ serta berkas berakhiran .WNCRY pada direktori Local Disk (D:) \ Berkas (23 items) dan Local Disk (D:) \ Hasil Pentest Juli 2022 (10 items).
- Akuisisi & Verifikasi Guymager 0.8.13: Disk /dev/sda (ST250DM000-1BD141, 9VYG3Y97) dikloning ke format EnCase .Exx (2047 MiB) ke /media/ventoy_rw/datakorban/Abdul dengan MD5 dan SHA-256 aktif, terpantau saat verifikasi 65% hingga selesai 100% (Finished - Verified & ok, 0 bad sectors, durasi 02:46:57).
- Inisiasi Autopsy Forensic Browser 2.24: Layanan dijalankan melalui sudo autopsy pada port 9999 dan dibuka di http://localhost:9999/autopsy untuk memulai pembuatan case Investigasi_WannaCry.

### 2. Pembuatan Case, Host, Image & Pemetaan Partisi (Batch 2 — 10 Gambar)
- Pembuatan Case & Host: Case Investigasi_WannaCry dibuat oleh investigator Tuasikal_Abdul (menghasilkan case.aut) lalu ditambahkan host PC_Korban_Windows dengan time zone Asia/Jakarta dan timeskew 0 (menghasilkan host.aut).
- Impor Image & Tabel Partisi: Image di lokasi /mnt/ewf_abdul/ewf1 ditambahkan sebagai Disk dengan metode Symlink menjadi img1 (images/ewf1), memetakan partisi NTFS (C: sektor 2048–104447, D: sektor 104448–132049380, E: sektor 132050944–133119999, F: sektor 133122048–488394751) beserta output mmls dan penambahan volume vol1–vol5.
- Pemilihan Volume & Artefak Awal D:/: Pada halaman Open Image dipilih volume D:/ (ewf1-104448-132049380, ntfs), menampilkan @WanaDecryptor@.bmp (1,440,054 bytes) dan @WanaDecryptor@.exe (245,760 bytes) di root D:/ serta komponen WannaCry (t.wnry, TaskData/, taskdl.exe, taskse.exe, u.wnry, dan WannaCrypt0r.exe berukuran 3,514,368 bytes dengan header PE32 executable for MS Windows 4.00 (GUI), Intel i386, 4 sections) di folder Downloads.

### 3. Analisis Artefak Gambar, Manifest Biner, Partisi F:/ & Ekstraksi Sampel (Batch 3 — 8 Gambar)
- Tangkapan Layar Pengguna: Di direktori D:/Users/Cybersecurity/Pictures/Screenshots teridentifikasi Screenshot (1).png (365,323 bytes), Screenshot (2).png (178,823 bytes), dan Screenshot (3).png (154,613 bytes), masing-masing berupa PNG image data, 1360 x 768, 8-bit/color RGBA, non-interlaced dengan thumbnail tampilan insiden.
- Manifest XML pada Biner PE32: Pada tampilan ASCII Strings biner PE32 terungkap manifest XML dengan assemblyIdentity name="Hola", version="1.0.0.1", processorArchitecture="X86", type="win32", serta ketergantungan Microsoft.Windows.Common-Controls (6.0.0.0).
- Artefak Volume F:/ & Mode Pemulihan: Pada volume F:/ melalui Deleted File Recovery Mode dan File Browsing Mode teramati berkas @Please_Read_Me@.txt (933 bytes), @WanaDecryptor@.exe (245,760 bytes), serta berkas terenkripsi .WNCRY (ABDUL_RAHMAN_TUASIKAL_CV.pdf.WNCRY berukuran 159,592 bytes dan Bug Report YesWeHack.pdf.WNCRY berukuran 1,784,376 bytes).
- Ekstraksi & Verifikasi Sampel Biner: Setelah verifikasi /var/lib/autopsy/Investigasi_WannaCry/PC_Korban_Windows/host.aut, sampel biner diekstraksi menggunakan sudo icat -o 104448 /var/lib/autopsy/Investigasi_WannaCry/PC_Korban_Windows/images/ewf1 109886-128-1 > ~/Documents/WanaDecryptor.exe.bin dan terkonfirmasi berukuran 240K (240.0 KiB / 245,760 bytes) di direktori Documents.

---

## Daftar 28 Bukti Visual Portofolio

### Batch 1 (Gambar 01–10)
- 01-windows-wannacry-desktop.jpg — Jendela Wana Decrypt0r 2.0 dan pesan tebusan pada latar belakang desktop host Windows[cite: 2]
- 02-windows-d-berkas-wncry.png — Berkas @Please_Read_Me@, @WanaDecryptor@, dan berkas .WNCRY pada direktori Local Disk (D:) \ Berkas[cite: 3]
- 03-windows-d-hasil-pentest-wncry.png — Berkas @Please_Read_Me@, @WanaDecryptor@, dan berkas .WNCRY pada direktori Local Disk (D:) \ Hasil Pentest Juli 2022[cite: 4]
- 04-guymager-device-selection.jpg — Pemilihan perangkat sumber /dev/sda (ST250DM000-1BD141, 9VYG3Y97, 250GB) pada Guymager 0.8.13[cite: 5]
- 05-guymager-acquisition-config.jpg — Konfigurasi akuisisi format .Exx (2047 MiB) ke /media/ventoy_rw/datakorban/Abdul dengan MD5 dan SHA-256[cite: 6]
- 06-guymager-verifying-65.jpg — Proses verifikasi image /dev/sda berjalan pada progres 65% dengan 0 bad sectors[cite: 7]
- 07-guymager-finished-verified-ok.jpg — Status akuisisi dan verifikasi selesai 100% (Finished - Verified & ok, durasi 02:46:57)[cite: 8]
- 08-autopsy-cli-launch.png — Menjalankan Autopsy Forensic Browser 2.24 melalui sudo autopsy pada port 9999[cite: 9]
- 09-autopsy-browser-home.png — Tampilan awal Autopsy Forensic Browser 2.24 di http://localhost:9999/autopsy[cite: 10]
- 10-autopsy-create-new-case.png — Form pembuatan case baru Investigasi_WannaCry oleh investigator Tuasikal_Abdul[cite: 11]

### Batch 2 (Gambar 11–20)
- 11-autopsy-case-created-add-host.png — Konfirmasi pembuatan direktori dan file konfigurasi case.aut lalu lanjut ke Add Host[cite: 12]
- 12-autopsy-add-new-host.png — Pengisian host PC_Korban_Windows dengan time zone Asia/Jakarta dan timeskew 0[cite: 13]
- 13-autopsy-host-created-add-image.png — Konfirmasi pembuatan direktori host dan host.aut lalu lanjut ke Add Image[cite: 14]
- 14-autopsy-add-new-image-path.png — Penentuan lokasi image /mnt/ewf_abdul/ewf1 dengan tipe Disk dan metode Symlink[cite: 15]
- 15-autopsy-image-details-partitions-1-2.png — Detail image images/ewf1 serta pemetaan Partition 1 (C:) dan Partition 2 (D:)[cite: 16]
- 16-autopsy-partitions-2-4-and-mmls.png — Pemetaan partisi lanjutan (D:, E:, F:) beserta output tabel partisi mmls[cite: 17]
- 17-autopsy-volumes-added-evidence-locker.png — Penautan image ke evidence locker sebagai img1 serta penambahan volume vol1 hingga vol5[cite: 18]
- 18-autopsy-open-image-select-d.png — Halaman Open Image dengan pemilihan volume D:/ (ewf1-104448-132049380, ntfs)[cite: 19]
- 19-autopsy-d-wanadecryptor-bmp-exe.png — File Browsing Mode pada D:/ menampilkan @WanaDecryptor@.bmp dan @WanaDecryptor@.exe[cite: 20]
- 20-autopsy-downloads-wannacrypt0r-exe.png — Penemuan komponen WannaCry dan header PE32 WannaCrypt0r.exe di folder Downloads[cite: 21]

### Batch 3 (Gambar 21–28)
- 21-autopsy-screenshots-thumb-1.jpg — Inspeksi Screenshot (1).png pada D:/Users/Cybersecurity/Pictures/Screenshots beserta thumbnail[cite: 22]
- 22-autopsy-screenshots-thumb-2.jpg — Inspeksi Screenshot (2).png pada D:/Users/Cybersecurity/Pictures/Screenshots beserta thumbnail[cite: 23]
- 23-autopsy-screenshots-thumb-3.jpg — Inspeksi Screenshot (3).png pada D:/Users/Cybersecurity/Pictures/Screenshots beserta thumbnail[cite: 24]
- 24-autopsy-pe32-strings-manifest-hola.png — Cuplikan ASCII Strings biner PE32 yang memuat manifest XML dengan assemblyIdentity name="Hola"[cite: 25]
- 25-autopsy-f-deleted-recovery-mode.png — Tampilan Deleted File Recovery Mode pada partisi F:/ dengan entri berkas dokumen[cite: 26]
- 26-autopsy-f-please-read-me-and-wncry.png — Penemuan @Please_Read_Me@.txt, @WanaDecryptor@.exe, dan berkas .WNCRY pada partisi F:/[cite: 27]
- 27-host-aut-and-icat-extraction.png — Verifikasi isi host.aut dan ekstraksi sampel biner via sudo icat ke ~/Documents/WanaDecryptor.exe.bin[cite: 28]
- 28-documents-wanadecryptor-exe-bin.png — Konfirmasi file hasil ekstraksi WanaDecryptor.exe.bin (240.0 KiB / 245,760 bytes) di folder Documents[cite: 29]

---

## Struktur Direktori Portofolio

WannaCry-Ransomware-Incident-Response-Forensic-DFIR/
├── README.md
└── screenshots/
    ├── 01-windows-wannacry-desktop.jpg
    ├── 02-windows-d-berkas-wncry.png
    ├── 03-windows-d-hasil-pentest-wncry.png
    ├── 04-guymager-device-selection.jpg
    ├── 05-guymager-acquisition-config.jpg
    ├── 06-guymager-verifying-65.jpg
    ├── 07-guymager-finished-verified-ok.jpg
    ├── 08-autopsy-cli-launch.png
    ├── 09-autopsy-browser-home.png
    ├── 10-autopsy-create-new-case.png
    ├── 11-autopsy-case-created-add-host.png
    ├── 12-autopsy-add-new-host.png
    ├── 13-autopsy-host-created-add-image.png
    ├── 14-autopsy-add-new-image-path.png
    ├── 15-autopsy-image-details-partitions-1-2.png
    ├── 16-autopsy-partitions-2-4-and-mmls.png
    ├── 17-autopsy-volumes-added-evidence-locker.png
    ├── 18-autopsy-open-image-select-d.png
    ├── 19-autopsy-d-wanadecryptor-bmp-exe.png
    ├── 20-autopsy-downloads-wannacrypt0r-exe.png
    ├── 21-autopsy-screenshots-thumb-1.jpg
    ├── 22-autopsy-screenshots-thumb-2.jpg
    ├── 23-autopsy-screenshots-thumb-3.jpg
    ├── 24-autopsy-pe32-strings-manifest-hola.png
    ├── 25-autopsy-f-deleted-recovery-mode.png
    ├── 26-autopsy-f-please-read-me-and-wncry.png
    ├── 27-host-aut-and-icat-extraction.png
    └── 28-documents-wanadecryptor-exe-bin.png

> Catatan Etika & Privasi: Data pribadi maupun nama berkas sensitif disamarkan sebelum publikasi, dan seluruh sampel malware ditangani secara terisolasi untuk kebutuhan pembelajaran dan dokumentasi portofolio DFIR.

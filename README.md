# WannaCry-Ransomware-Incident-Response-Forensic-DFIR

Dokumentasi investigasi forensik digital dan respons insiden (Digital Forensics and Incident Response — DFIR) pada simulasi penanganan insiden ransomware WannaCry (Wana Decrypt0r 2.0). Repositori portofolio ini mencatat observasi dampak infeksi pada host Windows, akuisisi bit-by-bit menggunakan Guymager 0.8.13, pemetaan partisi dan evidence locker di Autopsy Forensic Browser 2.24, penelusuran artefak file, strings dan manifest biner serta berkas .WNCRY, hingga ekstraksi sampel malware secara terisolasi.

---

## Ringkasan Eksekutif

Simulasi penanganan insiden dilakukan setelah host Windows terdampak eksekusi ransomware WannaCry. Aktivitas serangan teramati melalui jendela Wana Decrypt0r 2.0, pesan tebusan pada wallpaper, berkas @Please_Read_Me@ dan @WanaDecryptor@, serta enkripsi berkas pada direktori data menjadi ekstensi .WNCRY.

Untuk menjaga keutuhan barang bukti, disk /dev/sda dikloning secara bit-by-bit dengan Guymager 0.8.13 ke format EnCase .Exx (2047 MiB per segmen) dengan verifikasi integritas hingga status Finished - Verified & ok. Selanjutnya, image diproses di Autopsy Forensic Browser 2.24 (Investigasi_WannaCry / PC_Korban_Windows), artefak pada partisi D:/ dan F:/ dianalisis melalui File Browsing Mode dan Deleted File Recovery Mode, serta sampel biner diekstraksi menggunakan icat ke direktori kerja sebagai WanaDecryptor.exe.bin (240K / 245,760 bytes).

---

## Profil Target, Akuisisi & Artefak

| Komponen | Detail |
| :--- | :--- |
| Perangkat Sumber | /dev/sda — ST250DM000-1BD141, Serial 9VYG3Y97, 250,059,350,016 bytes (233GiB / 250GB), Sector size: 512 bytes |
| Akuisisi Guymager | GUYMAGER 0.8.13, format .Exx (2047 MiB), Case: Wannacry, Examiner: Tuasikal, status Finished - Verified & ok |
| Lokasi Hasil Kloning | /media/ventoy_rw/datakorban/ (Abdul.E01–Abdul.E86 dan Abdul.info, 87 berkas, 170.8 GiB) |
| Autopsy Case & Host | Investigasi_WannaCry (Tuasikal_Abdul), Host: PC_Korban_Windows (Asia/Jakarta, timeskew 0) |
| Konfigurasi Host Autopsy | /var/lib/autopsy/Investigasi_WannaCry/PC_Korban_Windows/host.aut (img1 -> images/ewf1, vol1 dos, vol2–vol5 ntfs) |
| Volume Terpilih di Autopsy | D:/ (ewf1-104448-132049380, ntfs) pada menu Open Image (view=16) |
| Artefak Utama di Image | @WanaDecryptor@.bmp (1,440,054 B), @WanaDecryptor@.exe (245,760 B), WannaCrypt0r.exe (3,514,368 B), t.wnry (65,816 B), u.wnry (245,760 B), taskdl.exe (20,480 B), taskse.exe (20,480 B), @Please_Read_Me@.txt (933 B), serta berkas .WNCRY |
| Sampel Biner Terekstrak | /home/kali/Documents/WanaDecryptor.exe.bin (240K / 240.0 KiB / 245,760 bytes, diekstrak via icat dari offset 104448) |

---

## Tahapan Investigasi & Temuan

### 1. Observasi Dampak & Artefak pada Host Windows
- Jendela & Wallpaper Ransom Note: Wana Decrypt0r 2.0 tampil menuntut pembayaran $600 dalam Bitcoin ke alamat 12t9YDPgwueZ9NyMgw519p7AA8isjr6SMw beserta instruksi pada latar belakang desktop.
- Artefak & Berkas .WNCRY: Teramati berkas @Please_Read_Me@ dan @WanaDecryptor@ serta berkas berakhiran .WNCRY pada direktori Local Disk (D:) \ Berkas (23 items) dan Local Disk (D:) \ Hasil Pentest Juli 2022 (10 items).

### 2. Akuisisi & Verifikasi Disk dengan Guymager
- Kloning /dev/sda (9VYG3Y97) dikonfigurasi ke format Expert Witness Format (.Exx, split 2047 MiB) ke /media/ventoy_rw/datakorban/Abdul dengan kalkulasi MD5 & SHA-256 serta verifikasi image aktif.
- Proses berjalan hingga verifikasi selesai (100%, 0 bad sectors, durasi 02:46:57) dengan status Finished - Verified & ok, menghasilkan 87 berkas (Abdul.E01–Abdul.E86 dan Abdul.info, 170.8 GiB).

### 3. Pemrosesan Case, Partisi & Pemilihan Volume di Autopsy 2.24
- Case Investigasi_WannaCry dan host PC_Korban_Windows dibuat di Autopsy Forensic Browser 2.24 (http://localhost:9999/autopsy), lalu image diimpor sebagai Disk (Symlink) menjadi img1 (images/ewf1).
- Berdasarkan detail file system, mmls, dan isi host.aut, terpetakan empat volume partisi (vol2–vol5):
  - vol2 (C:): sektor 2048 – 104447 (ntfs, ewf1-2048-104447)
  - vol3 (D:): sektor 104448 – 132049380 (ntfs, ewf1-104448-132049380)
  - vol4 (E:): sektor 132050944 – 133119999 (ntfs, ewf1-132050944-133119999)
  - vol5 (F:): sektor 133122048 – 488394751 (ntfs, ewf1-133122048-488394751)
- Pada halaman pemilihan volume (Open Image), volume D:/ (ewf1-104448-132049380, ntfs) dipilih untuk analisis lebih lanjut bersama opsi Case Gallery, Host Gallery, Host Manager, File Activity Time Lines, Image Integrity, dan Hash Databases.

### 4. Analisis Artefak File, Biner & Berkas Terenkripsi di Autopsy
Melalui File Browsing Mode dan tampilan konten/metadata pada Autopsy, teridentifikasi beberapa artefak penting:
- Artefak & Komponen Biner Terkait WannaCry: Pada tampilan direktori dan Downloads (D:/Users/Cybersecurity/Downloads), ditemukan @WanaDecryptor@.bmp (1,440,054 bytes), @WanaDecryptor@.exe (245,760 bytes), t.wnry (65,816 bytes), TaskData/, taskdl.exe (20,480 bytes), taskse.exe (20,480 bytes), u.wnry (245,760 bytes), serta WannaCrypt0r.exe (3,514,368 bytes, teridentifikasi sebagai PE32 executable for MS Windows 4.00 (GUI), Intel i386, 4 sections dengan header MZ dan pesan This program cannot be run in DOS mode.).
- Analisis Strings / Manifest Biner: Pada tampilan ASCII Strings biner PE32 executable for MS Windows 4.00 (GUI), Intel i386, 4 sections, teramati manifest XML (encoding="UTF-8" standalone="yes") dengan assemblyIdentity name="Hola", version="1.0.0.1", processorArchitecture="X86", dan ketergantungan Microsoft.Windows.Common-Controls (6.0.0.0).
- Tangkapan Layar & Berkas Gambar (D:/Users/Cybersecurity/Pictures/Screenshots): Terlihat berkas Screenshot (1).png (365,323 bytes), Screenshot (2).png (178,823 bytes), dan Screenshot (3).png (154,613 bytes, PNG image data, 1360 x 768, 8-bit/color RGBA, non-interlaced) yang memuat thumbnail tampilan ransom note / jendela Wana Decrypt0r 2.0.
- Artefak pada Volume F:/ & Berkas .WNCRY: Teramati berkas @Please_Read_Me@.txt (933 bytes), @WanaDecryptor@.exe (245,760 bytes), serta berkas terenkripsi .WNCRY (ABDUL_RAHMAN_TUASIKAL_CV.pdf.WNCRY berukuran 159,592 bytes dan Bug Report YesWeHack.pdf.WNCRY berukuran 1,784,376 bytes), selain entri dokumen pada mode pemulihan (Deleted File Recovery Mode).

### 5. Ekstraksi Sampel Biner Malware (WanaDecryptor.exe.bin)
- Dari image yang terhubung ke case (/var/lib/autopsy/Investigasi_WannaCry/PC_Korban_Windows/images/ewf1), sampel biner diekstraksi menggunakan sudo icat -o 104448 ... 109886-128-1 > ~/Documents/WanaDecryptor.exe.bin.
- Hasil ekstraksi terkonfirmasi di /home/kali/Documents/WanaDecryptor.exe.bin dengan ukuran 240K (240.0 KiB / 245,760 bytes).

---

## Struktur Direktori Portofolio

```text
WannaCry-Ransomware-Incident-Response-Forensic-DFIR/
├── README.md
└── screenshots/
    ├── 01-windows-wannacry-desktop.jpg
    ├── 02-windows-d-berkas-wncry.png
    ├── 03-windows-d-hasil-pentest-wncry.png
    ├── 04-ventoy-root-datakorban.png
    ├── 05-datakorban-e01-e48.png
    ├── 06-datakorban-e41-e86-info.png
    ├── 07-guymager-device-selection.jpg
    ├── 08-guymager-acquisition-config.jpg
    ├── 09-guymager-verifying-65.jpg
    ├── 10-guymager-finished-verified-ok.jpg
    ├── 11-autopsy-2-24-home.png
    ├── 12-autopsy-open-a-case-empty.png
    ├── 13-autopsy-create-new-case.png
    ├── 14-autopsy-case-created-add-host.png
    ├── 15-autopsy-add-new-host.png
    ├── 16-autopsy-host-created-add-image.png
    ├── 17-autopsy-add-new-image-path.png
    ├── 18-autopsy-image-details-partitions-1-2.png
    ├── 19-autopsy-partitions-2-4-and-mmls.png
    ├── 20-autopsy-volumes-added-evidence-locker.png
    ├── 21-autopsy-open-image-select-d.png
    ├── 22-autopsy-d-wanadecryptor-bmp-exe.png
    ├── 23-autopsy-downloads-wannacrypt0r-exe.png
    ├── 24-autopsy-screenshots-thumb-1.jpg
    ├── 25-autopsy-screenshots-thumb-2.jpg
    ├── 26-autopsy-screenshots-thumb-3.jpg
    ├── 27-autopsy-pe32-strings-manifest-hola.png
    ├── 28-autopsy-f-deleted-recovery-mode.png
    ├── 29-autopsy-f-please-read-me-and-wncry.png
    ├── 30-host-aut-and-icat-extraction.png
    ├── 31-documents-wanadecryptor-exe-bin.png
    ├── 32-evidence-step-32.png
    ├── 33-evidence-step-33.png
    ├── 34-evidence-step-34.png
    ├── 35-evidence-step-35.png
    ├── 36-evidence-step-36.png
    ├── 37-evidence-step-37.png
    ├── 38-evidence-step-38.png
    ├── 39-evidence-step-39.png
    └── 40-evidence-step-40.png

# Hasil uji Playwright OrbitDrop

21 Desember 2026 · Windows · Node.js 22.21.0 · Electron 34.5.8 · Playwright 1.66.1 · Chrome 159

**Prioritaskan pencegahan penimpaan file sebelum rilis.** Dua skenario mengubah data yang sudah ada tanpa persetujuan. Untuk sementara gunakan salinan di folder kosong, hindari konversi ke format asal, dan cek isi keluaran sebelum membuang salinan sumber.

## Hasil

| Pengujian | Lulus | Gagal |
| --- | ---: | ---: |
| Playwright bawaan proyek | 3 | 0 |
| Audit tambahan di Electron | 14 | 18 |
| Audit tambahan pada portal | 12 | 5 |
| Audit tambahan pada pratinjau aplikasi di browser tanpa Electron | 1 | 3 |
| **Total audit tambahan** | **27** | **26** |

Nomor kasus mengikuti urutan skenario pada `results.json`, mulai dari 1. Beberapa kegagalan berasal dari masalah yang sama. Tes bawaan dan audit tambahan memiliki sebagian cakupan yang sama. Ketiga build, `npm run typecheck`, dan `npm test` lulus pada pengujian terakhir. Rangkaian `npm test` mencakup 13 tes Vitest serta 13 pemeriksaan di tiga skrip Node.

[Hasil per skenario dan log browser](../.vite/playwright/audit-8NWFy6/results.json) · [Skrip pengujian](../tests/playwright-audit.cjs)

## Risiko kehilangan atau perubahan data

| Kasus | Langkah dan bukti | Perbaikan yang disarankan |
| --- | --- | --- |
| 18 | Pilih `original.md` berisi `Teks awal` lalu pilih MD. Aplikasi menambah judul `# original` ke [file sumber](../.vite/playwright/audit-8NWFy6/original.md). | Singkirkan format asal dari opsi yang berisiko. Cegah penulisan saat tujuan sama dengan sumber di [electron/main.ts](../electron/main.ts#L705). |
| 19 | Buat `old.txt` dan `old.html` berisi data berbeda. Konversi TXT ke HTML mengganti isi [old.html](../.vite/playwright/audit-8NWFy6/old.html) tanpa konfirmasi. | Pilih nama unik jika tujuan sudah ada. Terapkan aturan ini juga untuk hasil edit dan dekripsi di [outPath](../electron/main.ts#L186). |
| 8–9 | Baris `"Sari, Dina",Solo` kehilangan `Solo` setelah [CSV](../.vite/playwright/audit-8NWFy6/people.csv) menjadi [JSON](../.vite/playwright/audit-8NWFy6/people.json). Arah sebaliknya menghasilkan [tiga nilai untuk dua kolom](../.vite/playwright/audit-8NWFy6/city.csv). | Gunakan pembaca dan penulis CSV yang menangani tanda kutip, koma serta baris baru. Periksa [pemrosesan CSV](../electron/main.ts#L898). |
| 11 | JSON ke PDF melaporkan selesai. [File PDF](../.vite/playwright/audit-8NWFy6/city.pdf) identik byte demi byte dengan [JSON sumber](../.vite/playwright/audit-8NWFy6/city.json). | Buat PDF yang dapat dibuka atau kembalikan kegagalan. Hapus [penyalinan dengan ekstensi baru](../electron/main.ts#L1056) untuk format yang belum didukung. |
| 15–16 | [PDF dua halaman](../.vite/playwright/audit-8NWFy6/pages.pdf) berwarna merah dan biru berisi teks `OrbitDrop 1256`. [TXT](../.vite/playwright/audit-8NWFy6/pages.txt) hanya memuat `[OrbitDrop: Dokumen pages]`. [PNG](../.vite/playwright/audit-8NWFy6/pages.png) hanya satu gambar berlatar putih. | Gunakan ekstraksi teks yang mendukung dokumen ini serta perender PDF per halaman. Periksa [ekstraktor teks](../electron/docConverter.ts#L353) dan [ekspor gambar](../electron/main.ts#L789). |

## Kegagalan fungsi dan antarmuka desktop

| Kasus | Hasil pengujian | Lokasi yang perlu diperiksa |
| --- | --- | --- |
| 12–13 | Buka kembali XLSX buatan aplikasi. Ekspor ke PDF dan JSON gagal dengan `XLSX.readFile is not a function`. | [Pembacaan spreadsheet](../electron/main.ts#L1021). Uji pembacaan buffer dengan `XLSX.read` pada proses Electron. |
| 27–29 | Crop, Redact dan Annotate pada JPG membuat file .jpg berisi PNG. Crop 1:1 menghasilkan 216 × 216 piksel dan area sensor menjadi hitam. | [Crop](../src/components/Modals/CropModal.tsx#L187), [Redact](../src/components/Modals/RedactModal.tsx#L138), [Annotate](../src/components/Modals/AnnotateModal.tsx#L232). Samakan ekstensi dengan format hasil canvas. |
| 24–25 | Setelah memilih TXT, perintah Compress dan Hapus EXIF menghasilkan `Input file contains unsupported image format`. | [Daftar aksi](../src/utils/formatRouter.ts#L87). Tampilkan aksi yang didukung oleh jenis berkas. |
| 31 | Saat OrbitDrop sudah terbuka, simulasi membuka .locked lewat peristiwa `second-instance` hanya menampilkan [menu format](../.vite/playwright/audit-8NWFy6/failure-31.png). Pilih File membuka dialog dekripsi dengan benar. | [Penanganan berkas masuk](../src/App.tsx#L101). Gunakan jalur `handleFileLoaded` juga untuk peristiwa Electron. |
| 1, 4 | Batal pada pemilih native memicu pemilih HTML. Satu konversi memanggil `showItemInFolder` dua kali untuk jalur yang sama. | [Pemilih berkas](../src/App.tsx#L48), [fungsi done](../electron/main.ts#L205) dan [respons konversi](../src/App.tsx#L253). |
| 32 | Esc saat menu format aktif menyembunyikan jendela. Keterangan Ganti File menyebut Esc untuk kembali ke area pemilihan. | Selaraskan pintasan di [App](../src/App.tsx#L118) dan [RadialMenu](../src/components/RadialMenu/RadialMenu.tsx#L77). |

## Portal dan pratinjau browser

- **Unduhan diblokir.** Dengan `acceptDownloads: false`, portal tetap menampilkan [DOWNLOAD BERHASIL](../.vite/playwright/audit-8NWFy6/failure-35.png). [Tombol unduh](../web-portal/src/pages/LandingPage.tsx#L149) langsung membuka dialog. Gunakan pesan yang meminta pengguna memeriksa status unduhan di browser.
- **Panduan pada 320 × 568.** Pada [tampilan panduan](../.vite/playwright/audit-8NWFy6/failure-49.png), ikon X berada 84 piksel di atas layar dan tombol bawah berakhir di posisi 649 piksel. Esc tidak menutup panduan. Batasi tinggi [dialog](../web-portal/src/components/SecurityGuideModal.tsx#L14), aktifkan gulir vertikal dan sediakan penutupan lewat Esc.
- **Navigasi.** Dalam audit terakhir, [320 piksel](../.vite/playwright/audit-8NWFy6/home-320.png) memerlukan gulir horizontal di dalam menu sejauh 56–57 piksel. Pada [375 piksel](../.vite/playwright/audit-8NWFy6/home-375.png), selisih hanya 1–2 piksel dan teks masih terbaca. Pada [640 piksel](../.vite/playwright/audit-8NWFy6/home-640.png), menu melewati batas bawah header sekitar 26 piksel. Lebar 390, 768 dan 1366 lolos pada putaran ini. Pengukuran terpisah di 390 piksel sempat menunjukkan selisih 36 piksel. Hasil dapat berubah mengikuti font yang dirender. Ketiga pengujian navigasi yang gagal memakai batas ketat tanpa gulir di dalam menu. Pertimbangkan penyesuaian [tinggi header dan tab](../web-portal/src/components/Navbar.tsx#L31).
- **Pratinjau aplikasi tanpa Electron.** WebP berhasil. Saat memilih TIFF atau DOCX untuk PNG, isi file tetap PNG. Ekspor CSV ke JSON mengunduh teks CSV. Batasi opsi sesuai kemampuan [konversi browser](../src/services/conversionService.ts#L89).
- **Peringatan.** Playwright tidak menangkap exception JavaScript pada halaman selama audit terakhir. Konsol mencatat peringatan berulang terkait [THREE.Clock](../web-portal/src/components/ThreeOrbitBackground.tsx#L134). Vite juga memperingatkan ukuran bundel JavaScript portal 897,75 kB setelah minifikasi.

## Alur yang berhasil

- PNG ke WebP, JPG ke PDF, CSV sederhana ke XLSX dan PDF, TXT ke DOCX, WAV ke FLAC, MP4 ke GIF, serta ZIP dan ekstraksi dengan isi identik.
- Drag and drop melalui peristiwa DOM, pergantian menu dengan Tab, kompresi JPG, pembersihan EXIF JPG, Add BG 1:1 dan penolakan gambar rusak.
- Verifikasi SHA-256 di portal terhadap nilai dari Node.js, perbandingan cocok dan berbeda, penolakan kata sandi salah, enkripsi desktop serta dekripsi di desktop dan portal. Isi kedua hasil dekripsi sama persis dengan file awal.
- Unduhan installer Windows lokal memiliki nama dan ukuran yang diharapkan, 93.249.657 byte. Installer tidak dijalankan.

## Cara mengulang

Jalankan dari root proyek dengan dependensi desktop dan portal terpasang. Skrip menggunakan Chrome lokal di Windows dan membuka Electron dengan profil terpisah.

~~~powershell
npm.cmd run build:electron
npm.cmd run build
npm.cmd run build:portal
npm.cmd run typecheck
npm.cmd test
npm.cmd run test:e2e
node tests/playwright-audit.cjs
~~~

Setiap audit membuat folder baru di `.vite/playwright/` untuk file contoh, hasil, screenshot, dan `results.json`. Skrip mengembalikan kode keluar 1 jika ada skenario gagal. Tautan bukti di atas mengarah ke hasil lokal pada mesin pengujian. Git mengabaikan folder `.vite`.

Portal diuji dengan pemuatan font normal. Tes konversi di Electron dan pratinjau tanpa Electron memakai font lokal. Pengujian memakai build lokal dari ruang kerja `full-suite` yang berubah selama sesi. Build diulang setelah perubahan aplikasi. Pemilih berkas native dan pembukaan File Explorer disimulasikan supaya tes tidak menyentuh berkas pengguna. Konversi dijalankan oleh mesin Electron yang sebenarnya. Cakupan tidak mencakup instalasi, pemicu global sistem operasi, rilis dari GitHub, macOS, atau perangkat seluler fisik.

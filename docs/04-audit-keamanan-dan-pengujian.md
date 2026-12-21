# Audit Keamanan, Anti-Slop & Hasil Pengujian

Dokumen ini mencatat daftar kontrol keamanan, perbaikan kualitas kode/UI, serta hasil pengujian nyata yang dijalankan setelah perubahan terakhir.

---

## 1. Matriks Kontrol Keamanan (20-Poin Checklist Alignment)

| Area Ancaman | Risiko Awal | Mitigasi yang Diterapkan | File Terkait |
|---|---|---|---|
| **Input Validation & Type Safety** | Payload IPC dari renderer dipercaya langsung tanpa validasi skema. | Validasi ketat menggunakan **Zod** (`ConvertFileSchema`, `SaveBase64Schema`, `CompressImageSchema`, `FilePathSchema`). | `electron/ipcValidation.ts`, `electron/main.ts` |
| **OOM / Denial of Service via File Besar** | `fs.readFile` pada file besar (mis. video gigabyte) bisa menyebabkan proses Electron kehabisan memori. | Batas `150 MB` (`MAX_IPC_FILE_BYTES`) diverifikasi lewat `fs.stat` sebelum membaca ke memori; portal browser juga membatasi `MAX_SAFE_FILE_SIZE_BYTES = 150 MB`. | `electron/main.ts`, `src/utils/cryptoHelpers.ts`, `web-portal/src/utils/cryptoHelpers.ts` |
| **XSS & HTML Injection** | Konversi XLSX ke HTML menyisipkan `path.basename` mentah ke `<title>` dan `<h2>`; belum ada CSP. | Sanitasi dengan `escapeHtml()`, pembatasan navigasi `will-navigate` & `setWindowOpenHandler`, serta header/meta `Content-Security-Policy`. | `electron/main.ts`, `electron/ipcValidation.ts`, `index.html`, `web-portal/index.html`, `web-portal/nginx.conf` |
| **Arbitrary Extension / File Write** | `save-base64-image` menerima parameter `ext` dan `suffix` bebas. | Allowlist karakter ekstensi (`^[a-z0-9]{1,12}$`), blokir ekstensi eksekusi (`exe`, `bat`, `ps1`, `js`, `msi`, `dll`, dll.), dan `sanitizeSuffix`. | `electron/ipcValidation.ts` |
| **Path Traversal & Zip-Slip** | Nama file terenkripsi atau entri arsip berpotensi mengandung `../` atau null byte. | `sanitizeFileName` (teruji unit test) dan helper `isSafeArchiveEntryPath`. | `src/utils/cryptoHelpers.ts`, `web-portal/src/utils/cryptoHelpers.ts`, `electron/ipcValidation.ts` |
| **Process Hang / Zombie FD** | Proses eksternal `ffmpeg` dan `tar` berjalan tanpa batas waktu. | Timeout `120 detik` (FFmpeg) dan `60 detik` (Archive) dengan `SIGKILL` dan pembersihan timer. | `electron/main.ts` |
| **Error & Secret Leakage** | Error mentah memuat path lokal; log belum menyensor field sensitif. | `sanitizeErrorForClient` menghapus path/stack trace dari respon IPC; `logEvent` menyensor `password`, `token`, `fileBase64`, `base64Data`. | `electron/ipcValidation.ts`, `electron/logger.ts` |
| **Header / Parameter Tampering (`ORBT v1`)** | Penyerang dapat memodifikasi jumlah iterasi PBKDF2 di header `.locked`. | Seluruh header 37 byte diikat sebagai **AAD** pada AES-256-GCM sehingga perubahan 1 bit pun langsung ditolak. | `src/utils/cryptoHelpers.ts`, `web-portal/src/utils/cryptoHelpers.ts` |

---

## 2. Audit Anti-Slop & Kelengkapan Produk

1. **Fitur Nyata, Bukan Mockup Kosong**:
   - `/verify` kini menjalankan hashing SHA-256, IPFS CIDv0, EAS Attestation Hash, dan pembandingan integritas secara nyata di browser.
   - `/unlock` kini mendekripsi berkas `.locked` (`ORBT v1`) secara nyata di browser dan mengunduh berkas asli yang telah dipulihkan.
2. **Kejujuran Klaim & Copywriting**:
   - Menghapus tanda em dash (`—`) dari copywriting UI (`index.html`, `web-portal/index.html`, `LandingPage.tsx`).
   - Mengganti klaim angka kecepatan tanpa bukti terukur (`< 0.2 Detik`) menjadi deskripsi faktual (`Native CPU`, `100% Lokal CPU`), sedangkan durasi proses pada alat `/verify` dan `/unlock` diukur secara langsung lewat `performance.now()`.
3. **Aksesibilitas & Mobile Layout**:
   - Dropzone di `/verify` dan `/unlock` mendukung navigasi keyboard (`tabIndex`, `Enter`/`Space`), `role="button"`, serta `role="alert"` untuk error state.
   - Navbar dan HUD simulator di `web-portal` diperbaiki agar bebas horizontal overflow pada viewport mobile `375x812`.

---

## 3. Hasil Pengujian Terverifikasi

Seluruh pengujian di bawah ini dijalankan langsung terhadap kode terbaru:

| Suite Pengujian | Perintah | Cakupan & Hasil |
|---|---|---|
| **TypeScript Typecheck** | `npm run typecheck` | Lulus pada 3 proyek (`src`, `electron`, dan `web-portal`). |
| **Vitest (Real Source Modules)** | `npm run test:unit` | **20/20 lulus**: kompatibilitas `ORBT v1` silang antara `src/` dan `web-portal/`, SHA-256/CIDv0/EAS + `.orbitproof.json`, format router, Zod IPC, `validateMagicBytes`, `inspectZipBufferEntriesSafe`, `TokenBucketRateLimiter`, `TtlLruCache`, `AsyncJobQueue` (concurrency + idempotency), `retryWithBackoff`, redaksi log JSON, dan `docConverter`. |
| **Security & Repo Hygiene Audit** | `npm run security:audit` | **52 file sumber dipindai, 0 temuan**: cek `.git/hooks`, perlindungan `.env`, pola rahasia, dan pola `eval`/`exec`. |
| **CLI Smoke Check** | `node scripts/cli.mjs health --json` & `hash` | Status `"ready"`, `sharpReady: true`, `xlsxReady: true`, dan output `orbitdrop-proof/v1` deterministik. |
| **Cryptographic Compatibility** | `npm run test:crypto` | **5/5 lulus**: roundtrip OWASP 600k, penolakan sandi salah, anti-tampering AAD, path traversal, dan kerahasiaan nama file. |
| **Conversion Engines** | `npm run test:engines` | **4/4 lulus**: Sharp (SVG -> PNG/WEBP/AVIF/TIFF/BMP), DocConverter (DOCX/HTML/EPUB/PDF), SheetJS (JSON <-> XLSX/CSV), dan ZipArchive. |
| **Unit Helpers & Web3** | `npm run test:helpers` | **4/4 lulus**: 38 pemetaan ekstensi, boundary `formatFileSize`, IPFS CIDv0, dan EAS hash. |
| **Playwright E2E (Web Portal)** | `npm run test:e2e` | **3/3 lulus** di Chrome headless: zero console errors & nol horizontal overflow di `375x812` (`/`), verifikasi SHA-256 + CIDv0 + cocok/tidak cocok (`/verify`), dan penolakan sandi salah serta dekripsi + unduh byte-identik file `.locked` (`/unlock`). |

# Arsitektur Sistem & System Design (`OrbitDrop`)

Dokumen ini menjelaskan desain arsitektur sistem OrbitDrop, batas kepercayaan antar-proses (*trust boundaries*), spesifikasi kontainer kriptografi `ORBT v1`, serta kontrol reliabilitas dan biaya operasional.

---

## 1. Diagram Arsitektur Menyeluruh

```mermaid
flowchart TD
    User["Pengguna Desktop / Browser"] -->|"Drag & Drop / Ctrl+Drag / Alt+Space"| UI["Desktop Renderer (React + Vite, Sandboxed)"]
    User -->|"Upload Lokal ke Web Portal"| Portal["Companion Web Portal (React + Three.js + GSAP)"]

    UI -->|"contextBridge API (window.electronAPI)"| Preload["Electron Preload (preload.cjs)"]
    Preload -->|"IPC Channels + Unsubscribe Hook"| Validation["Zod Schema & Path/Size Guard (ipcValidation.ts)"]

    Validation -->|"Valid Payload <= 150 MB"| Main["Electron Main Process"]
    Validation -->|"Invalid Input"| ErrorSanitizer["Error Sanitizer + JSON Logger (logger.ts)"]

    Main -->|"Gambar: Sharp (libvips)"| LocalOut["Output File Lokal di Folder Asal"]
    Main -->|"Dokumen: pdf-lib, mammoth, docx/epub"| LocalOut
    Main -->|"Spreadsheet: SheetJS (xlsx)"| LocalOut
    Main -->|"Media: ffmpeg-static (Timeout 120s)"| LocalOut
    Main -->|"Arsip: archiver & tar (Timeout 60s)"| LocalOut

    UI -->|"WebCrypto SubtleCrypto (100% RAM)"| CryptoDesktop["SHA-256 / IPFS CIDv0 / AES-256-GCM (.locked)"]
    Portal -->|"WebCrypto SubtleCrypto (100% RAM)"| CryptoWeb["/verify (SHA-256, CIDv0, EAS) & /unlock (.locked)"]

    Portal -->|"Container Build / Static Hosting"| Edge["Nginx Reverse Proxy (/healthz + CSP) / Vercel"]
```

---

## 2. Batas Keamanan & Komunikasi IPC (Electron)

Aplikasi desktop memisahkan antarmuka (*Renderer*) dari akses sistem berkas (*Main Process*) melalui 4 lapis kontrol:

1. **Isolasi Renderer (`electron/main.ts`)**:
   - `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, `webSecurity: true`, `allowRunningInsecureContent: false`.
   - `setWindowOpenHandler` menolak pembukaan jendela eksternal baru dan `will-navigate` membatasi navigasi hanya ke origin lokal yang sah.
   - `index.html` menyertakan kebijakan `Content-Security-Policy` (`object-src 'none'`, `base-uri 'self'`).
2. **Preload Terbatas (`electron/preload.ts`)**:
   - Hanya mengekspose method IPC spesifik lewat `contextBridge.exposeInMainWorld('electronAPI', ...)`.
   - Event listener `onFileDropTrigger` mengembalikan fungsi *cleanup* (`ipcRenderer.removeListener`) untuk mencegah kebocoran listener saat komponen di-unmount.
3. **Validasi Runtime dengan Zod (`electron/ipcValidation.ts`)**:
   - `ConvertFileSchema`: membatasi target konversi ke daftar `ALLOWED_OUTPUT_FORMATS` dan ukuran payload maksimal `150 MB`.
   - `SaveBase64Schema`: memvalidasi ekstensi keluaran (`^[a-z0-9]{1,12}$`) serta memblokir ekstensi eksekusi berbahaya (`.exe`, `.bat`, `.ps1`, `.js`, `.msi`, `.dll`, dll.).
   - `CompressImageSchema`: membatasi parameter `quality` di rentang `10..100`.
   - `assertSafeRegularFile`: memeriksa tipe file reguler dan ukuran `<= 150 MB` sebelum membaca file ke memori.
4. **Observability & Sanitasi Error (`electron/logger.ts`)**:
   - Setiap panggilan IPC dibungkus `correlationId` dan diukur `durationMs`-nya dalam format JSON terstruktur.
   - Field sensitif (`password`, `token`, `fileBase64`, `base64Data`, `dataUrl`) otomatis disensor (`[REDACTED]`).
   - Pesan error yang dikembalikan ke renderer disaring lewat `sanitizeErrorForClient` agar path absolut sistem operasi atau stack trace tidak bocor.

---

## 3. Spesifikasi Kontainer Kriptografi `ORBT v1`

Digunakan secara konsisten oleh modul Desktop (`src/utils/cryptoHelpers.ts`) maupun Web Portal (`web-portal/src/utils/cryptoHelpers.ts`):

- **Algoritma Enkripsi**: AES-256-GCM (128-bit authentication tag).
- **Key Derivation Function (KDF)**: PBKDF2-HMAC-SHA256 dengan **600.000 iterasi** (standar OWASP).
- **Struktur Paket Biner**:
  - **Header 37 Byte (digunakan sebagai AAD / Additional Authenticated Data)**:
    - `4 byte`: Magic bytes `ORBT` (`0x4f 0x52 0x42 0x54`)
    - `1 byte`: Versi protokol (`0x01`)
    - `4 byte`: Jumlah iterasi KDF (`Uint32BE`, default `600000`, dibatasi `10.000 .. 5.000.000`)
    - `16 byte`: Random cryptographic salt
    - `12 byte`: Random GCM Initialization Vector (IV)
  - **Payload Terenkripsi**:
    - `2 byte`: Panjang nama file asli (`Uint16BE`)
    - `N byte`: Nama file asli dalam UTF-8 (disembunyikan di dalam ciphertext agar metadata nama berkas tidak terlihat di header)
    - `M byte`: Konten berkas asli
- **Pertahanan Ekstraksi Nama File**: Saat dekripsi, nama file hasil dekripsi melewati `sanitizeFileName` untuk memblokir *path traversal* (`../`, `..\`), null bytes (`\0`), dan karakter kontrol.

---

## 4. Kontrol Reliabilitas, Resource & Deployment Rp 0

- **Rate Limiting & Anti-Spam (`electron/rateLimiter.ts` & `web-portal/nginx.conf`)**: `TokenBucketRateLimiter` membatasi lonjakan panggilan IPC (`20/10s` untuk `convert-file`, `60/10s` untuk channel umum) dan Nginx membatasi request web via `limit_req_zone` (`10r/s` per IP dengan burst 20).
- **Bounded Async Queue & Idempotency (`electron/jobQueue.ts`)**: `AsyncJobQueue` membatasi konkurensi pemrosesan berat (`maxConcurrency = 2`, `maxQueueSize = 32`), menggabungkan permintaan identik yang sedang berjalan lewat `idempotencyKey`, dan menerapkan `retryWithBackoff` (exponential backoff + jitter) untuk error I/O transien (`EBUSY`, `EPERM`, `EAGAIN`).
- **Stale-Free LRU TTL Cache (`electron/ttlCache.ts`)**: Cache metadata memakai key `${filePath}:${mtimeMs}:${size}` dengan batas 128 entri dan TTL 60 detik sehingga perubahan file otomatis menginvalidasi cache dan memori tidak bocor.
- **Scan Magic-Bytes & Zip-Slip (`electron/ipcValidation.ts`)**: Memblokir executable tersamarkan (`MZ`, `ELF`, `Mach-O`, `#!`) lewat `validateMagicBytes` dan memindai Central Directory ZIP (`PK\x01\x02`) lewat `inspectZipBufferEntriesSafe` sebelum ekstraksi.
- **Timeout Proses Anak**: `runFfmpeg` dibatasi `120 detik` (`FFMPEG_TIMEOUT_MS`) dan `extractZipArchive` dibatasi `60 detik` (`ARCHIVE_TIMEOUT_MS`) dengan terminasi `SIGKILL` jika macet agar tidak meninggalkan proses zombie atau menghabiskan file descriptor.
- **Manajemen Memori Browser & ErrorBoundary**: `useFilePreview` dan `triggerBrowserDownload` melakukan `URL.revokeObjectURL`, `onFileDropTrigger` mengembalikan fungsi *unsubscribe*, dan `ErrorBoundary` menangkap error render tanpa mengekspos detail internal.
- **Health Check & Diagnostics**: Desktop IPC menyediakan `health-check` dan `get-diagnostics` (status queue, cache, rate limiter, RSS memory, uptime); Nginx menyediakan `GET /healthz`.
- **Biaya Operasional Rp 0**: Komputasi berjalan 100% di sisi pengguna, distribusi biner desktop melalui GitHub Releases, dan portal web berjalan sebagai aplikasi statis SPA di Vercel / Cloudflare Pages atau container Nginx ringan.

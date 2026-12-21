# Security Policy

## Prinsip Keamanan OrbitDrop

OrbitDrop dirancang dengan prinsip **Zero-Server / Zero-Knowledge**:
- Tidak ada berkas pengguna atau kata sandi yang dikirimkan ke server mana pun.
- Seluruh proses konversi desktop dan utilitas kriptografi web portal dijalankan di memori lokal perangkat pengguna.

## Kontrol Keamanan Utama

1. **Kriptografi Terotentikasi (`ORBT v1`)**:
   - Enkripsi: **AES-256-GCM** dengan header 37-byte terikat sebagai Additional Authenticated Data (**AAD**).
   - Derivasi Kunci: **PBKDF2-HMAC-SHA256** dengan **600.000 iterasi** (standar OWASP).
   - Nama berkas asli dienkripsi di dalam payload dan disanitasi via `sanitizeFileName` saat dekripsi untuk mencegah *path traversal*.
2. **Hardening Electron (`electron/main.ts`, `electron/ipcValidation.ts`)**:
   - `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, `webSecurity: true`.
   - Pembatasan navigasi (`will-navigate`) dan pemblokiran pembukaan jendela eksternal (`setWindowOpenHandler`).
   - Validasi skema runtime **Zod** di setiap channel IPC utama, allowlist format/ekstensi keluaran, serta batas ukuran berkas `150 MB` sebelum pembacaan memori.
   - Sanitasi pesan error (`sanitizeErrorForClient`) dan redaksi log terstruktur (`electron/logger.ts`) agar path sistem dan rahasia tidak bocor.
   - Content-Security-Policy (CSP) pada aplikasi desktop, web portal, dan konfigurasi Nginx (`web-portal/nginx.conf`).

## Melaporkan Kerentanan

Jika Anda menemukan celah keamanan, harap laporkan secara privat kepada maintainer melalui tab **Security Advisories** pada repositori GitHub `ythStevin0/Converter_File` sebelum mempublikasikannya secara terbuka.

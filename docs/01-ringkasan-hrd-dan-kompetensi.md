# Ringkasan Eksekutif untuk HRD & Engineering Manager

Dokumen ini merangkum nilai teknis, cakupan fundamental rekayasa perangkat lunak, dan bukti implementasi nyata pada proyek **OrbitDrop** agar dapat dievaluasi dengan cepat oleh HRD, Tech Recruiter, maupun Senior Engineer lintas sektor.

---

## 1. Mengapa Proyek Ini Relevan untuk Industri?

**OrbitDrop** bukan sekadar demo antarmuka (*UI mockup*), melainkan sistem utilitas desktop lintas-platform (**Electron + React + TypeScript**) dan portal web pendamping (**Vite + React + Three.js + GSAP + Nginx/Docker**) yang dirancang dengan prinsip:

- **Zero-Server Cost & Privacy-First**: Seluruh konversi dokumen/media dan operasi kriptografi dijalankan 100% lokal di CPU perangkat pengguna (tanpa biaya server dan tanpa mengunggah berkas sensitif ke cloud).
- **Defense-in-Depth**: Menerapkan validasi skema runtime (**Zod**), isolasi proses Electron (**`sandbox: true`**, `contextIsolation`, navigation guard, CSP), batas ukuran payload anti-OOM (`150 MB`), sanitasi XSS/Path-Traversal/Zip-Slip, dan kriptografi terotentikasi **AES-256-GCM + PBKDF2-HMAC-SHA256 (600.000 iterasi OWASP)**.
- **Production Discipline**: Dilengkapi structured JSON logging dengan redaksi rahasia otomatis, health check (`health-check` IPC & `/healthz` HTTP), pengujian otomatis berlapis (**Vitest** pada modul asli, kompatibilitas kriptografi, engine konversi, serta **Playwright E2E**), serta **CI/CD GitHub Actions** dan **Docker + Nginx**.

---

## 2. Pemetaan Kompetensi Lintas Sektor

| Sektor / Role | Konsep Fundamental yang Diterapkan | Bukti Implementasi Nyata di Repo |
|---|---|---|
| **Frontend & UI/UX Engineering** | Arsitektur komponen modular, SVG polar geometry, state management bersih, aksesibilitas keyboard (`Tab`, `Enter`, `Escape`), responsivitas mobile tanpa horizontal overflow, pencegahan memory leak Blob URL, serta aturan **Anti-Slop** (`DESIGN.md`). | `src/components/RadialMenu/`, `web-portal/src/pages/VerifyPage.tsx`, `web-portal/src/pages/UnlockPage.tsx`, `src/utils/fileHelpers.ts`, `DESIGN.md` |
| **Desktop & Systems Engineering** | Manajemen proses native (`sharp`, `ffmpeg-static`, `pdf-lib`, `xlsx`, `mammoth`, `archiver`), IPC bridge yang aman, batas timeout proses anak (`120s` FFmpeg, `60s` arsip), pencegahan listener leak, serta **Agent-Native CLI** (`orbitdrop hash/encrypt/unlock/convert/health`). | `electron/main.ts`, `electron/preload.ts`, `electron/docConverter.ts`, `scripts/cli.mjs` |
| **Application Security (AppSec)** | Validasi input berbasis skema (**Zod**), scan **magic-bytes** anti-executable tersamarkan (`MZ`/`ELF`/`Mach-O`/`#!`), inspeksi Central Directory **Zip-Slip** sebelum ekstraksi, batas payload `150 MB` sebelum baca disk, proteksi XSS (`escapeHtml` + CSP), `sandbox: true` + `devTools` terkunci di produksi, `ErrorBoundary`, dan audit secret/hygiene otomatis. | `electron/ipcValidation.ts`, `electron/logger.ts`, `scripts/security-audit.mjs`, `src/components/ErrorBoundary.tsx`, `web-portal/nginx.conf` |
| **Cryptography & Web3 Integrity** | Enkripsi AEAD **AES-256-GCM** dengan header **AAD** terotentikasi (`ORBT v1`), derivasi kunci **PBKDF2 600k**, kerahasiaan nama berkas di payload, **SHA-256**, **IPFS CIDv0** (`Qm...`), **EAS Attestation Digest** (`0x...`), serta manifes bukti terverifikasi `.orbitproof.json` + template query **SubQuery GraphQL**. | `src/utils/cryptoHelpers.ts`, `web-portal/src/utils/cryptoHelpers.ts`, `web-portal/src/pages/VerifyPage.tsx` |
| **Backend & Reliability Principles** | Token Bucket Rate Limiter (IPC + Nginx `limit_req`), Bounded LRU TTL Cache (berbasis `mtimeMs:size`), Bounded FIFO Async Job Queue + Idempotency Key deduplication, Retry Exponential Backoff + Jitter, Structured JSON logging + `correlationId`, serta liveness/readiness (`health-check`, `get-diagnostics`, `/healthz`). | `electron/rateLimiter.ts`, `electron/ttlCache.ts`, `electron/jobQueue.ts`, `electron/logger.ts`, `web-portal/nginx.conf` |
| **QA & Test Automation** | Pengujian unit/integrasi langsung terhadap modul TypeScript asli (**Vitest**), roundtrip kriptografi lintas modul, validasi output biner konversi (`%PDF`, `PK` ZIP/DOCX/EPUB/XLSX, `RIFF` WEBP), dan pengujian browser nyata (**Playwright E2E** termasuk mobile `375px` & file download). | `tests/unit/real-modules.test.ts`, `tests/e2e/web-portal.spec.ts`, `tests/crypto-compatibility.test.mjs`, `tests/conversion-engines.test.mjs` |
| **DevOps & Deployment** | Pipeline CI multi-OS (`ubuntu-latest`, `windows-latest`) mencakup security pattern scan, typecheck 3 workspace, unit test, build, dan E2E; containerization multi-stage **Docker + Nginx**; auto-release installer `.exe` / `.dmg`. | `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `web-portal/Dockerfile`, `docker-compose.yml` |

---

## 3. Panduan Evaluasi Cepat (3 Menit)

1. **Cek Arsitektur & Fondasi**: Baca [03-arsitektur-dan-system-design.md](./03-arsitektur-dan-system-design.md).
2. **Cek Penyesuaian Obsidian (`fundamental/` & `Konsep Dasar/`)**: Baca [02-matriks-penyesuaian-obsidian.md](./02-matriks-penyesuaian-obsidian.md).
3. **Verifikasi Lokal Sekali Jalan**:
   ```bash
   npm run typecheck
   npm test
   npm run build:portal
   npm run test:e2e
   ```
4. **Cek Keamanan & Hasil Pengujian**: Baca [04-audit-keamanan-dan-pengujian.md](./04-audit-keamanan-dan-pengujian.md).

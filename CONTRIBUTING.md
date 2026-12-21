# Panduan Kontribusi & Standar Rekayasa

Terima kasih telah meninjau atau berkontribusi pada **OrbitDrop**. Proyek ini mengikuti standar rekayasa yang berfokus pada keamanan, reliabilitas, pengujian nyata, dan kejelasan UI.

---

## 1. Setup Pengembangan Lokal

```bash
# 1. Install dependensi root (Desktop + Electron + Tests)
npm install

# 2. Install dependensi Web Portal
npm --prefix web-portal install

# 3. Jalankan mode pengembangan Desktop (Vite + Electron)
npm run dev:electron

# 4. Jalankan mode pengembangan Web Portal
npm run dev:portal
```

---

## 2. Verifikasi Kualitas Sebelum Commit / Pull Request

Pastikan seluruh pemeriksaan berikut lulus sebelum mengajukan perubahan:

```bash
# TypeScript typecheck (src, electron, web-portal)
npm run typecheck

# Build desktop, electron preload, dan web-portal
npm run build
npm run build:electron
npm run build:portal

# Jalankan seluruh unit test, test kriptografi, dan engine konversi
npm test

# Jalankan E2E test Playwright untuk Web Portal
npm run test:e2e
```

---

## 3. Menjalankan Web Portal via Docker (Opsional)

```bash
docker compose up --build -d
# Cek readiness probe: http://localhost:8080/healthz
```

---

## 4. Aturan Kualitas Kode & UI

- **Validasi Input Eksternal**: Setiap channel IPC baru wajib memiliki skema **Zod** di `electron/ipcValidation.ts` dan menggunakan wrapper `handle()` dengan logging terstruktur.
- **Resource & Timeout Discipline**: Proses child eksternal wajib memiliki timeout eksplisit; Blob URL dan event listener di React wajib dibersihkan pada cleanup `useEffect`.
- **Anti-Slop UI & Copywriting** (lihat [DESIGN.md](./DESIGN.md)):
  - Jangan gunakan klaim angka marketing fiktif atau komponen interaktif tanpa logika nyata.
  - Jangan gunakan karakter em dash pada teks UI.
  - Pastikan kontras warna memenuhi WCAG AA dan tata letak bebas horizontal overflow di viewport mobile (`375px`).

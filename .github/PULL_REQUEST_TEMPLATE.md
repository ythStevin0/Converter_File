## Ringkasan Perubahan

Jelaskan perubahan teknis yang dilakukan dan masalah yang diselesaikan.

## Checklist Kualitas & Keamanan

- [ ] `npm run typecheck` lulus pada `src`, `electron`, dan `web-portal`
- [ ] `npm run security:audit` lulus tanpa temuan
- [ ] `npm test` (Vitest + Crypto + Engines + Helpers) lulus 100%
- [ ] `npm run test:e2e` lulus untuk perubahan Web Portal
- [ ] Tidak ada rahasia/API key yang di-commit dan input IPC divalidasi dengan Zod

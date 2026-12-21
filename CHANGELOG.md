# Changelog

All notable changes to **OrbitDrop** are documented in this file.

## [1.1.0] - 2026-12-21
### Added
- **Security & Validation**: Runtime Zod IPC schemas (`electron/ipcValidation.ts`), magic-byte executable scanner (`MZ`, `ELF`, `Mach-O`, shebang), pure-Node ZIP Central Directory Zip-Slip guard (`inspectZipBufferEntriesSafe`), HTML output escaping (`escapeHtml`), Electron `sandbox: true`, permission denial, navigation locks, and CSP headers.
- **Backend & Reliability Primitives**: Structured JSON logger with sensitive-key redaction (`electron/logger.ts`), Token Bucket IPC & Nginx rate limiters (`electron/rateLimiter.ts`, `web-portal/nginx.conf`), bounded LRU TTL metadata cache (`electron/ttlCache.ts`), bounded FIFO async job queue with idempotency deduplication & backoff retry (`electron/jobQueue.ts`), plus `health-check` and `get-diagnostics` IPC endpoints.
- **Web3 Proof & Agent-Native CLI**: `ORBT` proof manifest export/verification (`.orbitproof.json`) with SubQuery GraphQL query template and `EAS STAMP` action in Desktop & Web Portal; CLI tool (`scripts/cli.mjs`) and repo security audit (`scripts/security-audit.mjs`).
- **Real Web Portal Tools**: Working zero-upload browser SHA-256 + IPFS CIDv0 + EAS verifier (`/verify`) and AES-256-GCM `.locked` decryptor (`/unlock`).
- **Testing & DevOps**: Vitest real-module test suite (`tests/unit/real-modules.test.ts`), Playwright E2E suite (`tests/e2e/web-portal.spec.ts`), multi-stage Docker + Nginx (`web-portal/Dockerfile`, `docker-compose.yml`), and multi-OS GitHub Actions CI.
- **Documentation**: Separated HRD, Obsidian alignment, System Design, Security Audit, `DESIGN.md`, `SECURITY.md`, and `CONTRIBUTING.md`.

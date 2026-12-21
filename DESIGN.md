# OrbitDrop Design Direction (`DESIGN.md`)

> Brand & UI direction for OrbitDrop Desktop HUD and Companion Web Portal, authored so every visual decision has an explicit hierarchy and readability purpose (aligned with `antislop` R-37).

## 1. Product Identity & Character
- **Concept**: Precision Desktop Instrument & Cryptographic Utility ("Obsidian Industrial HUD + Signal Emerald").
- **Tone**: Direct, technical, verifiable, privacy-first. Zero hype buzzwords, zero fabricated metrics.
- **Swap Test**: The radial pie-slice dial, metallic bezel notches, and tabular file-size telemetry belong specifically to an instant cursor-triggered local file utility.

## 2. Color System & Contrast Discipline
- **Canvas Background**: Obsidian `#040605` / `#0a0f1d` (high contrast base for dark desktop overlay and web portal).
- **Primary Signal Accent**: Signal Emerald `#00e575` (primary CTAs, active nav pills, verified status, active radial dial).
- **Contrast Rule**: Whenever `#00e575` / `#22c55e` is used as a button or pill fill, text MUST be `#000000` (`!text-black`) to exceed WCAG AA 4.5:1 contrast. Body copy uses `#9cb3a6` or `#ffffff` on dark surfaces.
- **Semantic Status Colors**:
  - Verified / Decrypted: Emerald (`#00e575` / `#4ade80`)
  - Mismatch / Tampered / Error: Rose (`#f43f5e` / `#fda4af`)
  - Zero-Knowledge Warning: Amber (`#f59e0b` / `#fde68a`)

## 3. Typography
- **Display**: `Space Grotesk` / `Outfit` (crisp geometric headings).
- **Body**: `Plus Jakarta Sans` / `Inter` (high-legibility UI copy).
- **Telemetry / Hashes / Sizes**: `JetBrains Mono` with `tabular-nums` so SHA-256 digests, IPFS CIDs, and file sizes align cleanly.

## 4. Layout Rhythm & Motion Dials
- **Dials**: `ENERGY 2` · `RHYTHM 2` · `MOTION 2`
- **Motion Purpose**: Radial expansion and GSAP showcase timelines demonstrate physical drag-and-drop -> CPU processing -> local output flow; interactive verification and decryption tools remain calm, immediate, and keyboard-operable (`Tab`, `Enter`, `Escape`).
- **Copywriting Rule**: No em dashes (`—`) in UI copy; use colons, commas, or parentheses. Every numeric claim must be directly computed or sourced from real files/specs.

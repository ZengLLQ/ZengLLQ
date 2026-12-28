# ZengLLQ GitHub Profile Theme & Writing Rules

When creating or updating `README.md`, stats widgets, badges, or SVG assets in this repository, follow these visual, editorial, and technical constraints unless explicitly instructed otherwise:

## Writing & Editorial Voice

- **British English & Natural Casual Idioms**: Write in natural British English (`maths`, `decentralised`, `rigour`, `colour`, `whilst`) with understated, authentic British idioms and casual phrasing (`under the bonnet`, `rabbit holes`, `no faff`, `have a nosey`, `cheers`).
- **Strict Ban on Dashes**: Never use hyphens, en dashes, or em dashes (`-`, `–`, `—`) in visible prose, headings, labels, alt text, or SVG text nodes (use commas, full stops, `·`, or `//` instead, and write compounds as `fullstack`, `local first`, `late night`). Technical URLs and HTML/SVG attribute names are the only places hyphens may appear.
- **No Project Showcase Table**: Do not add a `SELECTED WORK` or featured repositories list to `README.md`; visitors browse projects directly via the GitHub Repositories tab.

## Color Palette ("My Color Theme")

- **Primary Accent (Light Purple)**: `#bd93f9`
- **Secondary Accent (Soft Lavender)**: `#c4b5fd`
- **Muted Monospace / Labels**: `#9489b8`
- **Primary Text**: `#faf5ff` (headings) and `#e9e4ff` (terminal body text)
- **Backgrounds & Surfaces**:
  - Deep night sky gradient: `#131022` to `#1c1733` to `#25203D`
  - Elevated card surface: `#1b1630` (skeleton bars: `#2b2447`)
  - Skill badge fill: single segment Shields.io `https://img.shields.io/badge/<Label>-25203D?style=for-the-badge&logo=<slug>&logoColor=white` (escape `&` as `&amp;` inside HTML `<img src="...">` attributes; supply a `#fff` `24x24` `logo=data:image/svg%2Bxml;base64,...` vector icon when missing from Simple Icons)
  - 1px card & divider stroke: `#322b4f`

## Repository Ground Truth

- **Zero Aspirational Claims**: Every language, runtime, framework, or database shown in `README.md` and `assets/*.svg` MUST correspond to at least one real public repository under `ZengLLQ`.
- **4 Verified Project Pillars** across `assets/header.svg` and `assets/tech-domains.svg` (totalling 220 public repos):
  1. **01 · DeFi & Cryptography** (AMM · Perps · BFT · ZK · PQC: `Solidity`, `Move`, `Cairo`, `Rust`)
  2. **02 · Bio, Chem & Pharma** (Drug Design · Bioprocess · Med: `Python`, `Julia`, `Rust`, `Go`)
  3. **03 · Physics & Quantum** (CFD · Astro · QEC · PINNs: `Rust`, `Python`, `Julia`, `Go`)
  4. **04 · Systems, Apps & Games** (Desktop · Ledgers · Web · CLI: `Rust`, `TypeScript`, `Python`, `Go`)

## GitHub README Animated SVG Guardrails

1. **Pure SMIL Only**: Self contained `<animate>` elements inside `.svg` files referenced via `<img src="assets/...svg">`. No `<script>`, external stylesheets, or external web fonts.
2. **Vector Icons Over Unicode Symbols**: Draw checkboxes, checkmarks, branch icons, and stars with SVG primitives (`<path>`, `<rect>`, `<circle>`) rather than Unicode symbol glyphs.
3. **Crisp Pixel & Loop Geometry**:
   - Place axis aligned `stroke-width="1"` lines and rects on `.5` coordinates with integer widths/heights.
   - Scope internal `<style>` selectors to the root SVG `#id` and keep all `<defs>` IDs globally unique across `assets/*.svg`.
   - Ensure cyclic `<animate>` timelines satisfy `values[0] == values[-1]`.

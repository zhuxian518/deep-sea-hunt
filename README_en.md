<div align="center">

<img src="docs/branding/深海较量-正式图标.png" width="140" alt="Deep Sea Hunt official icon">

# Deep Sea Hunt · 深海较量

**Command a ship, drop depth charges, hunt enemy submarines.**

Classic submarine-hunting gameplay · Original offline Canvas H5 · Xiaohongshu mini tool

[![Version](https://img.shields.io/badge/version-v1.0.0-185FA5)](https://github.com/zhuxian518/deep-sea-hunt/releases/tag/v1.0.0)
[![License](https://img.shields.io/badge/license-Unlicensed-lightgrey)](#maintenance--licensing)
[![Xiaohongshu Mini Tool](https://img.shields.io/badge/Xiaohongshu_Mini_Tool-Officially_Approved-E0395B)]

English · [中文](README.md)

[Quick Start](#quick-start) · [Screenshots](#screenshots) · [What's in 1.0.0](#whats-in-100) · [Verification & Release Files](#verification--release-files) · [Docs](#documentation)

</div>

## Table of Contents

- [Current Version](#current-version)
- [Screenshots](#screenshots)
- [What's in 1.0.0](#whats-in-100)
- [Quick Start](#quick-start)
- [Verification & Release Files](#verification--release-files)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [Maintenance & Licensing](#maintenance--licensing)
- [License](#license)

## Current Version

**1.0.0 · Officially approved.** Approval status confirmed by the project owner on 2026-10-12. This repository holds the source code, locked dependencies, design, tests, original assets and release files; the formal baseline is the Git tag `v1.0.0`.

This is an original implementation of the classic submarine-hunting formula. The Xiaohongshu mini tool and the regular browser share one logic; no backend, no account system, no runtime network dependency. Approval and full-device testing are two different things — for what has been tested see the [compatibility record](docs/09_手机兼容性验证.md). The public Xiaohongshu post URL is not yet registered.

## Screenshots

<p align="center">
  <img src="docs/previews/promo-02-combat.png" width="260" alt="Late-game combat demo">
  <img src="docs/previews/promo-03-chain.png" width="260" alt="Chain explosion demo">
  <img src="docs/previews/desktop-home.png" width="260" alt="Desktop home screen">
</p>
<p align="center"><em>Actual rendered frames; combat setups, chain explosions and sample scores are for demonstration.</em></p>

## What's in 1.0.0

| Experience | Content |
| --- | --- |
| Ten-wave naval battle | Five submarine classes; straight, homing and multi-salvo torpedoes; two- and three-sub encounters at varying density |
| Depth charges & chain blasts | Up to three charges in the water at once; a slot frees on hit or when the charge leaves the field; the chain-blast radius tightens progressively in later waves |
| Scoring | Submarine-class points, depth bonus, chain multiplier, plus a drop-efficiency bonus for completing a wave |
| Timed supplies | From wave 6, drops may include charge acceleration, reinforced charges and a one-time shield, limited by timers, cooldowns and per-wave caps |
| Underwater effects | Charge wobble, submarine wakes, torpedo propulsion and bubbles, explosions and ship-hit effects |
| Music & SFX | Original synthesized soundtrack, independently switchable; music is off by default and must be enabled manually |
| Progression | Manual/auto save, continue game, last-60-runs score curve, ten medals, result card |
| Mobile controls | Multi-touch, long-press to drop, button text selection disabled, safe-area and low-effects options |

Saves live on the device, inside the current mini tool's storage; no cross-device cloud sync. Sharing, saving images and comment drafts are user-initiated and degrade with client capability.

## Quick Start

Development uses **Node.js 22 or newer** and npm. Playing the game only requires a browser; build tooling does not ship in the release. The repository is currently public-read; public visibility does not change the project's licensing terms.

```sh
git clone https://github.com/zhuxian518/deep-sea-hunt.git
cd deep-sea-hunt
npm ci
npm run dev
```

Open `http://127.0.0.1:4173`. The dev preview includes a diagnostics entry and is for local debugging only.

| Action | Mobile / tablet | Desktop |
| --- | --- | --- |
| Move | Hold left / right buttons | Arrow keys or A / D |
| Drop | Hold the drop button | Space |
| Pause | Pause button | P / Esc |

For late-wave practice open `/?practice=6` (waves 6–10) or `/?practice=8` (waves 8–10). Practice runs do not overwrite formal checkpoints, high scores, cumulative stats or medals; completed practice runs are still saved to the last-60 history with a practice flag.

### Preview on a phone

Run `npm run preview:lan`, connect the phone to the same LAN as the computer, and open `http://<computer-LAN-IP>:4174`; the computer and server must stay running. This command produces the release build without the diagnostics entry. For local-only preview run `npm run build`, then open `dist/index.html`.

Both preview servers share `dist/` — do not run a dev build and validate the release package at the same time. Rebuild the release after debugging.

### Download and play

The official game package is on [GitHub Releases v1.0.0](https://github.com/zhuxian518/deep-sea-hunt/releases/tag/v1.0.0). Download `深海较量-v1.0.0.zip`, extract, and open `index.html`.

## Verification & Release Files

```sh
npm test
npm run package
node scripts/verify-package.mjs
node .codex/skills/minitool-zip-builder/scripts/audit_artifact.mjs dist
python .codex/skills/minitool-zip-builder/scripts/audit_artifact.py release/深海较量-v1.0.0.zip
```

`npm run package` builds, checks the offline rules and generates the files below. The official attachments are on [GitHub Releases](https://github.com/zhuxian518/deep-sea-hunt/releases/tag/v1.0.0) and can be downloaded by purpose.

| File | Purpose |
| --- | --- |
| `release/深海较量-v1.0.0.zip` | Official game package, only the four runtime assets |
| `release/DepthChain-documents.zip` | Design, development, changelog and verification docs |
| `release/深海较量-v1.0.0-推广素材.zip` | Icon, screenshots and promo drafts; copy not yet finalized |
| `release/SHA256SUMS.txt` | Checksums of the release attachments generated this run |
| `docs/branding/深海较量-正式图标.png` | Standalone icon asset for the platform, also attached to the Release |

`DepthChain-preview.zip` and `深海较量-v1.0.0-上传候选.zip` are legacy compatibility aliases with the same content as the official game package; they are not re-uploaded as new versions. The game ZIP root contains only `index.html`, `app.js`, `style.css`, `icon.svg`. The documents package and promo package are not game executables. Build outputs are not committed to the source branch; they are archived via Release attachments.

## Project Structure

```text
src/
  app/          page, flow and lifecycle
  core/         fixed 60 Hz simulation, RNG, clock and save snapshots
  systems/      collision, scoring, progression records
  config/       waves, balance parameters and author config
  render/       Canvas drawing and effects
  input/        keyboard, multi-touch and compatibility fallbacks
  audio/        original music and SFX synthesis
  platform/     storage, sharing and feedback adapters
  css/          page and cross-platform styles
tests/          unit tests, scenario and browser verification scripts
scripts/        build, preview, package, check and numeric probes
docs/           design, implementation records, tests, assets and release docs
.github/        Issue and PR templates
.codex/skills/  official mini tool packaging Skill and audit scripts
```

The core simulation is deterministically replayable; rendering must not change collision, chain blasts or scoring. Numeric tuning lives in `src/config`; save restoration must preserve RNG state, entities and chain relationships. See the [development guide](CONTRIBUTING.md) and [project rules](AGENTS.md) for conventions.

## Documentation

| Document | Description |
| --- | --- |
| [Changelog](CHANGELOG.md) | Version changes that affect players |
| [Development guide](CONTRIBUTING.md) | Environment, entry points, tests and branch conventions |
| [Architecture](docs/ARCHITECTURE.md) | Actual modules, simulation/rendering boundary, storage and delivery |
| [Release process](docs/release/RELEASING.md) | Version freeze, verification, archiving, upgrade and rollback |
| [1.0.0 release record](docs/release/v1.0.0.md) | Approval source, formal scope and verification results |
| [1.0.0 manifest](docs/release/v1.0.0-manifest.json) | SHA-256 of the formal runtime files, for comparing against the frozen content |
| [Docs index](docs/README.md) | Layered entry to current facts, historical plans and references |
| [Ten waves & experience design](docs/06_十波扩展与体验增强.md) / [Save & progression](docs/07_存档勋章与首版补充.md) | Product design |
| [Latest difficulty plan](docs/plans/2026-10-12-supplies-and-three-mines.md) | Three charge slots, timed supplies and chain radius |
| [Mobile compatibility](docs/09_手机兼容性验证.md) | Tested and untested environments |
| [Asset register](docs/assets-register.md) / [Security](SECURITY.md) | Provenance, permissions and issue reporting |

## Maintenance & Licensing

[zhuxian518/deep-sea-hunt](https://github.com/zhuxian518/deep-sea-hunt) is currently a public repository with **no open-source license granted**; public visibility does not imply permission to copy, redistribute or reuse commercially. Game visuals, music and sound effects are drawn or synthesized by this project; no original-work images, music or code were used. For the provenance of the official icon see the [brand asset notes](docs/branding/README.md). Development dependencies and bundled Skills follow their own license terms.

`main` is for stable integration; subsequent changes use `codex/` feature branches. `v1.0.0` is fixed and does not move with later commits. The GitHub Actions config is stored as a [template](docs/release/validate-workflow.example.yml) and is not enabled — no fake CI-passing badge is shown.

## License

No open-source license granted. Public visibility does not imply permission to copy, redistribute or reuse commercially; see [Maintenance & Licensing](#maintenance--licensing).

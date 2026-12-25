# MITNC — Short (`MITNC-1.1-Short` & `MITNC-1.0-Short`)

[![License: MITNC-1.1-Short](https://img.shields.io/badge/License-MITNC--1.1--Short-red.svg)](https://github.com/koutakutenn-sys/mitnc-short/blob/main/LICENSE-1.1)
[![License: MITNC-1.0-Short](https://img.shields.io/badge/License-MITNC--1.0--Short-lightgrey.svg)](https://github.com/koutakutenn-sys/mitnc-short/blob/main/LICENSE)

**Simplified, compact versions of the upstream [`the-shop/mitnc`](https://github.com/the-shop/mitnc) license.**

> **`NC` in `MITNC-1.1-Short` means No Capture — NOT Creative Commons NonCommercial.** Commercial use, forks, and resale remain free for everyone who is not an Excluded Party.

## Available Versions

- **[`LICENSE-1.1`](LICENSE-1.1) (`MITNC-1.1-Short` — MIT + No Capture):** Condenses upstream `MITNC-1.1` into a three-paragraph MIT-style notice with a conduct-based exclusion targeting entities that train, post-train, or commission general-purpose AI models on public third-party works and engage in asymmetric research restriction or asymmetric VIP gating (excluding publicly released unrestricted weights, narrow safety safeguards, and compliance with binding law), plus an express TDM opt-out under EU Directive 2019/790 Article 4(3) and similar laws.
- **[`LICENSE`](LICENSE) (`MITNC-1.0-Short` — MIT + NO CLAUDE):** Preserved unchanged from the original short version, excluding Anthropic, PBC (its affiliates, anyone acting for them, and any model, tool, or crawler owned, operated, or controlled by Anthropic, PBC or its affiliates, including Claude), with the same EU Directive 2019/790 Article 4(3) TDM opt-out.

## Upstream

This repository provides ultra-compact variants of [`the-shop/mitnc`](https://github.com/the-shop/mitnc).

If you need the full `MITNC-1.1` text with detailed definitions, explicit excluded uses, 90-day pre-release and other extended safe harbors, independent-user ephemeral AI inference rules, cloud intermediary scoping, 30-day exit ramp / cure, good-faith protections, severability, or ecosystem metadata examples, use the upstream [`the-shop/mitnc`](https://github.com/the-shop/mitnc) repository instead.

## How to Apply

Copy the version you want into the root of your repository as `LICENSE` and replace `KouTakutenn` with your name or organization.

### `MITNC-1.1-Short` (`LICENSE-1.1`)

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/koutakutenn-sys/mitnc-short/main/LICENSE-1.1 -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 KouTakutenn", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

### `MITNC-1.0-Short` (`LICENSE`)

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/koutakutenn-sys/mitnc-short/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 KouTakutenn", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

### Optional Badges

```markdown
[![License: MITNC-1.1-Short](https://img.shields.io/badge/License-MITNC--1.1--Short-red.svg)](https://github.com/koutakutenn-sys/mitnc-short/blob/main/LICENSE-1.1)
```

```markdown
[![License: MITNC-1.0-Short](https://img.shields.io/badge/License-MITNC--1.0--Short-lightgrey.svg)](https://github.com/koutakutenn-sys/mitnc-short/blob/main/LICENSE)
```

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) prohibits restrictions targeting specific persons or groups (OSD §5), both `MITNC-1.1-Short` and `MITNC-1.0-Short` are **source-available** licenses. GitHub will display them as `Other` / custom license.
- **Upgrading from `1.0-Short` to `1.1-Short`:** Only relicense if you hold the copyright or have consent from all contributors; copies already distributed under `MITNC-1.0-Short` remain under `MITNC-1.0-Short`.
- **Third-party & upstream code:** Only apply these licenses to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks.
- **Not legal advice:** Provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository preserves [`MITNC-1.0-Short`](LICENSE) at `LICENSE` and provides [`MITNC-1.1-Short`](LICENSE-1.1) at `LICENSE-1.1`.

Based on [`the-shop/mitnc`](https://github.com/the-shop/mitnc), originally created by [@lotar_vk](https://x.com/lotar_vk).

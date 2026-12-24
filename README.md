# MIT + NO CLAUDE License — Short (`MITNC-1.0-Short`)

[![License: MITNC-1.0-Short](https://img.shields.io/badge/License-MITNC--1.0--Short-red.svg)](https://github.com/koutakutenn-sys/mitnc-short/blob/main/LICENSE)

**A simplified, compact version of the upstream [`the-shop/mitnc`](https://github.com/the-shop/mitnc) (`MITNC-1.0`) license.**

`MITNC-1.0-Short` condenses the upstream license into a single short notice with MIT-style permissions for everyone **except Anthropic, PBC** (its affiliates, anyone acting for them, and any model, tool, or crawler owned, operated, or controlled by Anthropic, PBC or its affiliates, including Claude), along with an express opt-out from text and data mining under EU Directive 2019/790 Article 4(3) and similar laws.

## Upstream

This repository is a simplified version of [`the-shop/mitnc`](https://github.com/the-shop/mitnc).

If you need the full version with detailed definitions, explicit excluded uses, termination/cure terms, severability clauses, package metadata examples, or `robots.txt` snippets, use the upstream [`MITNC-1.0`](https://github.com/the-shop/mitnc) repository instead.

## How to Apply `MITNC-1.0-Short`

Copy [`LICENSE`](LICENSE) into the root of your repository and replace `KouTakutenn` with your name or organization:

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/koutakutenn-sys/mitnc-short/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 KouTakutenn", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

### Optional Badge

```markdown
[![License: MITNC-1.0-Short](https://img.shields.io/badge/License-MITNC--1.0--Short-red.svg)](https://github.com/koutakutenn-sys/mitnc-short/blob/main/LICENSE)
```

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) prohibits restrictions targeting specific persons or organizations (OSD §5), `MITNC-1.0-Short` is a **source-available** license. GitHub will display it as `Other` / custom license.
- **Third-party & upstream code:** Only apply `MITNC-1.0-Short` to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks.
- **Not legal advice:** Provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository itself is licensed under [`MITNC-1.0-Short`](LICENSE).

Based on [`the-shop/mitnc`](https://github.com/the-shop/mitnc), originally created by [@lotar_vk](https://x.com/lotar_vk).

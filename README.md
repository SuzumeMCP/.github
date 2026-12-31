<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# .github

<p align="center"><b>🐦 .github — Organization profile &amp; community health files shared by every repository</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 Official site</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a> ・
  <a href="https://github.com/SuzumeMCP/consoles">🖥️ Consoles</a>
</p>

<p align="center">
  <b>English</b> ・ <a href="README.ja.md">日本語</a>
</p>

> 🐦 This repository manages the **SuzumeMCP Organization profile and the community health files shared by all repositories**. By GitHub's design, `profile/README.md` is displayed on the [SuzumeMCP Organization](https://github.com/SuzumeMCP) top page, and the files at the repository root (Issue / PR templates, Code of Conduct, etc.) become the defaults for every repository in the Organization. Organization-wide conventions live in [`docs/`](docs/).

> 🚧 **SuzumeMCP is self-hosted only.** There is NO official cloud, hosted, or SaaS edition. See the "Self-hosted only" section below and [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) for the trademark terms.

## 🗂️ Contents

| Path | Role |
| :--- | :--- |
| [`profile/README.md`](profile/README.md) | Organization profile shown on the [SuzumeMCP](https://github.com/SuzumeMCP) top page (English / 日本語) |
| [`docs/REPOSITORY_LAYOUT.md`](docs/REPOSITORY_LAYOUT.md) | Organization repository layout and source-of-truth mapping |
| [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) | Shared conventions: signing key separation, rotation and emergency revocation, checksum/signature verification, update metadata |
| [`LICENSE`](LICENSE) | Apache License 2.0 (verbatim official English text) |
| [`NOTICE`](NOTICE) | Copyright notice and reference to the trademark policy |
| [`TRADEMARK.md`](TRADEMARK.md) | Trademark policy (Apache License 2.0 §6): self-hosted only, name / wordmark / logo usage |
| [`README.md`](README.md) | This file (English) |
| [`README.ja.md`](README.ja.md) | Japanese README (日本語) |
| [`SECURITY.md`](SECURITY.md) | Security policy — report vulnerabilities privately via GitHub Private Vulnerability Reporting |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution guide, including the Developer Certificate of Origin (DCO) sign-off requirement |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Code of Conduct (Contributor Covenant v2.1) |
| [`SUPPORT.md`](SUPPORT.md) | Where to get support and ask questions |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Default Pull Request template (includes the DCO sign-off checklist) |
| [`ISSUE_TEMPLATE/bug_report.yml`](ISSUE_TEMPLATE/bug_report.yml) | Bug report form |
| [`ISSUE_TEMPLATE/feature_request.yml`](ISSUE_TEMPLATE/feature_request.yml) | Feature request form |
| [`ISSUE_TEMPLATE/node_request.yml`](ISSUE_TEMPLATE/node_request.yml) | Node request / registry registration form |
| [`ISSUE_TEMPLATE/config.yml`](ISSUE_TEMPLATE/config.yml) | Contact links shown on the new-issue screen |
| `assets/suzumemcp-banner.png` | Organization banner (used at the top of READMEs) |
| `assets/suzumemcp-icon-512.png`, `assets/suzumemcp-icon.svg` | Sparrow icons |

> ⚠️ **Note**: GitHub reads the Organization-wide defaults from the **repository root**: `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` and `SUPPORT.md`. They are placed at the root on purpose — do not move them into a nested `.github/` folder.

## 🤝 Contributing

Please make changes to templates and policies through a Pull Request. Contributions are accepted under the **Apache License 2.0** (Copyright 2026 SuzumeMCP Contributors) with a DCO sign-off — see [CONTRIBUTING.md](CONTRIBUTING.md).
---

## 🐦 About SuzumeMCP

**SuzumeMCP** is an open-source, self-hosted MCP (Model Context Protocol) ecosystem — *MCP, from any device.* It brings together a single **Server**, the outbound-only **Suzume Node Protocol** (`v0.2.0`), the administrative **consoles**, and a catalog of **Nodes** that let any device or service join a Server safely.

### 🏠 Repositories

| Repository | Role |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization profile and shared community health files (Issue / PR templates, security policy, contribution guide) |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go engine, four Profiles (MCP / Console / API / Board), and the specifications in `docs/` |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Official Suzume Node Protocol specification and machine-readable schema bundle (`v0.2.0`) |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | Catalog registry of official and community Nodes (`registry.json`) |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | Catalog of the administrative consoles — `console-web` and `console-cli` |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | Administrator WebUI / PWA (Console Profile) |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI-free administrator CLI with cross-OS builds |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | Umbrella repository: overview, release & distribution architecture, and integrated Stable / PreRelease releases |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | Landing page, documentation site, and auto-update JSON (`/update/stable.json`, `/update/prerelease.json`) |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | APT repository metadata and public key for Debian / Ubuntu (`/apt/`) |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM repository metadata and public key for Fedora / RHEL (`/rpm/`) |

### 🌐 Distribution & documents

- Official site: <https://suzumemcp.dttjp.com> · Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- Auto-update JSON: `https://suzumemcp.dttjp.com/update/stable.json`, `https://suzumemcp.dttjp.com/update/prerelease.json`
- Package repositories: `https://suzumemcp.dttjp.com/apt/` (APT), `https://suzumemcp.dttjp.com/rpm/` (DNF/RPM)
- Shared conventions: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) · [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 Contributing

- [Contributing guide](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) (Apache License 2.0 + DCO sign-off)
- [Support](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [Security policy](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 Self-hosted only

SuzumeMCP is **self-hosted software**. There is **no official cloud, hosted, or managed SaaS edition** of SuzumeMCP, and the SuzumeMCP Organization does not operate or endorse any third-party hosted service that uses the SuzumeMCP name.

- ✅ Running SuzumeMCP on your own servers, modifying it, embedding it in your own products, or offering it to your own customers or employees is welcome under the Apache License 2.0 — including use by reputable companies.
- ⚠️ If you run a service based on SuzumeMCP, do not present it as an official SuzumeMCP service or imply endorsement, partnership, or affiliation.
- 🚫 Under **Apache License 2.0 Section 6**, the "SuzumeMCP" name, wordmark, and logos may not be used in the name, domain, or branding of a hosted service, or in claims of official endorsement / affiliation, without prior written permission. See [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) and [NOTICE](NOTICE).

## 📜 License

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

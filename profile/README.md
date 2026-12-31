<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🐦 Open-source MCP ecosystem — MCP, from any device.</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 Official site</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a> ・
  <a href="https://github.com/SuzumeMCP/consoles">🖥️ Consoles</a> ・
  <a href="https://github.com/SuzumeMCP/server/tree/main/docs">📚 Architecture</a>
</p>

> 🐤 **SuzumeMCP** is an open-source MCP (Model Context Protocol) ecosystem that unites a Server, the Suzume Node Protocol, administrative consoles, and Nodes in one organization.
>
> ✨ *MCP, from any device.*

---

## ✦ English ✦

### 🏠 Repositories

| Repository | Role |
| :--- | :--- |
| 🐦 [`.github`](https://github.com/SuzumeMCP/.github) | Organization profile, shared community health files, and organization conventions (`docs/`) |
| 💎 [`server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go engine, four Profiles (MCP / Console / API / Board), and authoritative specifications in `docs/` |
| 📡 [`suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Official Suzume Node Protocol specification and machine-readable schema bundle (`v0.2.0`) |
| 🧩 [`nodes`](https://github.com/SuzumeMCP/nodes) | Catalog registry of official and community Nodes (`registry.json`) |
| 🎛️ [`consoles`](https://github.com/SuzumeMCP/consoles) | Catalog of the administrative consoles — `console-web` and `console-cli` |
| 🫧 [`console-web`](https://github.com/SuzumeMCP/console-web) | Administrator WebUI / PWA (Console Profile) |
| ⌨️ [`console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI-free administrator CLI with cross-OS builds |
| 🏠 [`suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | Umbrella repo: overview, release & distribution architecture, and integrated **Stable** & **PreRelease** releases |
| 🌐 [`suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | Landing page, documentation site, and auto-update JSON (`/update/stable.json`, `/update/prerelease.json`) |
| 🎀 [`apt`](https://github.com/SuzumeMCP/apt) | APT repository metadata & public key for Debian / Ubuntu (`/apt/`) |
| 🍬 [`rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM repository metadata & public key for Fedora / RHEL (`/rpm/`) |

### 🎁 Release tiers

| Channel | Where it is published | What it is | Distribution |
| :--- | :--- | :--- | :--- |
| **Stable** | Normal Releases on [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp/releases) (e.g. `v1.0.0`) | Integrated official release | Auto-update (Stable), APT (stable), DNF (stable), AUR (`suzumemcp-bin`) |
| **PreRelease** | Pre-releases on `SuzumeMCP/suzumemcp` (e.g. `v1.1.0-rc.1`) | Integrated preview build | Auto-update (PreRelease), APT (prerelease), DNF (prerelease), AUR (`suzumemcp-beta-bin`) |
| **Alpha / Nightly** | Releases of individual repositories (e.g. `server` `v1.1.0-alpha.1`) | Experimental single-component builds | Manual download only |

### 🌐 Distribution

- Official entry URL: <https://suzumemcp.dttjp.com>
- Auto-update JSON: `https://suzumemcp.dttjp.com/update/stable.json`, `https://suzumemcp.dttjp.com/update/prerelease.json`
- Package repositories: `https://suzumemcp.dttjp.com/apt/` (APT), `https://suzumemcp.dttjp.com/rpm/` (DNF/RPM)
- Organization conventions: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) · [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🚧 No official SaaS — self-hosted only

**There is NO official cloud, hosted, or managed SaaS edition of SuzumeMCP.** SuzumeMCP is open-source software that you run yourself.

- ✅ Self-hosting, modifying, embedding in your own products, and offering it to your own customers or employees are welcome under the Apache License 2.0 — including use by reputable companies.
- ⚠️ If you run a service based on SuzumeMCP, do not present it as an official SuzumeMCP service or imply endorsement, partnership, or affiliation.
- 🚫 Under **Apache License 2.0 Section 6**, the "SuzumeMCP" name, wordmark, and logos may not be used in the name, domain, or branding of a hosted service, or in claims of official endorsement / affiliation, without prior written permission. See [`TRADEMARK.md`](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) and [`NOTICE`](https://github.com/SuzumeMCP/.github/blob/main/NOTICE).

### 🤝 Get involved

- [Contributing guide](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) (Apache License 2.0 + DCO sign-off)
- [Support](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [Security policy](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)
- Issue and PR templates are managed centrally in the [`.github`](https://github.com/SuzumeMCP/.github) repository for every repository.

### 📜 License

All repositories are licensed under the **Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors. See [`LICENSE`](https://github.com/SuzumeMCP/.github/blob/main/LICENSE) and [`NOTICE`](https://github.com/SuzumeMCP/.github/blob/main/NOTICE).

---

## ✦ 日本語 ✦

### 🏠 リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| 🐦 [`.github`](https://github.com/SuzumeMCP/.github) | Organization プロフィール、全リポジトリ共通のコミュニティファイル、`docs/` の共通規約 |
| 💎 [`server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| 📡 [`suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| 🧩 [`nodes`](https://github.com/SuzumeMCP/nodes) | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| 🎛️ [`consoles`](https://github.com/SuzumeMCP/consoles) | 管理コンソールのカタログ — `console-web` と `console-cli` |
| 🫧 [`console-web`](https://github.com/SuzumeMCP/console-web) | 管理者 WebUI / PWA（Console Profile） |
| ⌨️ [`console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| 🏠 [`suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | 統括リポジトリ: 総合案内・リリース／配布アーキテクチャ・統合 **Stable** / **PreRelease** リリース |
| 🌐 [`suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | LP・ドキュメントサイト・自動更新 JSON（`/update/stable.json`, `/update/prerelease.json`） |
| 🎀 [`apt`](https://github.com/SuzumeMCP/apt) | Debian / Ubuntu 向け APT リポジトリのメタデータ＆公開鍵（`/apt/`） |
| 🍬 [`rpm`](https://github.com/SuzumeMCP/rpm) | Fedora / RHEL 向け DNF/RPM リポジトリのメタデータ＆公開鍵（`/rpm/`） |

### 🎁 リリース階層（3段階）

| チャンネル | 公開場所 | 対象 | 配布 |
| :--- | :--- | :--- | :--- |
| **Stable** | [`SuzumeMCP/suzumemcp` の Release](https://github.com/SuzumeMCP/suzumemcp/releases)（例 `v1.0.0`） | 全コンポーネントの整合が取れた正式版 | 自動更新（Stable）・APT（stable）・DNF（stable）・AUR（`suzumemcp-bin`） |
| **PreRelease** | `SuzumeMCP/suzumemcp` の Pre-release（例 `v1.1.0-rc.1`） | 先行統合ビルド | 自動更新（PreRelease）・APT（prerelease）・DNF（prerelease）・AUR（`suzumemcp-beta-bin`） |
| **Alpha / Nightly** | 各個別リポジトリの Releases（例: `server` の `v1.1.0-alpha.1`） | 単体コンポーネントの実験ビルド | 手動ダウンロードのみ |

### 🌐 配信

- 公式エントリ URL: <https://suzumemcp.dttjp.com>
- 自動更新 JSON: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージリポジトリ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）
- Organization 共通規約: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) ・ [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🚧 公式 SaaS はありません — セルフホスト専用

**SuzumeMCP に公式のクラウド版・ホスト版・マネージド SaaS 版は存在しません。** SuzumeMCP は自分で運用するオープンソースソフトウェアです。

- ✅ セルフホスト、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [`TRADEMARK.md`](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) と [`NOTICE`](https://github.com/SuzumeMCP/.github/blob/main/NOTICE) を参照してください。

### 🤝 参加する

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)（Apache License 2.0 ＋ DCO 署名）
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) · [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)
- Issue / PR テンプレートは [`.github`](https://github.com/SuzumeMCP/.github) リポジトリで全リポジトリ共通に管理しています。

### 📜 ライセンス

すべてのリポジトリは **Apache License 2.0**（Copyright 2026 SuzumeMCP Contributors）です。詳しくは [`LICENSE`](https://github.com/SuzumeMCP/.github/blob/main/LICENSE) と [`NOTICE`](https://github.com/SuzumeMCP/.github/blob/main/NOTICE) を参照してください。

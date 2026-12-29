<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🐦 Open-source MCP ecosystem — MCP, from any device.</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 Official site</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/plugins">🧸 Plugins</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md">📚 Architecture</a>
</p>

> 🐤 **SuzumeMCP** is an open-source MCP (Model Context Protocol) ecosystem that unites a core engine, cross-platform clients, and plugins in one organization.
>
> ✨ *MCP, from any device.* — First release coming soon ♪

---

## ✦ English ✦

### 🏠 Repositories

| Repository | Role |
| :--- | :--- |
| 🐦 [`.github`](https://github.com/SuzumeMCP/.github) | Organization profile and community health files shared by all repositories (Issue / PR templates, security policy, contribution guide) |
| 🏠 [`suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | Umbrella repo: overview, architecture spec, API single source of truth, and integrated **Stable** & **PreRelease** releases |
| 💎 [`core`](https://github.com/SuzumeMCP/core) | Core engine and shared protocol implementation (Go planned) |
| 🫧 [`web`](https://github.com/SuzumeMCP/web) | WebUI client |
| 🧸 [`plugins`](https://github.com/SuzumeMCP/plugins) | Plugin registry / index (official & community) |
| 🌐 [`suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | Landing page, documentation site, and auto-update JSON (`/update/stable.json`, `/update/prerelease.json`) |
| 🎀 [`apt`](https://github.com/SuzumeMCP/apt) | APT repository metadata & public key for Debian / Ubuntu (`/apt/`) |
| 🍬 [`rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM repository metadata & public key for Fedora / RHEL (`/rpm/`) |

> 📝 `android`, `apple`, `browser`, and `plugin-*` repositories will be added when development starts. Homebrew tap and AUR are managed in their own repositories / `aur.archlinux.org`.

### 🎁 Release tiers

| Channel | Where it is published | What it is | Distribution |
| :--- | :--- | :--- | :--- |
| **Stable** | Normal Releases on [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp/releases) (e.g. `v1.0.0`) | Integrated official release | Auto-update (Stable), APT (stable), DNF (stable), AUR (`suzumemcp-bin`) |
| **PreRelease** | Pre-releases on `SuzumeMCP/suzumemcp` (e.g. `v1.1.0-rc.1`) | Integrated preview build | Auto-update (PreRelease), APT (prerelease), DNF (prerelease), AUR (`suzumemcp-beta-bin`) |
| **Alpha / Nightly** | Releases of individual repositories (e.g. `v1.1.0-alpha.1`) | Experimental single-component builds | Manual download only |

### 🌐 Distribution

- Official entry URL: <https://suzumemcp.dttjp.com>
- Auto-update JSON: `https://suzumemcp.dttjp.com/update/stable.json`, `https://suzumemcp.dttjp.com/update/prerelease.json`
- Package repositories: `https://suzumemcp.dttjp.com/apt/` (APT), `https://suzumemcp.dttjp.com/rpm/` (DNF/RPM)

### 🚧 No official SaaS — self-hosted only

**There is NO official cloud, hosted, or managed SaaS edition of SuzumeMCP.** SuzumeMCP is open-source software that you run yourself.

- ✅ Self-hosting, modifying, embedding in your own products, and offering it to your own customers or employees are welcome under the Apache License 2.0 — including use by reputable companies.
- ⚠️ If you run a service based on SuzumeMCP, do not present it as an official SuzumeMCP service or imply endorsement, partnership, or affiliation.
- 🚫 Under **Apache License 2.0 Section 6**, the "SuzumeMCP" name, wordmark, and logos may not be used in the name, domain, or branding of a hosted service, or in claims of official endorsement / affiliation, without prior written permission. See [`NOTICE`](https://github.com/SuzumeMCP/.github/blob/main/NOTICE).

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
| 🐦 [`.github`](https://github.com/SuzumeMCP/.github) | Organization プロフィールと、全リポジトリ共通のコミュニティファイル（Issue / PR テンプレート・セキュリティポリシー・コントリビューションガイド） |
| 🏠 [`suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | 統括リポジトリ: 総合案内・アーキテクチャ仕様・API の Single Source of Truth・統合 **Stable** / **PreRelease** リリース |
| 💎 [`core`](https://github.com/SuzumeMCP/core) | コアエンジンと共通プロトコル実装（予定: Go） |
| 🫧 [`web`](https://github.com/SuzumeMCP/web) | WebUI クライアント |
| 🧸 [`plugins`](https://github.com/SuzumeMCP/plugins) | プラグインレジストリ（公式＆コミュニティ） |
| 🌐 [`suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | LP・ドキュメントサイト・自動更新 JSON（`/update/stable.json`, `/update/prerelease.json`） |
| 🎀 [`apt`](https://github.com/SuzumeMCP/apt) | Debian / Ubuntu 向け APT リポジトリのメタデータ＆公開鍵（`/apt/`） |
| 🍬 [`rpm`](https://github.com/SuzumeMCP/rpm) | Fedora / RHEL 向け DNF/RPM リポジトリのメタデータ＆公開鍵（`/rpm/`） |

> 📝 `android` / `apple` / `browser` / `plugin-*` リポジトリは、開発開始時に追加します。Homebrew tap と AUR はそれぞれ専用リポジトリ／`aur.archlinux.org` で管理します。

### 🎁 リリース階層（3段階）

| チャンネル | 公開場所 | 対象 | 配布 |
| :--- | :--- | :--- | :--- |
| **Stable** | [`SuzumeMCP/suzumemcp` の Release](https://github.com/SuzumeMCP/suzumemcp/releases)（例 `v1.0.0`） | 全コンポーネントの整合が取れた正式版 | 自動更新（Stable）・APT（stable）・DNF（stable）・AUR（`suzumemcp-bin`） |
| **PreRelease** | `SuzumeMCP/suzumemcp` の Pre-release（例 `v1.1.0-rc.1`） | 先行統合ビルド | 自動更新（PreRelease）・APT（prerelease）・DNF（prerelease）・AUR（`suzumemcp-beta-bin`） |
| **Alpha / Nightly** | 各個別リポジトリの Releases（例 `v1.1.0-alpha.1`） | 単体コンポーネントの実験ビルド | 手動ダウンロードのみ |

### 🌐 配信

- 公式エントリ URL: <https://suzumemcp.dttjp.com>
- 自動更新 JSON: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージリポジトリ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）

### 🚧 公式 SaaS はありません — セルフホスト専用

**SuzumeMCP に公式のクラウド版・ホスト版・マネージド SaaS 版は存在しません。** SuzumeMCP は自分で運用するオープンソースソフトウェアです。

- ✅ セルフホスト、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [`NOTICE`](https://github.com/SuzumeMCP/.github/blob/main/NOTICE) を参照してください。

### 🤝 参加する

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)（Apache License 2.0 ＋ DCO 署名）
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) · [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)
- Issue / PR テンプレートは [`.github`](https://github.com/SuzumeMCP/.github) リポジトリで全リポジトリ共通に管理しています。

### 📜 ライセンス

すべてのリポジトリは **Apache License 2.0**（Copyright 2026 SuzumeMCP Contributors）です。詳しくは [`LICENSE`](https://github.com/SuzumeMCP/.github/blob/main/LICENSE) と [`NOTICE`](https://github.com/SuzumeMCP/.github/blob/main/NOTICE) を参照してください。

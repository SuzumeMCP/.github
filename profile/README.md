<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🐦 SuzumeMCP Organization — MCP を、どの端末からでも。</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/plugins">🧸 Plugins</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md">📚 アーキテクチャ</a>
</p>

> 🐤 **SuzumeMCP** は、コアエンジン・各プラットフォーム向けクライアント・プラグインをひとつのエコシステムとしてまとめる MCP プロジェクトです。
>
> ✨ *MCP を、どの端末からでも。* — ただいま初回リリースの準備中だよ ♪

---

## ✦ 日本語 ✦

### 🏠 リポジトリ

- 💎 **コア＆プロトコル**: [`core`](https://github.com/SuzumeMCP/core) — コアエンジンと共通プロトコル実装
- 🫧 **クライアント**: [`web`](https://github.com/SuzumeMCP/web) — WebUI クライアント（各 OS 向けクライアントは開発開始時に追加）
- 🧸 **プラグイン**: [`plugins`](https://github.com/SuzumeMCP/plugins) — 公式・コミュニティプラグインのレジストリ
- 🏠 **統括＆リリース**: [`suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) — 総合案内・仕様・統合リリース窓口
- 📦 **配布**: 🌐 [`suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io)（LP・ドキュメント・自動更新 JSON）、🎀 [`apt`](https://github.com/SuzumeMCP/apt)（APT メタデータ）、🍬 [`rpm`](https://github.com/SuzumeMCP/rpm)（DNF/RPM メタデータ）

### 🎁 リリース階層（3段階）

| チャンネル | 公開場所 | 対象 |
| :--- | :--- | :--- |
| **Stable** | [`SuzumeMCP/suzumemcp` の Release](https://github.com/SuzumeMCP/suzumemcp/releases)（例 `v1.0.0`） | 全コンポーネント整合の正式版。自動更新（Stable）・APT・DNF・AUR（安定版） |
| **PreRelease** | `SuzumeMCP/suzumemcp` の Pre-release（例 `v1.1.0-rc.1`） | 先行統合ビルド。自動更新（PreRelease）・APT・DNF・AUR（ベータ版） |
| **Alpha / Nightly** | 各個別リポジトリの Releases（例 `v1.1.0-alpha.1`） | 単体コンポーネントの実験ビルド。手動ダウンロードのみ |

### 🌐 配信

- 公式エントリ URL: <https://suzumemcp.dttjp.com>
- 自動更新エンドポイント: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）
- リポジトリはすべて **Public**、ライセンスは **MIT**（Copyright 2026 SuzumeMCP Contributors）

### 🤝 参加する

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) · [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)
- Issue / PR テンプレートはこの `.github` リポジトリで全リポジトリ共通に管理しています。

---

## ✦ English ✦

> 🐦 **SuzumeMCP** is an MCP ecosystem that brings together a core engine, platform clients, and plugins under one organization.
>
> ✨ *One MCP hub for every device.* — First release coming soon ♪

### 🏠 Repositories

| Repository | Role |
| :--- | :--- |
| 🏠 [`suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | Umbrella repo: overview, architecture spec, API single source of truth, integrated **Stable** & **PreRelease** releases |
| 💎 [`core`](https://github.com/SuzumeMCP/core) | Core engine and shared protocol implementation |
| 🫧 [`web`](https://github.com/SuzumeMCP/web) | WebUI client |
| 🧸 [`plugins`](https://github.com/SuzumeMCP/plugins) | Plugin registry / index (official & community) |
| 🌐 [`suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | Landing page, docs site and auto-update JSON endpoints (`/update/stable.json`, `/update/prerelease.json`) |
| 🎀 [`apt`](https://github.com/SuzumeMCP/apt) | APT repository metadata & public key (`/apt/`) |
| 🍬 [`rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM repository metadata & public key (`/rpm/`) |

### 🎁 Release tiers

1. **Stable** — normal Releases on `SuzumeMCP/suzumemcp` (e.g. `v1.0.0`): auto-update (Stable), APT, DNF, AUR stable.
2. **PreRelease** — Pre-releases on `SuzumeMCP/suzumemcp` (e.g. `v1.1.0-rc.1`): auto-update (PreRelease), APT, DNF, AUR beta.
3. **Alpha / Nightly** — Releases of individual repositories (e.g. `v1.1.0-alpha.1`): manual download only.

### 🌐 Distribution

- Official entry URL: <https://suzumemcp.dttjp.com>
- Update JSON: `https://suzumemcp.dttjp.com/update/stable.json`, `https://suzumemcp.dttjp.com/update/prerelease.json`
- Packages: `https://suzumemcp.dttjp.com/apt/`, `https://suzumemcp.dttjp.com/rpm/`
- All repositories are **public** and licensed under **MIT** (Copyright 2026 SuzumeMCP Contributors).

### 🤝 Get involved

See [CONTRIBUTING.md](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md), [SUPPORT.md](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md), [SECURITY.md](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) and [CODE_OF_CONDUCT.md](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md).

<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# .github

<p align="center"><b>🐦 .github — Organization プロフィール＆全リポジトリ共通のコミュニティファイル</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a> ・
  <a href="https://github.com/SuzumeMCP/consoles">🖥️ Consoles</a>
</p>

<p align="center">
  <a href="README.md">English</a> ・ <b>日本語</b>
</p>

> 🐦 このリポジトリは **SuzumeMCP Organization のプロフィールと、全リポジトリ共通のコミュニティファイル** を管理します。GitHub の仕様により、`profile/README.md` は [SuzumeMCP Organization](https://github.com/SuzumeMCP) のトップに表示され、リポジトリ直下のファイル（Issue / PR テンプレート・行動規範など）は Organization 配下の全リポジトリで既定として使われます。Organization 共通の規約は [`docs/`](docs/) に置いています。

> 🚧 **SuzumeMCP はセルフホスト専用です。** 公式のクラウド版・ホスト版・SaaS 版は存在しません。下の「セルフホスト専用」の節と [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) の商標方針を見てね。

## 🗂️ 構成

| パス | 役割 |
| :--- | :--- |
| [`profile/README.md`](profile/README.md) | [SuzumeMCP](https://github.com/SuzumeMCP) のトップに表示される Organization プロフィール（English / 日本語） |
| [`docs/REPOSITORY_LAYOUT.md`](docs/REPOSITORY_LAYOUT.md) | Organization のリポジトリ構成と正本マッピング |
| [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) | 共通規約：署名鍵の分離・ローテーション・緊急失効、チェックサム／署名検証、自動更新メタデータ |
| [`LICENSE`](LICENSE) | Apache License 2.0（公式の英語原文そのまま） |
| [`NOTICE`](NOTICE) | 著作権表示と商標方針への参照 |
| [`TRADEMARK.md`](TRADEMARK.md) | 商標方針（Apache License 2.0 第6条）: セルフホスト専用、名称・ワードマーク・ロゴの利用 |
| [`README.md`](README.md) | 英語版 README（English） |
| [`README.ja.md`](README.ja.md) | このファイル（日本語） |
| [`SECURITY.md`](SECURITY.md) | セキュリティポリシー — GitHub の非公開脆弱性報告（Private Vulnerability Reporting）で報告 |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | コントリビューションガイド（DCO の署名要件を含む） |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | 行動規範（Contributor Covenant v2.1） |
| [`SUPPORT.md`](SUPPORT.md) | サポート・質問の窓口 |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | 既定の Pull Request テンプレート（DCO 署名確認チェックリスト入り） |
| [`ISSUE_TEMPLATE/bug_report.yml`](ISSUE_TEMPLATE/bug_report.yml) | バグ報告フォーム |
| [`ISSUE_TEMPLATE/feature_request.yml`](ISSUE_TEMPLATE/feature_request.yml) | 機能要望フォーム |
| [`ISSUE_TEMPLATE/node_request.yml`](ISSUE_TEMPLATE/node_request.yml) | Node 要望・registry 登録リクエストフォーム |
| [`ISSUE_TEMPLATE/config.yml`](ISSUE_TEMPLATE/config.yml) | Issue 作成画面に表示する案内リンク設定 |
| `assets/suzumemcp-banner.png` | Organization のバナー（各 README の先頭に使用） |
| `assets/suzumemcp-icon-512.png`, `assets/suzumemcp-icon.svg` | スズメのアイコン |

> ⚠️ **注意**: GitHub が Organization 全体の既定として読み込むのは、リポジトリ **ルート直下** の `ISSUE_TEMPLATE/`、`PULL_REQUEST_TEMPLATE.md`、`CONTRIBUTING.md`、`SECURITY.md`、`CODE_OF_CONDUCT.md`、`SUPPORT.md` です。`.github/` フォルダの中に二重にネストしないよう、ルート直下に置いています。

## 🤝 コントリビューション

テンプレートや方針の変更は Pull Request で行ってください。コントリビューションは **Apache License 2.0**（Copyright 2026 SuzumeMCP Contributors）の下で、DCO の署名とあわせて受け付けます — [CONTRIBUTING.md](CONTRIBUTING.md) を参照。
---

## 🐦 SuzumeMCP について

**SuzumeMCP** は、*MCP を、どの端末からでも。* を掲げるオープンソース・セルフホストの MCP（Model Context Protocol）エコシステムです。1 つの **Server**、外向き接続だけで動く **Suzume Node Protocol**（`v0.2.0`）、管理用の **コンソール**、あらゆる端末やサービスを安全に Server へつなぐ **Nodes** で構成されます。

### 🏠 リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization プロフィールと全リポジトリ共通のコミュニティファイル（Issue / PR テンプレート・セキュリティポリシー・コントリビューションガイド） |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | 管理コンソールのカタログ — `console-web` と `console-cli` をまとめて紹介 |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | 管理者 WebUI / PWA（Console Profile） |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | 総合案内・リリース／配布アーキテクチャ・統合 Stable / PreRelease リリースの umbrella リポジトリ |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | ランディングページ・ドキュメントサイト・自動更新 JSON（`/update/stable.json`, `/update/prerelease.json`） |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | Debian / Ubuntu 向け APT リポジトリのメタデータ＆公開鍵（`/apt/`） |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | Fedora / RHEL 向け DNF/RPM リポジトリのメタデータ＆公開鍵（`/rpm/`） |

### 🌐 配信・ドキュメント

- 公式サイト: <https://suzumemcp.dttjp.com> ・ Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- 自動更新 JSON: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージリポジトリ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）
- 共通規約: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) ・ [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 コントリビューション

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)（Apache License 2.0 ＋ DCO 署名）
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) ・ [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) ・ [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 セルフホスト専用

SuzumeMCP は **セルフホストのソフトウェア** です。SuzumeMCP に **公式のクラウド版・ホスト版・マネージド SaaS 版はありません**。SuzumeMCP Organization は、SuzumeMCP の名前を使う第三者のホスティングサービスを運営しておらず、推奨もしていません。

- ✅ 自前のサーバーでの運用、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) と [NOTICE](NOTICE) を見てね。

## 📜 ライセンス

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors。詳しくは [LICENSE](LICENSE) と [NOTICE](NOTICE) を見てね。

# Contributing to SuzumeMCP

SuzumeMCP へのコントリビューションを歓迎します。このガイドは Organization 配下の全リポジトリに共通して適用されます。

## はじめに

- すべてのリポジトリは **Public**、ライセンスは **MIT**（Copyright 2026 SuzumeMCP Contributors）です。
- 行動規範は [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) に従ってください。
- セキュリティ脆弱性は Issue に書かず、[SECURITY.md](SECURITY.md) の手順で非公開報告してください。
- 質問・サポートは [SUPPORT.md](SUPPORT.md) を参照してください。

## 開発の流れ

1. 既存の Issue を検索し、無ければテンプレートから起票する
   - バグ: **Bug Report** / 機能: **Feature Request** / プラグイン: **Plugin Request**
2. 変更は `main` から切ったブランチで作業する
   - 例: `feat/<短い説明>`, `fix/<短い説明>`, `docs/<短い説明>`
3. Pull Request をテンプレートに沿って作成する
4. レビュー・CI を通過後、メンテナーがマージする（マージはメンテナーが行います）

## リポジトリと責務

| リポジトリ | 責務 |
| :--- | :--- |
| `.github` | Org プロフィール（`profile/README.md`）と共通 Issue/PR テンプレート・方針文書 |
| `suzumemcp` | 統括・総合案内・アーキテクチャ仕様（`docs/architecture.md`）・API の Single Source of Truth（`api/`）・統合リリース（Stable / PreRelease） |
| `core` | コアエンジン・共通プロトコル実装（予定: Go） |
| `web` | WebUI クライアント |
| `plugins` | プラグインレジストリ（`registry.json`）と一覧 |
| `suzumemcp.github.io` | LP・ドキュメントサイト・自動更新 JSON（`/update/*.json`）・GitHub Pages |
| `apt` | Debian/Ubuntu 向け APT メタデータと公開鍵（`gh-pages` ブランチ） |
| `rpm` | Fedora/RHEL 向け DNF/RPM メタデータと公開鍵（`gh-pages` ブランチ） |

## リリース階層のルール

変更がどのリリース階層に載るかを意識してください。

1. **Stable** — `SuzumeMCP/suzumemcp` の通常 Release（例 `v1.0.0`）。全コンポーネントの整合が取れた正式版
2. **PreRelease** — `SuzumeMCP/suzumemcp` の Pre-release（例 `v1.1.0-rc.1`）。先行統合ビルド
3. **Alpha / Nightly** — 各個別リポジトリ（`core` / `web` など）の Releases（例 `v1.1.0-alpha.1`）。自動更新やパッケージリポジトリには流しません

## コミット・PR の作法

- 変更は目的ごとに小さく分ける
- コミットメッセージ・PR タイトルは何をしたかが分かる簡潔な日本語または英語で
- 動作変更にはテスト・確認手順を添える
- 仕様に関わる変更は `suzumemcp/docs/architecture.md` と `suzumemcp/api/`（API の Single Source of Truth）を同時に更新する
- シークレット・トークン・個人情報をコミットしない
- 生成物・バイナリはコミットせず、Releases に添付する

## 投稿した内容の扱い

コントリビューションは MIT ライセンス（Copyright 2026 SuzumeMCP Contributors）の下で公開されることに同意したものとみなします。

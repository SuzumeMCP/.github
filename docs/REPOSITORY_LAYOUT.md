# SuzumeMCP Org リポジトリ構成規約（`REPOSITORY_LAYOUT.md`）

更新日: 2026-12-31  
配置先: `SuzumeMCP/.github/docs/REPOSITORY_LAYOUT.md`

## 1. 原則（1 リポ＝1 役割・完全フラット）

- **`server` に閉じる設計・API・エラー・Profile 仕様は `server/docs/` に集約**し、実装と PR を同一にする。
- **汎用・横並びのプロトコルや規約は独立リポ**（例: `suzume-node-protocol`、`.github/docs/`）に置く。
- 公開閲覧サイト（`suzumemcp.github.io`）は、**紹介文・ランディングページは手編集可**、**プロトコル／API 仕様ドキュメントは自動生成**とする。

## 2. リポジトリ一覧と正本マッピング

| リポジトリ | 役割 | 置くもの（正本） |
| --- | --- | --- |
| `.github` | Org 共通規約・テンプレ | `.github/docs/REPOSITORY_LAYOUT.md` / `CONVENTIONS.md`（鍵運用・署名検証・命名規約） |
| `suzume-node-protocol` | ノード間プロトコル正本（独立・現行 `v0.2.0`） | `SPEC.md`, `SPEC.ja.md`, `protocol.json`, `operations.json`, `errors.json`, `keys/`, `scripts/` |
| `server` | Server 本体＋4 Profile 定義＋`errors/sv.json` | **`server/docs/`**: `suzumemcp-architecture-master.md`, `suzumemcp-spec-oauth-and-files.md`, `suzumemcp-spec-v0.1.md`, `suzumemcp-errors-draft.md`, `suzumemcp-profile-schema-draft.json`, `snp-fps-roadmap-note.md` |
| `nodes` | 配布 Node のカタログレジストリ | Node 紹介・カタログメタデータのみ（Server が管理する接続済みインスタンスとは別物） |
| `node-<name>` | 各種 Node（OS 別＋アダプタ横並び・完全対等） | `headless`（GUI 依存ゼロ）と `gui`（任意）をビルド・パッケージ完全分離 |
| `consoles` | 管理コンソールのカタログ（`console-web` / `console-cli` をまとめて紹介、`nodes` と対称） | コンソール紹介・カタログメタデータ（`registry.json`） |
| `console-web` | 管理者 WebUI / PWA（Admin Profile） | 同一オリジン配信前提の UI。RT シングルフライト（Web Locks / `BroadcastChannel`）必須 |
| `console-cli` | 管理者 CLI（`suzumectl`・GUI 依存ゼロ） | クロスコンパイル 1 リポ全 OS 対応。SSH 復旧・常時 2 ステップ OAuth 承認に対応 |
| `suzumemcp` | 公式バンドル配布・統合リリース窓口（umbrella） | 総合案内（README）、アーキテクチャ仕様、API の Single Source of Truth、`release-manifest.json`、署名付きバイナリ・`SHA256SUMS.txt`・`.sig`・導入スクリプトの Release アセット |
| `suzumemcp.github.io` | 公開ドキュメント・自動更新配信 Pages | 自動ビルドしたドキュメント、`update/{stable,prerelease}.json`（URL 維持・CI 自動生成） |
| `apt` / `rpm` | Linux パッケージ配布 | `suzumemcp` Release 参照、`headless` パッケージのみ投入、`gpg.key` 配置 |

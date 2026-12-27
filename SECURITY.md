# Security Policy

## サポート対象バージョン

| チャンネル | サポート |
| :--- | :--- |
| Stable（`SuzumeMCP/suzumemcp` の最新 Stable） | ✅ サポート |
| PreRelease（`SuzumeMCP/suzumemcp` の最新 Pre-release） | ✅ サポート |
| Alpha / Nightly（各個別リポジトリの Releases） | ⚠️ 実験用・ベストエフォート |
| それ以外の旧バージョン | ❌ サポート外 |

## 脆弱性の報告

**脆弱性は公開 Issue に書かないでください。**

GitHub の非公開脆弱性報告（Private vulnerability reporting）を使ってください:

1. 対象リポジトリ（例: `SuzumeMCP/core`, `SuzumeMCP/suzumemcp`, `SuzumeMCP/suzumemcp.github.io`）の **Security** タブを開く
2. **Report a vulnerability** を選択
3. 下記の情報を可能な範囲で記入する

または、この Org の `.github` リポジトリの [Security Advisories](https://github.com/SuzumeMCP/.github/security/advisories/new) からも報告できます。

### 含めてほしい情報

- 影響を受けるリポジトリ・コンポーネントとバージョン（例: `core` 1.0.0 Stable）
- 脆弱性の種類と影響（例: 認証バイパス、パストラバーサル）
- 再現手順・PoC（可能な範囲で）
- 想定される影響範囲
- 修正案があれば（任意）

### 対象になりうる範囲

- `core` / `web` / `plugins` の実装
- 配布物（GitHub Releases のバイナリ・`.deb` / `.rpm` / `.apk` / `.exe`）
- 自動更新 JSON エンドポイント（`https://suzumemcp.dttjp.com/update/stable.json`, `prerelease.json`）
- パッケージリポジトリ（`https://suzumemcp.dttjp.com/apt/`, `/rpm/`）の GPG 署名・メタデータ
- GitHub Actions ワークフロー（`SuzumeMCP/suzumemcp.github.io` など）

## 対応

- 報告を受領後、できるだけ早く確認の連絡をします（ベストエフォート）
- 修正が公開されるまで、詳細は非公開にしてください
- 修正リリース後、クレジットを希望する場合は Security Advisory 内でお知らせください

## 安全な利用のための注意

- ダウンロードは必ず公式 URL（`https://suzumemcp.dttjp.com` または `https://github.com/SuzumeMCP/.../releases/download/<tag>/...`）から行ってください
- 自動更新 JSON の `assets.*.sha256` を検証してください
- APT / DNF は公開鍵（`https://suzumemcp.dttjp.com/apt/gpg.key`, `https://suzumemcp.dttjp.com/rpm/gpg.key`）で署名検証を有効にしてください

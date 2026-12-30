<!--
This file applies to every repository in the SuzumeMCP organization.
English is shown first, followed by Japanese.
-->

# Security Policy

SuzumeMCP is **self-hosted only** — there is no official cloud or SaaS edition operated by the SuzumeMCP Organization.

## Supported versions

| Channel | Support |
| :--- | :--- |
| Stable (latest Stable release on `SuzumeMCP/suzumemcp`) | ✅ Supported |
| PreRelease (latest Pre-release on `SuzumeMCP/suzumemcp`) | ✅ Supported |
| Alpha / Nightly (Releases of individual repositories) | ⚠️ Experimental, best effort |
| Any other older version | ❌ Not supported |

## Reporting a vulnerability

**Please do not report vulnerabilities in public Issues.**

GitHub **Private Vulnerability Reporting** is enabled on all SuzumeMCP repositories. To report privately:

1. Open the repository that contains the affected component (for example `SuzumeMCP/server`, `SuzumeMCP/suzumemcp`, `SuzumeMCP/suzumemcp.github.io`).
2. Open its **Security** tab and choose **Report a vulnerability**.
3. Fill in the advisory form with as much of the information below as you can.

Or use a private advisory link directly:

| Repository | Private report |
| :--- | :--- |
| `.github` (this repository) | <https://github.com/SuzumeMCP/.github/security/advisories/new> |
| `suzumemcp` | <https://github.com/SuzumeMCP/suzumemcp/security/advisories/new> |
| `server` | <https://github.com/SuzumeMCP/server/security/advisories/new> |
| `suzume-node-protocol` | <https://github.com/SuzumeMCP/suzume-node-protocol/security/advisories/new> |
| `nodes` | <https://github.com/SuzumeMCP/nodes/security/advisories/new> |
| `consoles` | <https://github.com/SuzumeMCP/consoles/security/advisories/new> |
| `console-web` | <https://github.com/SuzumeMCP/console-web/security/advisories/new> |
| `console-cli` | <https://github.com/SuzumeMCP/console-cli/security/advisories/new> |
| `suzumemcp.github.io` | <https://github.com/SuzumeMCP/suzumemcp.github.io/security/advisories/new> |
| `apt` | <https://github.com/SuzumeMCP/apt/security/advisories/new> |
| `rpm` | <https://github.com/SuzumeMCP/rpm/security/advisories/new> |

If you are not sure which repository applies, use the `.github` link above.

There is no security contact email address. Please use GitHub Private Vulnerability Reporting / Security Advisories only.

### What to include

- Affected repository / component and version (e.g. `server` 1.0.0 Stable)
- Type of vulnerability and impact (e.g. authentication bypass, path traversal)
- Steps to reproduce / PoC (as far as possible)
- Potential impact
- Suggested fix (optional)

### In scope

- `server` / `suzume-node-protocol` / `console-web` / `console-cli` / Nodes implementations
- Distributed artifacts (GitHub Releases binaries, `.deb` / `.rpm` / `.apk` / `.exe`)
- Auto-update JSON endpoints (`https://suzumemcp.dttjp.com/update/stable.json`, `https://suzumemcp.dttjp.com/update/prerelease.json`)
- Package repository metadata and GPG signing (`https://suzumemcp.dttjp.com/apt/`, `https://suzumemcp.dttjp.com/rpm/`)
- GitHub Actions workflows (for example `SuzumeMCP/suzumemcp.github.io`)

## What to expect

- We will acknowledge your report as soon as reasonably possible (best effort).
- Please keep the details private until a fix is released.
- After the fix is released, tell us in the Security Advisory if you would like to be credited.

## Safe usage notes

- Download only from official URLs: `https://suzumemcp.dttjp.com` or `https://github.com/SuzumeMCP/.../releases/download/<tag>/...`.
- Verify the `assets.*.sha256` values in the auto-update JSON.
- For APT / DNF, enable signature verification with the package repository public key (`https://suzumemcp.dttjp.com/apt/gpg.key` · `https://suzumemcp.dttjp.com/rpm/gpg.key`; GitHub direct links: `https://raw.githubusercontent.com/SuzumeMCP/apt/gh-pages/gpg.key` · `https://raw.githubusercontent.com/SuzumeMCP/rpm/gh-pages/gpg.key`).

---

# セキュリティポリシー（日本語）

SuzumeMCP は **セルフホスト専用** です。SuzumeMCP Organization が運営する公式のクラウド版・SaaS 版はありません。

## サポート対象バージョン

| チャンネル | サポート |
| :--- | :--- |
| Stable（`SuzumeMCP/suzumemcp` の最新 Stable） | ✅ サポート |
| PreRelease（`SuzumeMCP/suzumemcp` の最新 Pre-release） | ✅ サポート |
| Alpha / Nightly（各個別リポジトリの Releases） | ⚠️ 実験用・ベストエフォート |
| それ以外の旧バージョン | ❌ サポート外 |

## 脆弱性の報告

**脆弱性は公開 Issue に書かないでください。**

SuzumeMCP のすべてのリポジトリで、GitHub の **非公開脆弱性報告（Private Vulnerability Reporting）** が有効になっています。非公開で報告するには:

1. 影響を受けるコンポーネントのリポジトリ（例: `SuzumeMCP/server`, `SuzumeMCP/suzumemcp`, `SuzumeMCP/suzumemcp.github.io`）を開く
2. **Security** タブを開き、**Report a vulnerability** を選ぶ
3. 下記の情報を可能な範囲で入力する

または、下の非公開 Advisory リンクを直接使えます:

| リポジトリ | 非公開報告 |
| :--- | :--- |
| `.github`（このリポジトリ） | <https://github.com/SuzumeMCP/.github/security/advisories/new> |
| `suzumemcp` | <https://github.com/SuzumeMCP/suzumemcp/security/advisories/new> |
| `server` | <https://github.com/SuzumeMCP/server/security/advisories/new> |
| `suzume-node-protocol` | <https://github.com/SuzumeMCP/suzume-node-protocol/security/advisories/new> |
| `nodes` | <https://github.com/SuzumeMCP/nodes/security/advisories/new> |
| `consoles` | <https://github.com/SuzumeMCP/consoles/security/advisories/new> |
| `console-web` | <https://github.com/SuzumeMCP/console-web/security/advisories/new> |
| `console-cli` | <https://github.com/SuzumeMCP/console-cli/security/advisories/new> |
| `suzumemcp.github.io` | <https://github.com/SuzumeMCP/suzumemcp.github.io/security/advisories/new> |
| `apt` | <https://github.com/SuzumeMCP/apt/security/advisories/new> |
| `rpm` | <https://github.com/SuzumeMCP/rpm/security/advisories/new> |

どのリポジトリに該当するか分からない場合は、上の `.github` のリンクを使ってください。

セキュリティ用の連絡先メールアドレスはありません。GitHub の非公開脆弱性報告（Private Vulnerability Reporting）／Security Advisories のみを使ってください。

### 含めてほしい情報

- 影響を受けるリポジトリ・コンポーネントとバージョン（例: `server` 1.0.0 Stable）
- 脆弱性の種類と影響（例: 認証バイパス、パストラバーサル）
- 再現手順・PoC（可能な範囲で）
- 想定される影響範囲
- 修正案があれば（任意）

### 対象になりうる範囲

- `server` / `suzume-node-protocol` / `console-web` / `console-cli` / Nodes の実装
- 配布物（GitHub Releases のバイナリ・`.deb` / `.rpm` / `.apk` / `.exe`）
- 自動更新 JSON エンドポイント（`https://suzumemcp.dttjp.com/update/stable.json`, `https://suzumemcp.dttjp.com/update/prerelease.json`）
- パッケージリポジトリのメタデータと GPG 署名（`https://suzumemcp.dttjp.com/apt/`, `https://suzumemcp.dttjp.com/rpm/`）
- GitHub Actions ワークフロー（例: `SuzumeMCP/suzumemcp.github.io`）

## 対応

- 報告を受領後、できるだけ早く確認の連絡をします（ベストエフォート）
- 修正が公開されるまで、詳細は非公開にしてください
- 修正リリース後、クレジットを希望する場合は Security Advisory 内でお知らせください

## 安全な利用のための注意

- ダウンロードは必ず公式 URL（`https://suzumemcp.dttjp.com` または `https://github.com/SuzumeMCP/.../releases/download/<tag>/...`）から行ってください
- 自動更新 JSON の `assets.*.sha256` を検証してください
- APT / DNF はパッケージリポジトリの公開鍵で署名検証を有効にしてください（`https://suzumemcp.dttjp.com/apt/gpg.key` ・ `https://suzumemcp.dttjp.com/rpm/gpg.key`／GitHub 直リンク: `https://raw.githubusercontent.com/SuzumeMCP/apt/gh-pages/gpg.key` ・ `https://raw.githubusercontent.com/SuzumeMCP/rpm/gh-pages/gpg.key`）

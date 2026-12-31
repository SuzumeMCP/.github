<!--
This guide applies to every repository in the SuzumeMCP organization.
English is shown first, followed by Japanese.
-->

# Contributing to SuzumeMCP

Thank you for your interest in contributing to SuzumeMCP! This guide applies to every repository in the SuzumeMCP Organization.

## Before you start

- All repositories are **public** and licensed under the **Apache License 2.0** (Copyright 2026 SuzumeMCP Contributors). See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).
- All contributions must follow the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Do not report security vulnerabilities in Issues.** Follow [SECURITY.md](SECURITY.md) and report them privately via GitHub Private Vulnerability Reporting.
- For questions and support, see [SUPPORT.md](SUPPORT.md).
- SuzumeMCP is **self-hosted only** — there is no official cloud or SaaS edition. Please do not present your fork or service as an official SuzumeMCP offering (see [`TRADEMARK.md`](TRADEMARK.md) and [`NOTICE`](NOTICE)).

## Development flow

1. Search existing Issues, and if there is none, open one from a template:
   - Bug: **Bug Report** / Feature: **Feature Request** / Node: **Node Request**
2. Create a branch from `main`:
   - Examples: `feat/<short-description>`, `fix/<short-description>`, `docs/<short-description>`
3. Open a Pull Request using the [Pull Request template](PULL_REQUEST_TEMPLATE.md)
4. After review and CI pass, a maintainer merges it (merging is done by maintainers)

## Repositories and responsibilities

| Repository | Responsibility |
| :--- | :--- |
| `.github` | Organization profile (`profile/README.md`), shared Issue / PR templates and policy documents, and organization conventions (`docs/`) |
| `suzumemcp` | Umbrella repo: overview, release & distribution architecture (`docs/architecture.md`), integrated releases (Stable / PreRelease) |
| `server` | SuzumeMCP Server — Go engine, four Profiles (MCP / Console / API / Board), and authoritative specifications in `docs/` |
| `suzume-node-protocol` | Official Suzume Node Protocol specification and machine-readable schema bundle (`v0.2.0`) |
| `nodes` | Catalog registry of official and community Nodes (`registry.json`) |
| `consoles` | Catalog of the administrative consoles — `console-web` and `console-cli` |
| `console-web` | Administrator WebUI / PWA (Console Profile) |
| `console-cli` | `suzumectl` — GUI-free administrator CLI with cross-OS builds |
| `suzumemcp.github.io` | Landing page, docs site, auto-update JSON (`/update/*.json`), GitHub Pages |
| `apt` | APT metadata and public key for Debian / Ubuntu (`gh-pages` branch) |
| `rpm` | DNF/RPM metadata and public key for Fedora / RHEL (`gh-pages` branch) |

## Release tier rules

Be mindful of which release tier your change lands in:

1. **Stable** — normal Releases on `SuzumeMCP/suzumemcp` (e.g. `v1.0.0`). An official release with all components aligned.
2. **PreRelease** — Pre-releases on `SuzumeMCP/suzumemcp` (e.g. `v1.1.0-rc.1`). Integrated preview builds.
3. **Alpha / Nightly** — Releases of individual repositories (`server`, `console-web`, etc.; e.g. `v1.1.0-alpha.1`). Not distributed to auto-update or package repositories.

## Commit and PR conventions

- Keep changes small and focused on one purpose.
- Write commit messages and PR titles in concise English or Japanese that say what changed.
- Add tests or verification steps for behavior changes.
- For changes that affect the spec, update `server/docs/` (authoritative for design and API), `suzumemcp/docs/architecture.md` (release and distribution architecture), and `.github/docs/` (organization conventions) together. See `server/docs/suzumemcp-compatibility.md` for the compatibility rules.
- Do not commit secrets, tokens, or personal information.
- Do not commit build artifacts or binaries — attach them to Releases instead.

## Developer Certificate of Origin (DCO 1.1) — required

Every commit in a Pull Request must be signed off under the **Developer Certificate of Origin (DCO) version 1.1**. The sign-off is a line in the commit message trailer:

```
Signed-off-by: Your Name <you@example.com>
```

- Add it automatically with `git commit -s` (or `git commit --signoff`).
- The name and email must identify the person who made the contribution, and the `Signed-off-by:` line should match your commit author identity.
- If you forgot the sign-off on existing commits, fix them with `git commit --amend -s` (last commit) or `git rebase --signoff HEAD~<n>` (several commits), then force-push your branch.
- Pull Requests without a sign-off on every commit cannot be merged.
- The PR checklist in [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md) asks you to confirm your DCO sign-off and your agreement to the Apache License 2.0.

### Developer Certificate of Origin 1.1 (verbatim)

```
Developer Certificate of Origin
Version 1.1

Copyright (C) 2004, 2006 The Linux Foundation and its contributors.

Everyone is permitted to copy and distribute verbatim copies of this
license document, but changing it is not allowed.


Developer's Certificate of Origin 1.1

By making a contribution to this project, I certify that:

(a) The contribution was created in whole or in part by me and I
    have the right to submit it under the open source license
    indicated in the file; or

(b) The contribution is based upon previous work that, to the best
    of my knowledge, is covered under an appropriate open source
    license and I have the right under that license to submit that
    work with modifications, whether created in whole or in part
    by me, under the same open source license (unless I am
    permitted to submit under a different license), as indicated
    in the file; or

(c) The contribution was provided directly to me by some other
    person who certified (a), (b) or (c) and I have not modified
    it.

(d) I understand and agree that this project and the contribution
    are public and that a record of the contribution (including all
    personal information I submit with it, including my sign-off) is
    maintained indefinitely and may be redistributed consistent with
    this project or the open source license(s) involved.
```

Source: <https://developercertificate.org/>

## How your contribution is licensed

By submitting a contribution, you agree that it is licensed under the **Apache License 2.0** (Copyright 2026 SuzumeMCP Contributors). As stated in Section 5 of the License, unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the Work by you shall be under the terms and conditions of the Apache License, Version 2.0, without any additional terms or conditions.

---

# コントリビューションガイド（日本語）

SuzumeMCP へのコントリビューションありがとうございます！このガイドは SuzumeMCP Organization 配下の全リポジトリに共通して適用されます。

## はじめに

- すべてのリポジトリは **Public**、ライセンスは **Apache License 2.0**（Copyright 2026 SuzumeMCP Contributors）です。[`LICENSE`](LICENSE) と [`NOTICE`](NOTICE) を参照してください。
- コントリビューションは [行動規範（CODE_OF_CONDUCT.md）](CODE_OF_CONDUCT.md) に従ってください。
- **セキュリティ脆弱性は Issue に書かないでください。** [SECURITY.md](SECURITY.md) の手順で、GitHub の非公開脆弱性報告（Private Vulnerability Reporting）から報告してください。
- 質問・サポートは [SUPPORT.md](SUPPORT.md) を参照してください。
- SuzumeMCP は **セルフホスト専用** です — 公式のクラウド版・SaaS 版はありません。フォークやサービスを公式の SuzumeMCP であるかのように表示しないでください（[`TRADEMARK.md`](TRADEMARK.md)・[`NOTICE`](NOTICE) 参照）。

## 開発の流れ

1. 既存の Issue を検索し、無ければテンプレートから起票する
   - バグ: **Bug Report** / 機能: **Feature Request** / Node: **Node Request**
2. `main` から切ったブランチで作業する
   - 例: `feat/<短い説明>`, `fix/<短い説明>`, `docs/<短い説明>`
3. [Pull Request テンプレート](PULL_REQUEST_TEMPLATE.md) に沿って Pull Request を作成する
4. レビュー・CI を通過後、メンテナーがマージする（マージはメンテナーが行います）

## リポジトリと責務

| リポジトリ | 責務 |
| :--- | :--- |
| `.github` | Org プロフィール（`profile/README.md`）、共通の Issue / PR テンプレート・方針文書、`docs/` の共通規約 |
| `suzumemcp` | 総合案内・配布／リリースアーキテクチャ（`docs/architecture.md`）・統合リリース（Stable / PreRelease） |
| `server` | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| `suzume-node-protocol` | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| `nodes` | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| `consoles` | 管理コンソールのカタログ — `console-web` と `console-cli` |
| `console-web` | 管理者 WebUI / PWA（Console Profile） |
| `console-cli` | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| `suzumemcp.github.io` | LP・ドキュメントサイト・自動更新 JSON（`/update/*.json`）・GitHub Pages |
| `apt` | Debian/Ubuntu 向け APT メタデータと公開鍵（`gh-pages` ブランチ） |
| `rpm` | Fedora/RHEL 向け DNF/RPM メタデータと公開鍵（`gh-pages` ブランチ） |

## リリース階層のルール

変更がどのリリース階層に載るかを意識してください。

1. **Stable** — `SuzumeMCP/suzumemcp` の通常 Release（例 `v1.0.0`）。全コンポーネントの整合が取れた正式版
2. **PreRelease** — `SuzumeMCP/suzumemcp` の Pre-release（例 `v1.1.0-rc.1`）。先行統合ビルド
3. **Alpha / Nightly** — 各個別リポジトリ（`server` / `console-web` など）の Releases（例 `v1.1.0-alpha.1`）。自動更新やパッケージリポジトリには流しません

## コミット・PR の作法

- 変更は目的ごとに小さく分ける
- コミットメッセージ・PR タイトルは、何をしたかが分かる簡潔な英語または日本語で
- 動作変更にはテスト・確認手順を添える
- 仕様に関わる変更は `server/docs/`（設計・API の正本）・`suzumemcp/docs/architecture.md`（配布・リリースアーキテクチャ）・`.github/docs/`（Org 共通規約）を同時に更新する。互換性ルールは `server/docs/suzumemcp-compatibility.md` を参照
- シークレット・トークン・個人情報をコミットしない
- 生成物・バイナリはコミットせず、Releases に添付する

## Developer Certificate of Origin（DCO 1.1）への同意 — 必須

Pull Request 内の **すべてのコミット** に、**Developer Certificate of Origin（DCO）バージョン 1.1** に基づく署名（サインオフ）が必要です。コミットメッセージの末尾（トレーラー）に次の行を追加します。

```
Signed-off-by: Your Name <you@example.com>
```

- `git commit -s`（または `git commit --signoff`）で自動的に付与できます。
- 名前とメールアドレスは貢献した本人を示すもので、`Signed-off-by:` はコミットの作成者情報と一致させてください。
- 既存コミットに署名を付け忘れた場合は、`git commit --amend -s`（直前のコミット）や `git rebase --signoff HEAD~<n>`（複数コミット）で付け直し、ブランチを force-push してください。
- すべてのコミットに署名がない Pull Request はマージできません。
- [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md) のチェックリストで、DCO 署名と Apache License 2.0 への同意を確認します。

DCO 1.1 の全文は上の英語セクション（"Developer Certificate of Origin 1.1 (verbatim)"）を参照してください。要約すると、次のことを証明するものです:

- (a) 貢献は自分が作成した（全部または一部）か、ファイルに示されたオープンソースライセンスで提出する権利がある
- (b) 既存のオープンソースの成果物に基づく場合は、適切なライセンスの下でその変更を提出する権利がある
- (c) 他人から提供された場合は、(a)〜(c) を証明した人から受け取り、自分で変更していない
- (d) このプロジェクトと貢献は公開され、自分の署名を含む貢献の記録が保持・再配布されることに同意する

原文: <https://developercertificate.org/>

## 投稿した内容の扱い

コントリビューションを投稿した時点で、その内容が **Apache License 2.0**（Copyright 2026 SuzumeMCP Contributors）の下で公開されることに同意したものとみなします。ライセンス第5条のとおり、明示的に別の定めをしない限り、あなたがこの作品に含めるために意図的に提出した貢献は、追加の条件なしに Apache License 2.0 の条件の下で提供されます。

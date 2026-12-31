# SuzumeMCP 共通規約（`CONVENTIONS.md`）

更新日: 2026-12-31  
配置先: `SuzumeMCP/.github/docs/CONVENTIONS.md`

## 1. 署名鍵の分離と保管ルール

用途ごとに**必ず別鍵**を使用し、共用しない。

| 鍵の種別 | アルゴリズム | 用途 | 保管場所・署名方式 |
| --- | --- | --- | --- |
| **プロトコル契約鍵（SNP 鍵）** | Ed25519 | `suzume-node-protocol` の契約 JSON / SPEC / `disabled[]` キルスイッチ | **オフライン保管・手動署名**（暗号化 USB 2 箇所＋PW マネージャー退避。CI Secrets に置かない） |
| **製品リリース鍵** | Ed25519 | `suzumemcp` / `server` / `console-cli` / `node-*` バイナリ・`SHA256SUMS.txt` | **GitHub Actions `release` Environment Secrets ＋ Required Reviewers 承認** |
| **APT / RPM 署名鍵** | OpenPGP | `apt` / `rpm` リポジトリメタデータ（`gpg.key`） | オフライン主鍵＋CI 用副鍵。公開鍵を `https://suzumemcp.dttjp.com/apt/gpg.key`・`https://suzumemcp.dttjp.com/rpm/gpg.key`（各リポジトリの `gh-pages` ルート）に同一配置（初回リリース時に配置） |
| **ブレイクグラス予備鍵** | Ed25519 | 主鍵（SNP / 製品リリース）漏えい時の緊急失効署名専用 | **完全オフライン退避**。公開鍵をクライアントに 2 鍵目として事前埋め込み |
| **端末認証鍵（Console / Node）** | **ECDSA P-256** (`ecdsa-p256-sha256` / `ES256`) | `/node/v0`・`/console/v0` の RFC 9421 署名・DPoP | 各端末 OS キーストア（秘密鍵は端末外へ出さない） |

## 2. 鍵メタデータ・ローテーション・緊急失効

- **メタデータ**: 各公開鍵に `key_id`（`sha256:<PEM bytes hex>`）、`purpose`、`alg`、`created_at`、`not_after`（契約鍵 3 年 / 製品鍵 1〜2 年 / GPG 2 年目安）、`status`（`active` / `next` / `retired` / `revoked`）を管理。
- **ローテーション**: 現行 `active` 鍵で署名したマニフェスト／バンドルで `next` 鍵を公開し、**最低 90 日（または 1〜2 マイナーリリース）の二重署名期間**を経て切り替える。
- **緊急失効（fail-closed）**:
  - 操作・スイート単位の停止は SNP `disabled[]` ＋ `NP_AUT205`。
  - 鍵漏えい時は、事前埋め込みの**ブレイクグラス 2 鍵目**で `revoked_key_ids[]` を含む緊急バンドルを署名発行し、クライアントで旧鍵を即時拒否する。
- **検証側の pin 規則**:
  - ビルド時埋め込みの `PinnedKeys[]`（`active` + `recovery`/`next`）のみを信頼する。`/.well-known/*` から公開鍵を自動信頼しない。
  - **`PinnedKeys[]` を信頼し、`ProtocolMajor == 0 && ProtocolMinor >= 2` を許容する。**
  - 検証済みの `(protocol_major, protocol_minor, spec_patch)` を永続化し、ダウングレード（ロールバック攻撃）を拒否する。

## 3. チェックサム・署名検証の統一

- **配布リリース正本**: **`SHA256SUMS.txt`（`./` なしの相対パス、`sha256sum -c` 互換）＋ `SHA256SUMS.txt.sig`（Ed25519 分離署名）**。
- **ローカル／レビュー用 ZIP**: `MANIFEST.sha256`（配布リリースの正本とは用途を明確に分離）。
- **検証順序**: ① `SHA256SUMS.txt.sig` をピン留め鍵で検証 → ② `SHA256SUMS.txt` の全行ハッシュを照合 → ③ 個別 `.sig` があれば照合 → ④ パース・バージョン互換・`revoked_key_ids[]` / `disabled[]` 適用。
- **標準コマンド**:
  - `sha256sum -c SHA256SUMS.txt`
  - `openssl pkeyutl -verify -pubin -inkey <pub.pem> -rawin -in <file> -sigfile <file>.sig`

## 4. 自動更新メタデータ（`update/{stable,prerelease}.json`）

- **公開 URL**: `https://suzumemcp.dttjp.com/update/{stable,prerelease}.json`（`prerelease` チャンネル表現のため `releases/latest/download/` は使わない）。
- **手編集禁止**: `suzumemcp` Release 公開時に CI が `stable.json` / `prerelease.json`（＋ `.sig`）を自動生成して Pages 側へ同期する。
- **フィールド（実物の `update/*.json` に合わせる）**: `channel`（`stable` / `prerelease`）, `version`, `published_at`, `release_notes_url`, `assets`（キーは配布ターゲット。例: `linux-amd64` / `linux-arm64` / `windows-amd64` / `android`、各値は `{ "url", "sha256" }`）。未リリース時は `version: "0.0.0"`, `published_at: null`, `assets: {}`, `status: "no_release_yet"` のプレースホルダを置く。
- クライアントは `update/*.json` を未信頼ポインタとして扱い、参照先 `release-manifest.json.sig` を必ずピン留め鍵で検証する。

## 5. 互換性ルール（要約）

正本は [`server/docs/suzumemcp-compatibility.md`](https://github.com/SuzumeMCP/server/blob/main/docs/suzumemcp-compatibility.md)。要点のみここに置く。

- 追加（項目・イベント・選択肢・フィールド）は互換。読み手は未知の項目・イベント・選択肢を無視する。
- 削除・改名・型や意味の変更・必須項目の省略は破壊的変更。
- 廃止は新旧併存＋非推奨告知（`Deprecation` / `Sunset` ヘッダ、Profile の `status: "deprecated"` と `deprecated_at` / `sunset_at`）を経てから削除する。緊急のセキュリティ対応は例外。
- 非推奨の予告は `status: "deprecated"`（`deprecated_at` 到達）時点から全レスポンスに付与する（RFC 9745 / RFC 8594）。
- 0.x の間は破壊的変更があり得る。
- 古いネイティブアプリ（Console 向け Android / iOS 等）のサポート期間は廃止告知から 6 か月以上。
- プロトコル別方針（MCP / SNP / Board / Console）と `GET /api/v0/meta` の `api_version`・`features` 確認、イベント・フックは同文書の §3〜§5 を参照。

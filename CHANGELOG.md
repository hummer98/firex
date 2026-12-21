# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.2] - 2026-12-21

### Changed
- 依存を更新（#45）: firebase-admin 14.7.0、@modelcontextprotocol/sdk 1.32.3、cosmiconfig 9.0.2
- 開発時だけ: typescript-eslint 8.76.0（#45）、@types/node を Node 22 系に（#44）。Dependabot はメジャー更新の PR を開かないようにした（セキュリティ更新は対象外、#44）

## [0.10.1] - 2026-12-17

### Fixed
- **`--credential-path`（設定の `credentialPath`）を指定すると、必ず認証エラーになっていた問題を修正**（#40）
  - CLI が読み込む ESM ビルドの中で `require()` を使っていたため、`Dynamic require of "..." is not supported` で失敗していた
  - 鍵ファイルを `fs` で読むようにし、相対パスは今のフォルダから解決するようにした（MCP サーバーも同じ処理を使う）

### Security
- firebase-admin を 13 から 14 に更新（#41）。@google-cloud/firestore 9 になり、uuid の advisory（GHSA-w5hq-g745-h8pq）が消えた。firex の使い方は変わらない
- date-fns・@date-fns/tz・yaml を更新（#29）
- 開発時だけ: ESLint 10 と typescript-eslint 8（flat config）に移行（#42）。GitHub Actions を更新（#28）

## [0.10.0] - 2026-12-13

### Changed
- **BREAKING: Node.js 22 以上が必須になりました**
  - `engines.node` を `>=18.0.0` から `>=22.0.0` に変更。`firex doctor` の最低バージョン判定も 22.0.0 に
  - Node.js 18 / 20 はどちらもサポートが終了しています。テストは Node.js 22 / 24 で実行しています

### Security
- `npm audit fix` で依存を更新（critical 4 件・high 19 件などを解消。メジャーな上げ方が要らない範囲）
- vitest / @vitest/coverage-v8 を 4.1.12 に更新（GHSA-82fw-gwwq-j7x9、開発時だけ）
- Dependabot（npm と GitHub Actions、毎週）を設定

### Fixed
- CI が一度も通っていなかった問題を修正（lockfile を npm 10 が受け付けない、ESLint の設定ファイルが無い、vitest に `--run` が 2 回渡る）

## [0.9.2] - 2026-07-09

### Fixed
- **`delete`: 非対話実行で `-y` を省くと何も削除せず正常終了していた問題を修正**（Issue #4）
  - stdout が TTY でない状態（`execSync` 経由の非対話実行やパイプ）で `-y`/`--yes` を省略すると、確認プロンプトを表示できないまま何も削除せず exit 0 で終了していた
  - 非対話実行時に `-y` がない場合は明示的なエラーで exit 非0 にするよう変更。silent no-op による見えない失敗を防止
- **`delete --recursive` がドキュメントパスを受け付けない問題を修正**（Issue #5）
  - `--recursive` はこれまでコレクションパスにのみ許可されており、ドキュメント配下のサブコレクションを含めて削除するには呼び出し側が個々のサブコレクション名を列挙する必要があった
  - firebase-admin の `recursiveDelete()` はドキュメント参照も受け付けるため、CLI 側の人工的な制限を撤廃し、ドキュメントパス + `--recursive` でサブコレクション込みの削除に対応
- **`list --format json` が空コレクションで有効な JSON を出力しない問題を修正**（Issue #6）
  - 空コレクションに対して `--format json` を指定しても、出力なし（`--quiet` 時）またはテキストメッセージ（`--quiet` なし時）になり、`jq` や `JSON.parse` で扱えなかった
  - 空コレクションでも `--format json` 指定時は `[]` を出力するようにし、JSON 出力の契約を非空時と統一

## [0.9.1] - 2026-04-26

### Fixed
- **プラグイン配布物から壊れた `.mcp.json` を除去**
  - v0.8.0 / v0.9.0 のプラグインに、メンテナのローカル絶対パス
    (`/Users/yamamoto/git/firex/bin/run.js`) を含む `.mcp.json` が混入していた
  - その結果、プラグインを `/plugin install firex` で導入したユーザーの
    MCP サーバーが起動しないか、別マシンの絶対パスを参照する状態になっていた
  - リポジトリから `.mcp.json` を削除し、`.gitignore` で開発者個別の
    プロジェクト設定として扱うようにした
  - プラグインから MCP サーバーを利用したい場合は SKILL.md / README に
    記載されている `claude mcp add firex -- npx @hummer98/firex mcp` で
    手動登録する

## [0.9.0] - 2026-04-26

### Changed
- **`firex list` の出力にデフォルトで `_metadata` を同梱**
  - 各ドキュメントに `id` / `path` / Firestore タイムスタンプを含む `_metadata` フィールドが付与される
  - `get` コマンドや `list --watch` モードと挙動を統一（従来 `list` のみメタデータ非同梱で不揃いだった）
  - 既存の `_metadata` 不要なフィールド名へのアクセス（`d.name` 等）は影響なし

### Added
- **`--no-metadata` フラグ**を `firex list` に追加。データフィールドのみが必要な場合に `_metadata` を出力から除外できる

## [0.8.0] - 2026-04-25

### Added
- **Named database support** (Issue #3): Firestore の `(default)` 以外のデータベースに `--database-id` / `.firex.yaml` の `databaseId` / プロファイル経由で接続可能に
- **Claude Code plugin distribution**: `/plugin marketplace add hummer98/firex` で `firex` スキル一式を配布可能に。SKILL.md は `npx @hummer98/firex` 前提で Firestore 操作 / MCP 連携の使い方を案内

## [0.7.8] - 2026-02-27

### Changed
- MCPツールのdescriptionで`$timestampValue`の説明を改善
  - Firestore Timestamp型として保存されることを明記
  - ラッパーなしの日付文字列はstring型として保存される旨を追記

## [0.7.7] - 2026-02-25

### Changed
- MCPサーバーのFirebase Appをプロジェクト別にプーリングするように改善
  - 従来は単一インスタンスのみキャッシュし、プロジェクト切り替え時に毎回再初期化が発生していた
  - 一度接続したプロジェクトのインスタンスを保持し、切り替え時の再初期化コストを削減

## [0.7.6] - 2026-02-18

### Added
- **`$timestampValue` syntax support** in set/update commands and MCP tools
  - ISO 8601文字列を指定してFirestore Timestampとして保存可能
  - Example: `firex set events/event1 '{"startAt": {"$timestampValue": "2025-06-01T09:00:00Z"}}'`
  - タイムゾーンオフセット付きISO文字列にも対応（例: `2025-02-18T21:00:00+09:00`）
  - 既存の`$fieldValue`構文（serverTimestamp等）と併用可能
  - ネストされたオブジェクト・配列内でも使用可能
  - 無効な日時文字列に対するバリデーションとエラーメッセージ（日英対応）

### Fixed
- MCP E2Eテストの並行実行時タイムアウトを修正

## [0.7.5] - 2026-02-13

### Fixed
- MCPサーバーでFirebase初期化後の接続検証失敗時に`[DEFAULT]`アプリが残存し、以降のリトライがすべて失敗するバグを修正

## [0.7.4] - 2026-01-27

### Fixed
- `--credential-path`フラグが`GOOGLE_APPLICATION_CREDENTIALS`環境変数を誤って読み込んでいた問題を修正

## [0.7.3] - 2026-01-27

### Fixed
- `GOOGLE_APPLICATION_CREDENTIALS`がADCユーザークレデンシャル（`authorized_user`タイプ）を指している場合に認証エラーになる問題を修正

## [0.7.2] - 2026-01-26

### Fixed
- MCP設定のエントリーポイントを`bin/run.js`に修正

### Changed
- MCPサーバーをリクエスト時認証に変更（起動時認証から変更）

## [0.7.1] - 2026-01-21

### Fixed
- `doctor` command `--project-id` option not working correctly

## [0.7.0] - 2026-01-02

### Added
- **FieldValue syntax support** in set/update commands
  - `serverTimestamp`: Server-side timestamp
  - `increment`: Atomic increment/decrement
  - `arrayUnion`: Add elements to array (duplicates ignored)
  - `arrayRemove`: Remove elements from array
  - `delete`: Delete a field from document
  - Example: `firex set users/user1 '{"createdAt": {"$fieldValue": "serverTimestamp"}}'`
  - Example: `firex update posts/post1 '{"viewCount": {"$fieldValue": "increment", "operand": 1}}'`

### Changed
- **Full i18n coverage** for error messages and diagnostics
  - Error handler messages (auth, config, firestore, validation)
  - Doctor service progress messages
  - Checker modules (environment, firebase, config, build)
  - All messages now support English and Japanese based on system locale

### Docs
- Added FieldValue usage examples to `examples` command

## [0.6.1] - 2025-12-22

### Fixed
- TZ environment variable support for timestamp formatting

## [0.6.0] - 2025-12-22

### Added
- Timestamp display format options (`--timestamp-format`)
  - `iso`: ISO 8601 format (default)
  - `locale`: Locale-aware format
  - `relative`: Relative time (e.g., "2 hours ago")
  - `unix`: Unix timestamp in seconds
  - `unix-ms`: Unix timestamp in milliseconds

## [0.5.0] - 2025-12-20

### Added
- `doctor` command for environment diagnostics
  - Node.js version check (requires 18.0.0+)
  - Firebase CLI installation check
  - Authentication validation (ADC or Service Account)
  - Firestore API and access verification
  - Config file syntax and schema validation
  - Build status check (development mode)
  - Emulator connection test
  - `--json` flag for CI/CD integration
  - `--verbose` flag for detailed logs

### Docs
- Added CI/CD Integration guide

## [0.4.0] - 2025-12-20

### Added
- TOON (Token-Optimized Object Notation) output format support (`--format toon`)
- Bug fix workflow commands for .kiro specs (`/kiro:bug-*`)
- Root collection listing when `list` command is executed without path argument

### Changed
- Banner image text updated to "firex mcp"
- README: MCP commands updated to npx format with table of contents

### Docs
- Added Zenn article introducing firex
- Documented Firebase Admin SDK standard environment variable support

## [0.3.0] - 2025-12-19

### Added
- MCP Server mode for Claude integration (`firex mcp`)

## [0.2.1] - 2025-12-19

### Fixed
- Read version dynamically from package.json instead of hardcoding

## [0.2.0] - 2025-12-19

### Added
- `collections` command for listing root collections and subcollections
- `--json`, `--yaml`, `--table` flags as aliases for `--format` option
- `--quiet` option for `get` and `list` commands to suppress headers

### Changed
- Package renamed to `@hummer98/firex` for npm publish

### Fixed
- Add `--run` flag to vitest for CI compatibility

## [0.1.1] - 2025-12-18

### Added
- Internationalization (i18n) support for CLI help and messages
- Locale detection based on LANG, LC_ALL, LC_MESSAGES environment variables
- Japanese translations for all commands, flags, and runtime messages
- English translations as default fallback

### Changed
- All command descriptions now use localized messages
- Examples command dynamically generates localized usage examples

## [0.1.0] - 2025-12-18

### Added
- Initial release of firex CLI
- **Document operations**
  - `get` - Retrieve and display Firestore documents
  - `set` - Create or overwrite documents with JSON data
  - `update` - Partial update documents (alias for `set --merge`)
  - `delete` - Delete documents with confirmation prompt
- **Collection operations**
  - `list` - List documents with query support (where, order-by, limit)
  - Recursive collection deletion with `--recursive` flag
- **Batch operations**
  - `export` - Export collections to JSON files
  - `import` - Import data from JSON files with batch processing
  - Subcollection support for export
  - Progress indicators for long-running operations
- **Real-time monitoring**
  - `--watch` flag for get and list commands
  - `--show-initial` flag to display initial data
- **Output formats**
  - JSON (default), YAML, and table formats
  - `--format` flag for all commands
- **Configuration**
  - Configuration file support (`.firex.yaml`, `firex.config.js`, etc.)
  - Profile support for multiple environments
  - CLI flags, environment variables, and config file precedence
- **Authentication**
  - Firebase Admin SDK authentication
  - Service account key file support
  - Application Default Credentials (ADC) support
  - Firestore Emulator support via `FIRESTORE_EMULATOR_HOST`
- **Developer experience**
  - oclif framework integration for CLI routing
  - `examples` command for usage reference
  - `config` command to display current settings
  - Comprehensive error messages with help suggestions

### Security
- Service account key path masking in logs
- API key and OAuth token masking
- Secure file permission recommendations

[Unreleased]: https://github.com/hummer98/firex/compare/v0.10.2...HEAD
[0.10.2]: https://github.com/hummer98/firex/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/hummer98/firex/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/hummer98/firex/compare/v0.9.2...v0.10.0
[0.9.2]: https://github.com/hummer98/firex/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/hummer98/firex/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/hummer98/firex/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/hummer98/firex/compare/v0.7.8...v0.8.0
[0.7.8]: https://github.com/hummer98/firex/compare/v0.7.7...v0.7.8
[0.7.7]: https://github.com/hummer98/firex/compare/v0.7.6...v0.7.7
[0.7.6]: https://github.com/hummer98/firex/compare/v0.7.5...v0.7.6
[0.7.5]: https://github.com/hummer98/firex/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/hummer98/firex/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/hummer98/firex/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/hummer98/firex/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/hummer98/firex/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/hummer98/firex/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/hummer98/firex/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/hummer98/firex/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/hummer98/firex/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/hummer98/firex/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/hummer98/firex/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/hummer98/firex/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/hummer98/firex/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/hummer98/firex/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/hummer98/firex/releases/tag/v0.1.0

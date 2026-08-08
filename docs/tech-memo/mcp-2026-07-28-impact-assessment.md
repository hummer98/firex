# MCP 2026-07-28 仕様アップデートの firex への影響調査

調査日: 2026-08-07
対象: firex v0.9.2 (`src/mcp/`, `src/commands/mcp.ts`)

## 結論（先に要約）

**緊急の改修は不要。ただし中期的に SDK v2 (`@modelcontextprotocol/server`) への移行が必要。**

- 2026-07-28 仕様の中核である「ステートレス化」の破壊的変更は、主に **Streamable HTTP トランスポートとセッション管理**に関するもの。firex は **stdio 専用・セッション状態なし・認証なし**であり、設計上この破壊的変更の影響を受けない。
- 実際の移行コストは「仕様変更への追随」ではなく「**SDK v1 → v2 の API 破壊的変更**」がほぼ全てになる。
- v1 系 (`@modelcontextprotocol/sdk`) は v2 リリース (2026-07-27) 後**最低 6 ヶ月**はバグ修正・セキュリティ修正が継続されるため、2027 年 1 月頃までは現状維持でも安全。

## 1. 仕様側で起きたこと

### バージョン推移

| リビジョン | 位置づけ |
|---|---|
| 2025-11-25 | 前版。SDK v1 系 (1.29.0 / 1.30.0) の `LATEST_PROTOCOL_VERSION` |
| **2026-07-28** | 最新版。「authorization 追加以来もっとも大きな変更」 |

### 2026-07-28 の主な変更点

1. **ステートレスコア（最重要）**
   - `initialize` / `notifications/initialized` ハンドシェイクを廃止。
   - プロトコルレベルのセッションと Streamable HTTP の `Mcp-Session-Id` ヘッダを削除。
   - プロトコルバージョンとクライアント capability は、各リクエストの `_meta`
     (`io.modelcontextprotocol/protocolVersion` / `io.modelcontextprotocol/clientCapabilities`) で毎回搬送される。
2. **list 系エンドポイントの非接続依存化**
   - `tools/list` / `resources/list` / `prompts/list` は接続ごとに内容が変わってはならない。
   - 呼び出し間の状態が必要な場合は、サーバが発行するハンドルを通常のツール引数として渡す方式に。
   - 結果に `ttlMs` / `cacheScope` のキャッシュヒントを付与可能。
3. **Multi Round-Trip Requests** — 接続を保持したままにせず、ツール実行の途中でユーザ入力を要求できる。
4. **ヘッダベースルーティング** — `Mcp-Method` / `Mcp-Name` によりボディを解析せずルーティング可能（HTTP のみ）。
5. **認可の強化** — OAuth / OpenID Connect のデプロイ実態への接近。
6. **拡張フレームワークの正式化** — Tasks 拡張（長時間処理）、MCP Apps（サーバ側 UI）など。
7. **機能ライフサイクル / 非推奨ポリシーの制定** — Active / Deprecated / Removed の 3 状態、最低 12 ヶ月の非推奨期間。

### サーバ実装者に求められること（仕様側）

- `initialize` / `Mcp-Session-Id` / 接続レベル状態への依存の棚卸し。
- `initialize` でやっていた初期化（キャッシュ暖機、テナント設定読み込み、上流接続開始など）を、
  プロセス起動時 or 初回利用時の遅延初期化 or 認証済みリクエスト状態へ移す。
- クライアント情報・capability が毎リクエストの `_meta` で来ることへの対応。

## 2. SDK 側で起きたこと（TypeScript）

| パッケージ | 最新 | 対応プロトコル |
|---|---|---|
| `@modelcontextprotocol/sdk` (v1 モノリシック) | 1.30.0 (2026-07-27) | 〜 **2025-11-25** まで（2026-07-28 は非対応） |
| `@modelcontextprotocol/server` / `client` / `core` (v2 分割) | 2.0.0 | **2026-07-28**（+ 2025 系のレガシー互換） |

検証で確認した v2 の事実（パッケージ実体を取得して確認）:

- `@modelcontextprotocol/server@2.0.0` は `2026-07-28` と `2025-11-25` の両方の文字列を保持し、**新旧両世代を 1 プロセスで serve できる**。
- stdio 用に `serveStdio(factory, { legacy: 'serve' | 'reject' })` が追加。
  `legacy: 'serve'`（デフォルト）なら、2025 世代の `initialize` で開始した接続は従来どおりのハンドシェイクで処理され、
  同じファクトリから 1 インスタンスが接続にピン留めされる。**旧クライアントとの互換は SDK が吸収する。**
- `StdioServerTransport` は v2 にも存在し、シグネチャもほぼ同一。
- **`McpServer.tool()` は v2 で削除された**（v1 では `@deprecated` だった）。`registerTool(name, config, cb)` のみ。
  `registerTool` は `inputSchema` に ZodRawShape（zod フィールドのオブジェクト）を渡すレガシー形式のオーバーロードを維持しているため、
  firex の既存スキーマ定義はそのまま流用できる。
- `engines: node >= 20`、`zod: ^4.2.0` に依存。

## 3. firex の現状と影響分析

### 現状

- `src/mcp/server.ts`: `McpServer` + `StdioServerTransport` のみ。**HTTP トランスポート未使用**。
- `package.json`: `@modelcontextprotocol/sdk: ^1.25.1`（lock は 1.29.0 = プロトコル 2025-11-25）。
- ツール登録は 8 本すべて `server.tool(name, description, schema, cb)`（v1 で非推奨、v2 で削除）。
- 認証は初回ツール呼び出し時の遅延初期化（`FirestoreManager`）。接続単位の状態を持たない。
- `projectId` / `databaseId` はツール引数として毎回受け取る設計。

### 影響評価

| 仕様変更 | firex への影響 | 理由 |
|---|---|---|
| ステートレス化 / `initialize` 廃止 | **なし** | ハンドシェイクは SDK が処理。firex 側に `initialize` フックも接続状態もない |
| `Mcp-Session-Id` 削除 | **なし** | HTTP トランスポート未使用 |
| list 結果の接続非依存化 | **なし** | 8 ツールは静的登録。接続ごとに `tools/list` が変わらない |
| `_meta` によるバージョン/capability 搬送 | **なし** | firex は capability 分岐をしていない |
| 認可の強化 | **なし** | ローカル stdio、OAuth 非使用 |
| ヘッダベースルーティング / キャッシュヒント | なし（任意最適化） | HTTP のみ |
| Tasks / MCP Apps 拡張 | なし（将来の任意採用） | `export` / `import` の長時間化対応で将来検討余地あり |
| **SDK v2 の API 破壊的変更** | **あり（唯一の実作業）** | `server.tool()` 削除、パッケージ分割、Node >= 20 |

**要するに** firex の設計（stdio・ステートレス・引数で全コンテキストを受け取る遅延認証）は、
2026-07-28 が目指す方向と偶然にも既に一致している。仕様追随のための設計変更は発生しない。

## 4. 判断と推奨アクション

### 今やる（低コスト・v1 のままで完結、v2 移行の地ならしになる）

1. `server.tool(...)` → `server.registerTool(name, { description, inputSchema }, cb)` へ 8 ツールを書き換え。
   v1 でも `registerTool` は利用可能なので、v2 移行前に単独 PR として実施でき、移行時の差分を最小化できる。
2. `package.json` の `@modelcontextprotocol/sdk` を `^1.30.0` に更新（プロトコル 2025-11-25 対応の最新を明示）。
3. E2E テスト (`src/e2e/mcp-server-e2e.test.ts`) が `protocolVersion: '2024-11-05'` 固定になっている点を確認。
   現行 SDK では引き続きサポートされるが、ネゴシエーション対象を明示的に増やしておくとよい。

### 中期（目安: 2026 年内、遅くとも v1 サポート終了の 2027 年 1 月頃まで）

SDK v2 への移行。作業項目:

1. 依存差し替え: `@modelcontextprotocol/sdk` → `@modelcontextprotocol/server`。
2. import 変更: `@modelcontextprotocol/sdk/server/mcp.js` → `@modelcontextprotocol/server`、
   stdio は `@modelcontextprotocol/server/stdio`。
3. `startMcpServer` を `serveStdio(factory)` ベースへ。ファクトリ内で `McpServer` 生成 + `registerTools`。
   `legacy: 'serve'`（デフォルト）で旧クライアントとの互換を維持。
   ※ ファクトリは接続ごとに呼ばれうるため、`FirestoreManager` はファクトリ外（プロセス単位）で生成し共有する。
4. `engines.node` を `>=20.0.0` へ引き上げ（Node 18 は既に EOL）。
5. E2E テストに 2026-07-28 世代（`initialize` なしでいきなり `tools/list` / `tools/call`）のケースを追加。
6. `zod` は既に `^4.2.1` のため対応不要。ESM 構成も互換。

見積り: 8 ツール + サーバ起動部 + E2E の改修で、機能追加を伴わなければ小〜中規模。ロジック本体（`FirestoreOps` 等）には一切手が入らない。

### やらない

- Tasks / MCP Apps 拡張の採用（現時点で必要性なし。`export` / `import` が長時間化して問題になった時点で再検討）。
- HTTP トランスポート対応（ローカル CLI ツールという位置づけと合致しない）。

## 5. 性能面の差（コンテキスト量・レイテンシ）

### 結論: 仕様/SDK の更新では **LLM のコンテキストは 1 バイトも減らない**

2026-07-28 のキャッシュ関連機能（list 結果の `ttlMs` / `cacheScope`）は、
**クライアント⇔サーバ間で `tools/list` を再取得しないためのトランスポート層の最適化**であり、
モデルのプロンプトに注入されるツール定義そのものは変わらない。
ツール定義の `Tool` 形状（`name` / `description` / `inputSchema`）は v1 と v2 で同一。

### 実測値（firex v0.9.2 / ビルド後の `tools/list` 応答）

| 項目 | 実測 |
|---|---|
| `tools/list` 応答全体 | 9,474 B |
| ツール定義 8 本の合計 | 9,420 B ≒ **約 2,350 トークン** |
| うち共通パラメータの重複分 | 2,806 B（**全体の 29.8%**） |

ツール別の内訳（バイト）:

```
   909  firestore_get          desc   41 / schema  772
  1720  firestore_list         desc   90 / schema 1533
  1709  firestore_set          desc  398 / schema 1211
  1592  firestore_update       desc  384 / schema 1105
   819  firestore_delete       desc   84 / schema  636
   765  firestore_collections  desc  116 / schema  545
   830  firestore_export       desc   52 / schema  679
  1076  firestore_import       desc   44 / schema  933
```

重複の内訳: `projectId` ×8 = 760 B、`databaseId` ×8 = 792 B、`format` ×8 = 816 B、
`timezone` / `dateFormat` / `rawOutput` ×2 = 438 B。

つまり **コンテキストを減らしたいなら、仕様移行ではなく firex 側のツール定義の設計**が効く。

### レイテンシ（ステートレス化の効果）

stdio 実測:

| 項目 | 実測 |
|---|---|
| プロセス起動 → サーバ ready | 約 1,670 ms |
| `initialize` の往復 | **約 7 ms** |

ステートレス化で削減できるのはこの `initialize` 往復（+ `notifications/initialized`）のみで、
**起動コスト全体の 0.5% 未満**。ローカル stdio では体感差はない。
ステートレス化の性能上の狙いは HTTP のセッションアフィニティ排除と水平スケールであり、
firex のようなローカル CLI には利得がない。

### 出力側（実際に効くレバー）

コンテキスト消費はツール定義（約 2,350 トークン、セッション中一定）より、
**ツール実行結果**（`list` / `export` の返却データ）の方が支配的。ここは firex が既に持つ TOON が効く。

フラットなドキュメント 50 件での実測:

| 形式 | サイズ | 概算トークン |
|---|---|---|
| JSON (pretty) | 10,505 B | 約 2,630 |
| JSON (compact) | 7,804 B | 約 1,950 |
| **TOON** | **4,110 B** | **約 1,030**（pretty 比 **60.9% 削減**） |

ただし TOON の表形式圧縮が効くのは**均質でフラットな配列**の場合。
`{id, path, data:{...}}` のようなネスト構造のままだと削減率は 20% 程度まで落ちる（実測）。

### 性能面での推奨アクション（仕様移行とは独立に実施可能）

1. **`format` のデフォルトを `toon` に**、または `list` / `export` の大量返却時のみ TOON を既定にする。
   現状 8 ツールすべて `format` の既定値が `json`。最大 60% の出力トークン削減余地。
2. **ネスト構造のフラット化**を TOON 出力時に検討（表形式圧縮を効かせる）。
   現状のドキュメント表現では TOON の利得を活かしきれていない。
3. **ツール定義のスリム化**（約 2,350 トークンの 3 割が共通パラメータの重複）。
   `projectId` / `databaseId` / `format` の `description` を短縮するだけで数百トークン削減できる。
   例: `firestore_set` / `firestore_update` は `description` と `data` の `describe` に
   `$fieldValue` / `$timestampValue` の同じ説明文を重複記載しており、片方に集約できる。
4. 将来 SDK v2 に移行した場合、`export` / `import` を **Tasks 拡張**に載せると
   大きな結果本体をコンテキストに直接載せずハンドル経由で扱える余地がある（現時点では任意）。

※ トークン数はいずれもバイト数÷4 の概算。実際のトークナイザでは前後する。

## 6. 出典

- [Key Changes — MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [The 2026-07-28 Specification | MCP Blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- [The 2026 MCP Roadmap | MCP Blog](https://blog.modelcontextprotocol.io/posts/2026-mcp-roadmap/)
- [Model Context Protocol prepares to break with its stateful past | The Register](https://www.theregister.com/devops/2026/07/23/model-context-protocol-prepares-to-break-with-its-stateful-past/5276722)
- [MCP 2026-07-28: From Local Tool to Distributed Protocol | AAIF](https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate)
- [Migrate MCP Servers to Stateless Architecture | AAIF](https://aaif.io/blog/migrate-sessions-to-stateless-requests-with-mcp-2026-07-28)
- [The next generation of MCP | Cloudflare Blog](https://blog.cloudflare.com/mcp-v2/)
- [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) および npm 上の
  `@modelcontextprotocol/sdk@1.29.0/1.30.0`, `@modelcontextprotocol/server@2.0.0`, `@modelcontextprotocol/core@2.0.0`
  の実パッケージ（型定義・定数を直接検証）

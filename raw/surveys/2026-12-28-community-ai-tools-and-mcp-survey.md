# Community AI Tools, MCP & `llms.txt` Survey Snapshot (2026-12-28)

- **Survey Date**: 2026-12-28
- **Purpose**: 伺かコミュニティで整備されている AI 向けツール群（SSP 内蔵 MCP サーバー、ゴースト検索リモート MCP、ローカル実行版 `ukagaka-doc-mcp`、各公式ドキュメントの `llms.txt` エンドポイント）を一次確認し、本 Vault（`nanai-ukagaka-knowledge`）との役割分担を明確化するための不変スナップショットとして保存する。

## 1. SSP Built-in MCP Server & `mcp.exe` (SSP MCP Relay)

- **SSP ヘルプ（SSP 内蔵 MCP サーバー）**: `https://ssp.shillest.net/ukadoc/ssphelp/other.html#ssp%E5%86%85%E8%94%B5%E3%81%AEmcp%E3%82%B5%E3%83%BC%E3%83%90`（`about-mcp-exe.html` 内の一次リンクを確認）
- **SSP ヘルプ（`mcp.exe` 解説）**: `https://ssp.shillest.net/ukadoc/ssphelp/about-mcp-exe.html`（HTTP 200 OK） / ミラー: `https://ukatech.shillest.net/ukadoc-ssp/about-mcp-exe.html`（HTTP 200 OK）
- **確認した概要**:
  - SSP 本体付属の `(SSP フォルダ)\data\mcp.exe`（SSP MCP Relay）が、AI クライアント（Claude Desktop 等）の stdio MCP とローカル稼働中 SSP（`127.0.0.1:9801` の HTTP）の間を中継する。
  - AI クライアントが設定に従って起動する仕組みであり、インターネット通信は行わずローカル SSP のみと通信する。
  - ゴースト操作・さくらスクリプト実行・情報取得・ログ参照などの処理自体は SSP 本体が担う。

## 2. Remote MCP Endpoints (Streamable HTTP)

GET 送信時に HTTP 405（Method Not Allowed：POST 専用 Streamable HTTP エンドポイント稼働中）を確認：

- **`ukagaka-doc` リモート MCP**: `https://ssp.shillest.net/ukadoc/mcp`（既登録: `UKG-01-04` / `UKG-05-06`）
- **ゴースト検索用リモート MCP（ゴーストキャプターさくら）**: `https://buynowforsale.shillest.net/ghosts/mcp`（HTTP 405 確認。ゴースト検索サイト `UKG-06-02` 系の MCP エンドポイント）

## 3. Local / Self-Hosted `ukagaka-doc-mcp`

- **GitHub**: `https://github.com/finelagusaz/ukagaka-doc-mcp`（HTTP 200 OK）
- **確認した概要**:
  - UKADOC・SSP ヘルプ・YAYA docs・里々 docs・蒼空 Wiki・湊 docs・Pasta docs・華和梨 docs のスナップショットを同梱する MCP サーバー。
  - デフォルトの stdio モード（`npx ukagaka-doc-mcp`）では実行時に外部ネットワークへアクセスせずオフライン利用可能。`--http` オプションで Streamable HTTP（既定 `http://127.0.0.1:8951/mcp`、`POST /mcp`）でも起動可能。

## 4. Official Documentation `llms.txt` Endpoints

HTTP 200 OK で実在および本文を確認した `llms.txt`：

- `https://ukatech.shillest.net/ukadoc-spec/llms.txt`（HTTP 200 OK, 1,864 bytes）— UKADOC（SSP 公式仕様書）の 1 項目 1 ファイル Markdown 案内・探索ガイド。
- `https://ukatech.shillest.net/ukadoc-ssp/llms.txt`（HTTP 200 OK, 1,628 bytes）— SSP ヘルプの Markdown 構成案内。
- `https://ukatech.shillest.net/satori-docs/llms.txt`（HTTP 200 OK, 1,991 bytes）— 里々 docs 案内。
- `https://ukatech.shillest.net/kawari-docs/llms.txt`（HTTP 200 OK, 1,983 bytes）— 華和梨 docs 案内。
- `https://yaya-shiori.github.io/yaya-docs/llms.txt`（HTTP 200 OK, 2,227 bytes）— YAYA docs 案内。

（参考確認: `https://ekicyou.github.io/pasta/llms.txt` および `https://ukatech.shillest.net/metainfo-standard/llms.txt` は 2026-12-28 時点で HTTP 404 を確認。）

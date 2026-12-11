# courtbid

Taiwan court foreclosure-auction register reads, statutory calculators and guides, rebuilt. courtbid is a local forwarding client for the hosted MCP service at foreclosure-radar.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_auction_overview`** — 回傳 AI法拍雷達收錄的法拍案件概況：進行中與停拍件數、房屋／土地／動產件數、7 天與 30 天內開標件數、近期新上架，以及資料更新到什麼時候（司法院系統停機時會明講資料停更）。回答「現在有多少法拍」前先看這個。
- **`search_auctions`** — 依縣市、行政區、類型（房屋／土地／動產）、拍次、點交、開標日期範圍、法院、地址關鍵字、風險字樣排除、空屋、全部產權篩選進行中的法拍案件，最多 10 筆；每筆有地址、法院與案號、拍次、開標日、點交、公告風險字樣、使用分區與案件頁網址。不提供底價，也不能依價格篩選或排序（底價登入網站後查看）。
- **`get_auction_case`** — 用案件 id 或案件頁路徑查一案的公開資訊：標的物（地址／地號、面積、權利範圍、點交）、拍次與開標日、公告風險字樣（附判定依據）、公告載明的使用分區、承買資格限制、拍次變化記錄。底價、拍定價與官方公告 PDF 需登入網站查看，會在 locked_on_website 說明。 Required: `case`.
- **`get_district_overview`** — 查某縣市或某行政區進行中的法拍件數、房屋／土地／動產分布、最近開標日、30 天內開標件數、公告點交比例；不給縣市時列出各區件數。不含底價或行情。 Required: `county`.
- **`calc_price_cut_floor`** — 給第一拍的底價（你自己填的數字），算出二拍、三拍底價「依法不會低於」多少（強制執行法第 91、92 條：每次酌減不得逾 20%，所以二拍不低於 80%、三拍不低於 64%）；選填目前公告底價，可再算「下一次減價的最低可能」。這是法定下限不是預測，不查任何案件、不提供案件底價。 Required: `first_round_price_twd`.
- **`calc_payment_shortfall`** — 給得標價與已繳保證金（你自己填的數字），算尾款（得標價減保證金）；若逾期不繳，依強制執行法第 68-2 條試算「再拍賣價金低於原得標價加費用」的差額、保證金能不能抵、還欠多少。再拍賣價金與費用是你的假設（不給就回 100%／90%／80%／70% 對照），不是預測。 Required: `bid_price_twd`, `deposit_twd`.
- **`search_guides`** — 用問題或關鍵字檢索 AI法拍雷達的法拍知識庫（強制執行法、土地法等法條逐條核對）：點交與不點交、優先承買權、繳款期限與逾期差額、農地與原住民保留地誰不能買、公告怎麼讀等，回傳摘要、簡短回答、法規出處（全國法規資料庫）與查證日。 Required: `q`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/courtbid mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "courtbid": {
      "command": "npx",
      "args": ["-y", "@reneturcios/courtbid", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/courtbid
docker run --rm ghcr.io/cloudcorprecords/courtbid get_auction_overview '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
courtbid get_auction_overview '{}'
courtbid search_auctions '{}'
courtbid --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `COURTBID_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://foreclosure-radar.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so courtbid sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `courtbid error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 7 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.

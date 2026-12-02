# Bitunix Trading

**Futures base URL:** `https://fapi.bitunix.com` | **Spot base URL:** `https://openapi.bitunix.com` | **Symbols:** `BTCUSDT` (no separator — the same as the platform's canonical form) | **Errors:** HTTP 200 + `{"code": <non-zero>, "msg": ...}`

Bitunix USDT-M perpetuals (one-way and hedge position modes) plus a spot wallet. The official docs
are `https://www.bitunix.com/api-docs/futures/` and `https://www.bitunix.com/api-docs/spots/en_us/`;
the official SDK is `https://github.com/BitunixOfficial/open-api`.

Endpoints and fields come from the docs and the official SDK (read 2026-11-28); where they disagree
both forms are listed. Facts marked **measured** were checked on a live account (2026-11-28 – 12-02,
BTCUSDT, the minimum size, one-way and hedge, cross and isolated margin) — see Field-Verified
Lessons. On a Blave Agent machine use the shipped libs (below), never hand-written calls.

## Broker Attribution

**None.** Bitunix publishes no broker, channel or referral field for API orders, so nothing is sent.

## Authentication

**Credentials** (from `.env`): `BITUNIX_API_KEY`, `BITUNIX_SECRET_KEY`

Verify credentials before any private call. If missing — **STOP**.

**Key:** create it in the Bitunix app under API Management with the purpose **Trading API** and the
**Trade** permission; leave withdrawal off. A key created as "Bind Third-Party App" is read-only.
Up to 20 IP addresses can be bound per key; a machine on a home connection (the desktop app)
cannot bind a fixed one.

**Signature** (futures and spot alike), hex SHA-256 twice:

```
digest = SHA256(nonce + timestamp + api_key + queryParams + body)
sign   = SHA256(digest + secret_key)
```

- `queryParams`: GET parameters sorted by key, each key immediately followed by its value, no
  separators: `{"symbol": "BTCUSDT", "marginCoin": "USDT"}` → `marginCoinUSDTsymbolBTCUSDT`;
  booleans as `true` / `false`
- `body`: the JSON body exactly as sent, no spaces (`json.dumps(body, separators=(",", ":"))`) —
  serialize once and send that string
- `nonce`: a random string, at most 64 characters (32 hex characters works for both hosts)
- `timestamp`: milliseconds, within 60 s of the server's (`10011` otherwise). There is no
  server-time endpoint: the reply's `Date` header is close enough to correct a skew

**Headers:** `api-key`, `nonce`, `timestamp`, `sign`, `language: en-US`, `Content-Type: application/json`

```python
import hashlib, json, time, uuid, requests
from urllib.parse import quote

FAPI = "https://fapi.bitunix.com"

def bitunix(method, path, key, secret, params=None, host=FAPI):
    params = {k: v for k, v in (params or {}).items() if v is not None}
    wire = lambda v: ("true" if v else "false") if isinstance(v, bool) else str(v)
    query = "".join(f"{k}{wire(v)}" for k, v in sorted(params.items())) if method == "GET" else ""
    body = json.dumps(params, separators=(",", ":")) if method != "GET" and params else ""
    nonce, ts = uuid.uuid4().hex, str(int(time.time() * 1000))
    digest = hashlib.sha256(f"{nonce}{ts}{key}{query}{body}".encode()).hexdigest()
    sign = hashlib.sha256(f"{digest}{secret}".encode()).hexdigest()
    headers = {"api-key": key, "nonce": nonce, "timestamp": ts, "sign": sign,
               "language": "en-US", "Content-Type": "application/json"}
    url = host + path
    if method == "GET" and params:
        # sign the raw values, URL-encode only what goes on the wire (e.g. symbols=BTCUSDT,ETHUSDT)
        url += "?" + "&".join(f"{k}={quote(wire(v), safe='')}" for k, v in sorted(params.items()))
    r = requests.request(method, url, headers=headers, data=body or None, timeout=15)
    data = r.json()
    if str(data.get("code")) != "0":          # errors arrive as HTTP 200 with a non-zero code
        raise Exception(f"bitunix {path}: {data.get('code')} {data.get('msg')}")
    return data.get("data")
```

## Account Structure (all wallets)

| Wallet | Read | Holds | Notes |
|---|---|---|---|
| Futures (USDT-M) | `GET /api/v1/futures/account?marginCoin=USDT` (fapi) | USDT margin | **Orders trade from here — equity and sizing come from this wallet only** |
| Spot | `GET /api/spot/v1/user/account` (openapi) | every coin: `balance` + `balanceLocked` | Display only; deposits land here |
| Copy trading sub-accounts | futures CopyTrading section | lead-trading margin | Not read; a main-account key's position list includes sub-accounts unless `includeSubAccounts=false` |

Futures account fields: `available`, `frozen` (open orders), `margin` (positions), `transfer`
(withdrawable), `positionMode` (`ONE_WAY` / `HEDGE`), `crossUnrealizedPNL`,
`isolationUnrealizedPNL`, `bonus` (a futures coupon, not the user's money). The docs' example
returns the row inside a list, the SDK reads it as an object — accept both.

Equity = `available + frozen + margin + crossUnrealizedPNL + isolationUnrealizedPNL`.

**Transfer between wallets** (spot host): `POST /api/spot/v1/funds_transfer`
`{"type": "spot_futures" | "futures_spot", "coin": "USDT", "amount": "100"}` → transfer id.
Money deposited on-chain arrives in spot and must be moved to futures before it can margin an order.

**Position mode and margin mode** — both modes of each are supported:
- Position mode (`ONE_WAY` / `HEDGE`) is account-wide; read it before every order (side table below).
- Margin mode (`CROSS` / `ISOLATION`) is each pair's own account setting
  (`POST /api/v1/futures/account/change_margin_mode`; refused while the pair has a position or an
  order). An order carries no margin field and opens on the pair's mode. Do not switch a user's
  margin mode for them. On isolated margin a liquidation takes that position's margin only.
  Measured on both: orders, closes and TP/SL behave the same; the account row's `margin` includes
  the isolated position's margin, counted once.
- Leverage is the account's own setting and may differ by side (`longLeverage` / `shortLeverage`);
  `qty` is base coin, so sizing never depends on it.

## Market Data (public, no key)

| Purpose | Endpoint | Notes |
|---|---|---|
| Contracts | `GET /api/v1/futures/market/trading_pairs?symbols=BTCUSDT,ETHUSDT` | `minTradeVolume` (base), `basePrecision` (qty decimals), `quotePrecision` (price decimals), `symbolStatus` (`OPEN` / `CANCEL_ONLY` / `STOP`), `isApiSupported` (false = no API orders) |
| Mark / last | `GET /api/v1/futures/market/tickers?symbols=...` | `markPrice`, `lastPrice` — **no bid / ask** |
| Order book | `GET /api/v1/futures/market/depth?symbol=BTCUSDT&limit=1` | `limit` 1 / 5 / 15 / 50 / max; levels `[price, qty]` (numbers in the docs, strings in ccxt's fixtures) — **best bid / ask come from here** |
| Klines | `GET /api/v1/futures/market/kline?symbol=&interval=&endTime=&limit=` | see below |
| Funding | `GET /api/v1/futures/market/funding_rate?symbol=`, `/funding_rate/batch`, funding history | |

**Klines:** intervals `1m 5m 15m 30m 1h 2h 4h 6h 8h 12h 1d 3d 1w 1M` (no 3m); at most 200 a page;
page **backwards** with `endTime` (exclusive — the bar opening at `endTime` is not returned) and
`limit`; there is no `startTime` (removed 2026-10-27). `time` is the bar's OPEN time in ms; only
closed bars are returned; `type=MARK_PRICE` gives mark-price bars. **Until 2026-10-27 the history
query could skip bars in the middle of a range** — check every series for holes and ask for a hole
again before using it. Blave's `lib.data.fetch_bitunix_kline` does this.

Rate limits: market endpoints 10 req/s per IP; account / position reads 10–20 req/s per UID;
place order 20 req/s per UID. WebSocket: at most 5 messages a second per connection (PING
included) — more disconnects it, and an IP disconnected repeatedly may be blocked.

## Orders

`POST /api/v1/futures/trade/place_order`

| Field | Value |
|---|---|
| `symbol` | `BTCUSDT` |
| `qty` | **base coin**, floored to `basePrecision` decimals, ≥ `minTradeVolume` |
| `side` | `BUY` / `SELL` — see the side table |
| `tradeSide` | `OPEN` / `CLOSE` — hedge mode only |
| `positionId` | required with `tradeSide: CLOSE` |
| `orderType` | `MARKET` / `LIMIT` |
| `price` | LIMIT only, `quotePrecision` decimals |
| `effect` | LIMIT: `GTC` (default) / `IOC` / `FOK` / `POST_ONLY` |
| `reduceOnly` | `true` for a one-way close |
| `clientId` | your id (keep to `[A-Za-z0-9_-]`, ≤ 32); **a reused one is NOT refused** (measured) |
| `tpPrice` / `slPrice` … | optional TP/SL attached to an opening order |

Reply: `{"orderId": "...", "clientId": "..."}`.

**Side table** (the one place a mistake opens the opposite position). Read the mode first:
`GET /api/v1/futures/account/position_mode` → `{"positionMode": "ONE_WAY" | "HEDGE"}`.

| | Hedge | One-way |
|---|---|---|
| Open long | `BUY` + `tradeSide: OPEN` | `BUY` |
| Close long | `BUY` + `tradeSide: CLOSE` + the long leg's `positionId` | `SELL` + `reduceOnly: true` |
| Open short | `SELL` + `tradeSide: OPEN` | `SELL` |
| Close short | `SELL` + `tradeSide: CLOSE` + the short leg's `positionId` | `BUY` + `reduceOnly: true` |

On a hedge close `side` names the **leg**, not the trade direction (docs' table; ccxt maps it the
same way). Read the leg's `positionId` and `qty` from the pending positions right before the order
and cap the close at that `qty`.

**Positions:** `GET /api/v1/futures/position/get_pending_positions?includeSubAccounts=false`
→ rows with `positionId`, `symbol`, `side`, `qty` (base), `avgOpenPrice`, `unrealizedPNL`,
`margin`, `leverage`, `liqPrice` (≤ 0 = no liquidation price), `positionMode`, `subAccountId`.
No mark price on the row — read it from the tickers.
- `side` is `LONG` / `SHORT` in the docs but **`BUY` / `SELL` on live accounts** (measured, both
  modes) — accept both.
- A main account's OWN rows carry `subAccountId` = its own uid (`user/info`), not null (measured).
  Filtering out "any row with a subAccountId" reads every position as flat; keep rows whose
  `subAccountId` is empty or this key's uid.
- A flat account answers `[]` (measured). A reply with no data is an error, not flat.

**Order state:** `GET /api/v1/futures/trade/get_order_detail?orderId=` (or `clientId=`) →
`status` `INIT` / `NEW` / `PART_FILLED` (open), `FILLED`, `CANCELED`; history also has
`PART_FILLED_CANCELED`, `EXPIRED`. A live resting limit answered **`NEW_`** (measured, not in the
docs) — treat it as open. `qty`, `tradeQty` (filled, base), `fee`, `reduceOnly`.
`avgPrice` is in the SDK's class, but a live FILLED market order answered **`avgPrice: null`**
(measured); its `price` is Bitunix's protection price (mark × 1.01), never the fill. Price the fill
from `GET /api/v1/futures/trade/get_history_trades?orderId=` (`qty`, `price`, `fee` per fill).
An unknown order answers `20007`.

**History:** `get_history_orders` (non-cancelled orders: last 90 days; `queryCanceled=true`:
cancelled orders of the last 3 days), `get_history_trades`, `get_history_positions`;
`skip` / `limit` (≤ 100) paging.

**Never resend an order whose answer you did not read.** Look it up by `clientId` first: Bitunix
fills a filled order's `clientId` again under a new `orderId` (measured — `30042` never came), so a
resend under the same `clientId` is not a safe retry.

**Cancel:** `POST /api/v1/futures/trade/cancel_orders` `{"symbol", "orderList": [{"orderId"} | {"clientId"}]}`
→ `successList` / `failureList` (`errorCode`, `errorMsg`). A success line only means the request was
taken — an order id that never existed came back code 0 in `successList` (measured). Read the order
back. `POST /api/v1/futures/trade/cancel_all_orders` `{"symbol"}`.
`get_pending_orders` lists open orders (`orderList`, `total`).

**Post-only:** `effect: POST_ONLY`. No post-only error code is documented: read the order back —
`CANCELED` with nothing filled right after placing means it would have crossed.

## Stop-Loss / Take-Profit

Server-side (Bitunix watches the trigger, the machine does not need to be online).

- **Position TP/SL** — `POST /api/v1/futures/tpsl/position/place_order`
  `{"symbol", "positionId", "slPrice", "slStopType": "MARK_PRICE", "tpPrice", "tpStopType": "MARK_PRICE"}`
  → `orderId`. **One per position.**
  - **When it fires it closes the position of that moment**, whatever size it was placed on
    (measured, one-way and hedge, long and short, cross and isolated: grown 0.0001 → 0.0002, all
    0.0002 closed; shrunk 0.0002 → 0.0001, the rest closed and nothing opened the other way).
    **Do not re-place it after adding to or reducing a position** — it already follows the size.
    The `tpQty` / `slQty` in the pending list stay at the placing size: display only.
  - **A second POST on the same position rewrites it in place** (same id, `orderId` null in the
    reply) and **clears the price it does not carry** (measured). Always send both prices together;
    to drop one side, cancel and place the other.
  - A refused POST (`30022` / `30023`, trigger on the wrong side of the mark) leaves the old one as
    it was (measured).
  - Never POST over a TP/SL the user set or edited in the app — it would replace theirs.
- **Partial TP/SL** — `POST /api/v1/futures/tpsl/place_order` with `tpQty` / `slQty` (base).
- List: `GET /api/v1/futures/tpsl/get_pending_orders?symbol=` (`id`, `positionId`, prices, qtys);
  cancel: `POST /api/v1/futures/tpsl/cancel_order` `{"symbol", "orderId"}`; modify endpoints exist.
- Trigger-price errors `30020`–`30037`; `30005` = too close to the current price.

## Fund Flows (spot host)

| Purpose | Endpoint | Body |
|---|---|---|
| Deposits | `POST /api/spot/v1/deposit/page` | `{"type": "deposit", "startTime", "endTime", "limit": 100}` |
| Withdrawals | `POST /api/spot/v1/withdraw_transfer/page` | `{"type": "withdraw", ...}` |

Both lists also carry **transfers to / from another Bitunix user** (`inside_transfer_in`,
`inside_transfer_out`) — filter by `type`. `status`: `pending` / `success` / `fail` / `cancelled`
(withdrawals also `verification`). A withdrawal's `amount` is what the receiver got; `fee`
(`feeCoin`) is charged on top. `ctime` is UTC ms. No cursor is documented: page by moving `endTime`
to just before the oldest row.

Account id: `GET /api/spot/v1/user/info` → `uid` (a sub-account key answers its master's uid).

## Blave Agent shipped libs

`lib/account_bitunix.py` (equity, positions, spot holdings, deposits / withdrawals, signing) and
`lib/order_bitunix.py` (market / limit / post-only, chase and TWAP via `lib/execute`, position
TP/SL, cancel). **NEVER hand-write Bitunix order calls; import from these.** USDT-M perpetuals
only — no spot orders. Credentials: `BITUNIX_API_KEY` / `BITUNIX_SECRET_KEY`.

- One-way and hedge position modes; cross and isolated margin. The lib reads the position mode
  before every order and never changes margin mode or leverage.
- Equity = the futures wallet (`available + frozen + margin + crossUnrealizedPNL +
  isolationUnrealizedPNL`; `bonus` left out). Spot coins show in holdings only.
- TP/SL: one position TP/SL per leg on the mark price, never re-placed after a size change, and
  never written over one the user set or changed in the app.
- An order POST whose answer was not read is looked up by `clientId`, never resent; a retry goes
  out only under a new `clientId`.

## Field-Verified Lessons (live account, 2026-11-28 – 12-02)

- **Side table holds on both modes.** One-way: a plain `SELL` (no `reduceOnly`) of a long's size
  ends flat and the next `SELL` opens a short — one net position per symbol. Hedge: a close names
  the leg (`side` = leg + `tradeSide CLOSE` + `positionId`).
- **A reused `clientId` is filled again** under a new `orderId` — never rely on it to dedupe.
- **`avgPrice` is null on a filled market order**; read the fill from `get_history_trades`.
- **Position `side` reads `BUY` / `SELL`**, not `LONG` / `SHORT`.
- **A main account's own position rows carry `subAccountId` = its uid.**
- A resting limit's status is `NEW_`. A post-only priced through the book ends `CANCELED` with
  nothing filled (no error code); one away from the book rests.
- `priceProtectScope` read `0.01` for BTC / ETH / SOL: a limit buy above mark × 1.01 (or sell below
  mark × 0.99) is refused.
- Cancelling an id that never existed answers code 0 in `successList`; cancelling a TP/SL that is
  already gone answers `20007`.
- Position TP/SL: closes the position of the moment it fires; a second POST rewrites in place and
  clears the side it omits; a refused POST leaves the old one standing (all above).
- Isolated margin behaves as cross for orders, closes and TP/SL; the account `margin` includes the
  isolated position's margin once.
- **Not measured yet:** a real deposit or withdrawal in the fund-flow lists (whether a withdrawal's
  `amount` excludes the fee), symbols other than BTCUSDT, chase / TWAP from the reconciler. If a
  user's equity jumps, it may be a fund movement — do not call it profit or loss.

## Errors

| Code | Meaning | Class |
|---|---|---|
| `403` | the key's permissions do not allow this | credential |
| `10003` | api-key empty | credential |
| `10004` | IP not on the key's whitelist | credential |
| `10007` | signature error | credential |
| `10011` | timestamp outside 60 s | clock — fix and retry once |
| `10005` / `10006` | rate limited | transient |
| `10009` | another order operation in progress — refused, retry shortly | transient |
| `10001` | network error | transient (on an order POST: outcome unknown) |
| `20001` / `20012` / `20015` | market missing / not tradable / not supported | symbol unavailable |
| `20003` / `20008` | insufficient balance / amount | margin |
| `20007` | order not found | |
| `20011` / `30040` | account not allowed to trade / futures prohibited | account |
| `30016` / `30017` | below the minimum qty | below minimum |
| `30018` / `30019` | reduce-only with no position / same direction | reduce-only |
| `30042` | duplicate clientId (documented; a reused clientId was filled again, not refused — measured) | look the order up |

# CoinW Trading

**Base URL:** `https://api.coinw.com` (futures and spot) | **Symbols:** the coin name, `BTC`, `1000PEPE` (`BTCUSDT` is refused, code 5004); USDC contracts `BTC_USDC` | **Size:** whole contracts of `oneLotSize` coins | **Errors:** HTTP 200 + `{"code": <non-zero>, "msg" or "message": ...}`

CoinW USDT-margined perpetuals. Official docs: `https://www.coinw.com/api-doc/`. No testnet found.

Endpoints and fields come from the docs (read 2026-12-23). **Measured** = seen on the public endpoints, or on a live
account in December 2026: SOL, a few contracts, merged layout, in cross margin and, for orders, closes, stops and the balance, in
isolated margin too. Every other statement is the docs' word; the split layout is not measured.
**Not every live-account check of Blave's shipped libs has passed yet.**
On a Blave Agent machine use those libs (below), never hand-written calls.

## Broker Attribution

**None.** The order field `thirdAppId` is for CoinW's own broker partners; Blave has no id, so nothing is sent.

## Authentication

**Credentials** (from `.env`): `COINW_API_KEY`, `COINW_SECRET_KEY`

Verify credentials before any private call. If missing — **STOP**.

**Key:** a new key is read-only; turn on **futures trading**, leave withdrawal off. The secret is shown for one hour
only. A key that can trade needs two-factor login on first.

**Futures signature** — headers `sign`, `api_key`, `timestamp` (ms), `Content-type: application/json`:

```
sign = Base64(HMAC-SHA256(secret, timestamp + METHOD + path + tail))
tail = "?k=v&k=v" for a GET with parameters, the JSON body for POST and DELETE, "" otherwise
```

The signed text must be byte for byte what is sent. DELETE carries a JSON body too.

```python
import base64, hashlib, hmac, json, time, requests

HOST = "https://api.coinw.com"

def coinw(method, path, key, secret, params=None):
    params = {k: v for k, v in (params or {}).items() if v is not None}
    ts, url, body = str(int(time.time() * 1000)), HOST + path, None
    if method == "GET":
        tail = "?" + "&".join(f"{k}={v}" for k, v in params.items()) if params else ""
        url += tail
    else:
        tail = body = json.dumps(params, separators=(",", ":"))
    sign = base64.b64encode(hmac.new(secret.encode(), f"{ts}{method}{path}{tail}".encode(), hashlib.sha256).digest()).decode()
    r = requests.request(method, url, data=body, timeout=15, headers={
        "sign": sign, "api_key": key, "timestamp": ts, "Content-type": "application/json"})
    data = r.json()
    if str(data.get("code")) != "0":
        raise Exception(f"coinw {path}: {data.get('code')} {data.get('msg') or data.get('message')}")
    return data.get("data")
```

**Spot and fund history** are signed another way: `POST /api/v1/private?command=<name>&…`, everything in the query,
success is code `"200"`. The docs sign `HMAC-SHA256(secret, sorted "k=v&…")` as upper-case hex over the parameters
with `api_key`, `timestamp`, `nonce` and `command`; an SDK signs MD5 with the secret appended instead. Which one CoinW
takes is not verified. The signature is in the URL there: never print the URL of an error.

## Account Structure (all wallets)

| Wallet | Read | Notes |
|---|---|---|
| Futures (USDT-M) | `GET /v1/perpum/account/getUserAssets?quote=usdt` | **Orders trade from here.** `availableUsdt`, `alMargin` (positions), `alFreeze` (orders), `almightyGold` (a trading coupon, not money), `userId` |
| Spot | command `returnCompleteBalances` | display only |
| Funding | **no endpoint** | cannot be read; money there looks missing |

**Equity in cross margin (measured, against the app):** `availableUsdt + Σ profitUnreal`. `availableUsdt` already holds the
margin positions use: adding `alMargin` counts it twice. In cross margin, what can still be used is
`availableMargin` = `availableUsdt + crossUnPnl - alMargin`.
**Equity in isolated margin:** `availableUsdt + alMargin + alFreeze + Σ profitUnreal` (measured by the money adding up
before and after opening, and while an order rests). There what can still be used is `availableUsdt` itself: margin in
use is already out of it (measured once). Not measured: where `alFreeze` goes in cross margin while an order rests. The transfer endpoints move money between spot
and funding (`spotWealthTransfer`) and between master and sub-accounts; **none reaches futures**, so the user moves
money into futures in the CoinW app. `POST /api/v1/private?command=spotWealthTransfer` (spot signature, 1 call / s) takes
`accountType` and `targetAccountType` (`SPOT` / `WEALTH`), `bizType` (`WEALTH_TO_SPOT` / `SPOT_TO_WEALTH`), `coinCode`, `amount`.

`GET /v1/perpum/positions/type` → `positionModel` (0 isolated, 1 cross) and `layout` (0 merged: one position per
symbol and side; 1 split: one position **per order**). Do not switch either for the user.

## Orders

**CoinW has no reduce-only and an opposite order does not close.** A sell while long opens a second, short position.
Closing is its own endpoint, by position id.

| Action | Call |
|---|---|
| Open | `POST /v1/perpum/order` `{"instrument": "BTC", "direction": "long"\|"short", "leverage": 5, "quantityUnit": 1, "quantity": "2", "positionModel": 0\|1, "positionType": "execute"\|"plan"\|"PostOnly"\|"IOC"\|"FOK", "openPrice": <limit only>, "thirdOrderId": "<your id>"}` |
| Close | `DELETE /v1/perpum/positions` `{"id": "<position id>", "positionType": "execute", "closeNum": 2}` — or `"plan"` + `orderPrice` for a limit close. No client id, no post-only |
| Cancel | `DELETE /v1/perpum/order` `{"id": "<order id>"}`; several: `DELETE /v1/perpum/batchOrders` `{"sourceIds": [...], "posType": "plan"}` — not for stops, see **Stops**. After any cancel read the list again: code 0 is no proof |
| SL / TP | `POST /v1/perpum/addTpsl` `{"id": <position id>, "instrument": "BTC", "priceType": 3, "stopFrom": 2, "stopType": 1, "closePiece": 2, "stopLossPrice": …, "stopProfitPrice": …}` — `priceType` 1 index / 2 last / 3 mark; `stopType` 1 fixed quantity (five per position at most) / 2 entire position (one). The reply has no id |

- `quantityUnit` 0 = quote currency, **1 = contracts**, 2 = coins. Use 1: `contracts = floor(coins / oneLotSize)`, with
  `Decimal`, not floats (`0.3 / 0.1` floors to 2); 0 contracts = send nothing.
- `positionType` of an entry: `execute` = market, `plan` = limit (not a trigger order). `positionModel` = the value `positions/type` gives.
- **`leverage` is required on every order** and must equal what the contract's open position or order already has
  (9081 otherwise). No endpoint tells what the user set in the app. Ask, or say which one you use.
- An order id in the reply means accepted, **not filled**. Read the fill from the lists below. Lists and positions lag by
  1–2 s (measured, a quiet market): read again for a few seconds; an empty list is no reason to send again.
- Do not assume a repeated `thirdOrderId` is refused.
- **Codes 1 and 500, 429 and a lost answer do not mean "not executed".** Read the position and the order lists before
  anything else; never resend.
- Never call `DELETE /v1/perpum/allpositions` (closes the whole symbol, the user's part too) or `positions/reverse`.
- Copy-trade and strategy-square positions are listed with the user's own; the API cannot close them (9012).

**Funding settlement:** for 30–40 s from `settledAt` (then every `settledPeriod` hours: 1, 4 or 8) CoinW takes neither
orders nor closes. Send nothing from about 15 s before to 60 s after.

## Reading Orders and Positions

| Purpose | Endpoint | Notes |
|---|---|---|
| Positions | `GET /v1/perpum/positions/all` | tell contracts apart by `instrument`; `base` is the same for `BTC` and `BTC_USDC`. `currentPiece` = contracts open, `closedPiece` = closed so far |
| Unfilled orders | `GET /v1/perpum/order?positionType=plan\|execute`, `GET /v1/perpum/orders/open?instrument=&positionType=plan\|planTrigger\|moveStopProfitLoss` | one call per type |
| Filled orders, 7 days | `GET /v1/perpum/orders/history?instrument=&page=&pageSize=` | **filled only**, 10 rows unless asked, 5 calls / 2 s. **Measured:** the order id is `id` here and `orderId` in `orders/deals` |
| Orders with none filled | `GET /v1/perpum/orders/deals?instrument=` | 3 days. **Measured:** a cancelled one is here as `cancelAll` without a filled count, **or on no list at all**, like a post-only CoinW dropped: missing does not prove "never arrived", check the position too |
| Opens and closes of positions | `GET /v1/perpum/positions/history?instrument=` | `openId` = position, `liquidateBy` manual / stopLoss / stopProfit; on an opening row it is the kind of the order, `PostOnly` for one (measured): do not count `manual` alone |
| SL / TP | `GET /v1/perpum/TPSL?stopFrom=2&openId=<position id>` | |
| Deposits, withdrawals | command `returnDepositsWithdrawals`, `symbol` required (20 at most) | `dest` on-chain or internal transfer |

**Nothing there, as measured:** `positions/all`, `positions?instrument=`, `order?positionType=` and
`TPSL?stopFrom=2&openId=` (asked with ids that hold no position) answer `data: []`; `orders/open` (plan,
planTrigger, execute), `orders/history`, `orders/deals` and `positions/history` answer `rows: []` with `total: 0`;
`openQuantity` answers `{"value": 0}`. **`orders/open?positionType=moveStopProfitLoss` alone answers `data: null`** — read
that one as none, and a null from any other list as a failed read. `orders/open` also answers `rows: []` to a type name it
does not know, so a typo looks like "no orders". `TPSL?stopFrom=1` without `orderId` is refused with 9606. Not measured: what a standing
trailing stop looks like.

**Stops** (measured on one account): each `addTpsl` stop closes its own `closePiece`, so two standing ones both fire and
their quantities add up. **Cancel a stop with `DELETE /v1/perpum/order` `{"id": "<the stop's id>"}`**, one at a time: it was gone from
`TPSL` a second later, three times out of three (`msg` is `"Success"`). `batchOrders`, with or without `posType: stopProfitLoss`, answers `code: 0`
with an empty `msg` and leaves the stop standing; one fired 49 seconds after it. `POST /v1/perpum/updateTpsl` with the stop's `id` changed quantity and
stop-loss price in place, the `id` kept: same body as `addTpsl`, but `id` is the stop's, not the position's. Send both prices, since a take-profit left out is cleared. A quantity over
the position is refused (9620) and the old stop is untouched. **After a partial close a `stopType` 1 stop keeps its size** and may be larger than the position: change it with `updateTpsl`. Stops placed with
`priceType` 3 fired on the mark price, not on the last trade (7 of 7, a quiet market). Cancelling answers 9012 once the stop has fired, is cancelled already, or never existed: it does not say which. A stop still standing when the position went flat was cancelled by CoinW itself in the same second, so a stop that
reads cancelled afterwards does not show that a cancel request worked. Read `TPSL` again after a cancel, and place no replacement while the old one is still listed. The close
a stop makes is in `orders/history` with `liquidateBy: stopLoss` and `fromOrderId` = the stop's `id`.
`positions/history.orderId` equals `orders/history.id`, not `orders/history.orderId`.

There is no lookup by `thirdOrderId`: page the lists. A row of a triggered stop carries the entry's `thirdOrderId` too.

## Market Data (public, no key)

| Purpose | Endpoint | Notes |
|---|---|---|
| Contracts | `GET /v1/perpum/instruments?name=BTC` | **measured:** 355 contracts, `minSize` 1 on all; one contract is about 47 USDT of BTC, 15 of ETH, 6 of SOL |
| Last | `GET /v1/perpumPublic/tickers` | `last_price`, `fair_price`; **no bid / ask**. **Measured:** `fair_price` follows the last trade, it is **not** the mark price stops trigger on |
| Order book | `GET /v1/perpumPublic/depth?base=BTC` | 10 calls / 2 s |
| Klines | see the docs | **measured:** the row is `[time, open, high, low, close, volume]`; the docs give another order, which is wrong. Daily bars start at 16:00 UTC unless `klineType=0` |

Stocks, commodities and currencies are in the same list and **cannot be told apart** (`tradfiTag` is empty on all).

## Error Codes (docs, unless measured)

| Code | Meaning |
|---|---|
| 6000 / 6001 / 6003 | key / signature / the key lacks the permission |
| 402 | a parameter is missing |
| 5004 / 9111 | no such contract / trading suspended |
| 9008 | an entry the free balance does not pay for (measured, cross margin) |
| 9012 | not found: closed, fired or cancelled already, or a position the API may not close |
| 9028 | a stop price on the wrong side of the market (which price it is held against is not known); what stood stays (measured) |
| 9031 | over the maximum size |
| 9042 / 9050 / 9081 | margin mode or leverage differs from what the contract already has |
| 9208 | a close refused: another resting close holds the contracts (measured) |
| 9610 / 9620 | too many SL / TP / a stop changed to more than the position (measured) |
| 29001 / 429 | your rate limit (nothing was done) / the gateway's (unknown) |
| 1 / 500 | system error: **may have executed** |

More than 60 errors in 10 s slows the account, then blocks it for 30 s; repeated, for 8 hours.

Not documented and not measured: the codes for under one contract and during the settlement.

## Blave Agent

Libs: `lib/account_coinw.py`, `lib/order_coinw.py`. What to tell the user is in the workspace's `references/lib.md`:
5x leverage unless the contract already has one, exits always at market, SL / TP of Blave's own quantity, the split
layout not supported. No bars: strategies use another venue's.

## Operation Flow

1. Read `positions/type`; stop on the split layout; the user changes it to merged in the CoinW app (refused with 9042 while anything is open).
2. Read the positions of the contract and its leverage.
3. Show instrument, direction, contracts and their USDT value, leverage, margin mode → ask for **CONFIRM**.
4. Send once. Read the fill from `orders/history`, then the position; both lag by 1–2 s, so read again for a few seconds, never resend.
5. No answer, or code 1 / 500: read first, say so, never resend.

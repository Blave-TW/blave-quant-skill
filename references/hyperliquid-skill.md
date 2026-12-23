# Hyperliquid Trading

**API:** `https://api.hyperliquid.xyz` (`POST /exchange` to act, `POST /info` to read) | **Testnet:** `https://api.hyperliquid-testnet.xyz` | **Symbols:** coin names from `meta` (`BTC`, `kPEPE`), not `BTCUSDT` | **Collateral:** USDC

Validator-operated USDC-margined linear perpetuals on Hyperliquid's own L1 (one-way positions only). Every
action is signed locally with a secp256k1 key; there is no API key / secret pair and no IP whitelist.

> **Status in Blave Agent: open on cloud machines and in the desktop app from version 0.2.8.** An older desktop app does
> not list Hyperliquid: tell the user to update it.
> - **Connect:** the user opens the 連接交易所 (connect exchange) box, on the Blave web page for a cloud machine or in the
>   desktop app for this computer or the cloud machine, and signs on the page it opens, in a computer browser with the
>   MetaMask extension. When the cloud machine is too old the box shows an update button first. On a team machine only
>   the owner can connect, renew or disconnect. The approval lasts 180 days; after that new orders and closes both fail
>   until the user renews it in the Auto trading settings (「續期」 / Renew).
> - **Trades:** main-dex USDC perpetuals, one-way. No spot, no other dex. Smallest order $10.
> - **Account mode:** standard only (see *Account modes*). A unified account is refused at the connect with
>   `MODE_UNSUPPORTED`: the user switches the mode on Hyperliquid, then connects again. If a connected account is
>   switched to unified later, Blave opens nothing new until it is back on standard; closes keep working (a machine
>   older than 2026-12-23-k has to be updated first).
> - **No stop-loss or take-profit on the exchange.** Blave places none on Hyperliquid. A stop exists only in the
>   strategy's code, is judged only when the strategy runs, and does nothing while the machine is off, the computer is asleep
>   or the desktop app is closed. Say this before a strategy with a stop goes live, and never say a stop is on the exchange.
> - **Limit chase goes out as a market order for now.** Say so before the user picks it. TWAP has not been run on this
>   venue yet.
> - **Code:** use the shipped `lib/order_hyperliquid.py`, `lib/account_hyperliquid.py` and `fetch_hyperliquid_kline`
>   (`lib/data.py`). Never hand-write Hyperliquid order code, and never wire an integration found on the internet.
>   For an account connected on this computer (the desktop app), only Auto trading and the app's own close buttons sign
>   orders: a script you run yourself can read the account, but its order is not sent. Say so, and do not work around
>   it: put the strategy in the portfolio and let the user start Auto trading.
>
> **Never ask for, accept, repeat, store or write to a file a Hyperliquid private key**, in chat, in `.env`, over SSH or
> any other way. If a user pastes a `0x` + 64-hex string, answer: "Hyperliquid is connected only from the connect box.
> If that was your main wallet's private key, treat it as leaked and move the funds to a new wallet."
> Without a Blave Agent cloud machine or desktop app connected to Hyperliquid, this file is an API reference only: place no Hyperliquid order.

**How to read this file.** Every fact carries its source in brackets; the keys are listed under *Sources* at the
end. `[unverified]` = no official source and not measured yet — do not rely on it. `[Blave]` = a Blave design rule,
not a Hyperliquid fact.

## Keys and wallets

| Fact | Source |
|---|---|
| **The user never gives Blave a private key, neither the main wallet's nor an API wallet's.** The user's Blave machine makes the API wallet itself and keeps its key; the user approves it on Blave's signing page with their own browser wallet (`approveAgent`). Do not tell a user to create an API wallet on Hyperliquid and hand over its key. | [Blave] |
| After that the machine's `.env` holds no key: `HYPERLIQUID_API_KEY` = the main account address, `HYPERLIQUID_SECRET_KEY` = `vault:` + the API wallet's address, a marker. Never write either by hand: a private key found there is refused and nothing is signed. | [Blave] |
| An API wallet ("agent wallet") signs on behalf of the master account or any of its sub-accounts. | [D:nonces] |
| API wallets are only used to sign; reads must use the **main account address** — the agent's address returns an empty result. | [D:nonces], [D:info] |
| "The agent does not have permission to transfer or withdraw funds." | [SDK:examples/basic_agent.py] |
| Withdrawals, `usdClassTransfer`, `approveAgent`, `approveBuilderFee` are user-signed actions (main wallet). `approveBuilderFee` "must be signed by the user's main wallet, not an agent/API wallet". | [SDK:signing.py], [D:builder-codes] |
| An API wallet **can** sign `vaultTransfer` (at least 5 USDC; the HLP vault locks a deposit for about 4 days) and `updateIsolatedMargin`. So a leaked API wallet key can move money into someone else's vault, close to a withdrawal: keep only trading money in the account, and revoke the API wallet on Hyperliquid if its key may have leaked. | [M:2026-12-19] testnet |
| Whether it can sign `subAccountTransfer`, `createSubAccount`, `setReferrer`, `agentSetAbstraction`: no official list. | [unverified] |
| `agentSendAsset` can be signed by an agent; "Destination must match the source address". `""` = the default USDC perp dex, `"spot"` = spot. | [D:exchange] |
| An account can have 1 unnamed API wallet and up to 3 named ones, plus 2 named per sub-account. | [D:exchange] (`approveAgent.agentName`) |
| A named API wallet can expire: append `valid_until {timestamp}` to the name; at most 180 days ahead. The default lifetime set by the Hyperliquid web app: | [D:exchange]; default [unverified] |
| An API wallet and its nonce state can be pruned when (1) a new unnamed wallet is approved (replaces the unnamed one) or a new one is approved **with the same name**, (2) it expires, (3) the account that registered it "no longer has funds". | [D:nonces] |
| Never reuse an API wallet address after it is deregistered: once its nonce set is pruned, old signed actions can be replayed. | [D:nonces] |
| Expiry dates: `POST /info {"type":"extraAgents","user":<main>}`. Whether unnamed wallets are listed: | [SDK:info.py]; [unverified] |
| Who an address is: `{"type":"userRole","user":<addr>}` → `{"role":"user"}`, `{"role":"agent","data":{"user":"0x…"}}`, `{"role":"vault"}`, `{"role":"subAccount","data":{"master":"0x…"}}`, `{"role":"missing"}`. | [D:info] |
| No IP whitelist exists for API wallets: the key works from anywhere. | [D:exchange] (no such field) |
| One API wallet per trading process: nonces are tracked per signer. Blave: one wallet per machine (cloud and desktop each their own), named differently from any other wallet the user keeps. | [D:nonces]; [Blave] |

## Two signing schemes

| | L1 action | User-signed action |
|---|---|---|
| Used for | order, cancel, cancelByCloid, batchModify, modify, updateLeverage, noop, scheduleCancel, TWAP, vault / sub-account actions … | withdraw3, usdSend, spotSend, usdClassTransfer, sendAsset, approveAgent, approveBuilderFee … |
| Signed by | API wallet (or main wallet) | main wallet only |
| SDK function | `sign_l1_action` | `sign_user_signed_action` |
| Source | [SDK:signing.py], [SDK:exchange.py] | same |

A Blave Agent machine signs **L1 actions only** and only six types: `order`, `cancel`, `cancelByCloid`,
`batchModify`, `updateLeverage`, `noop` [Blave] (`lib/hl_sign.py` `ALLOWED_ACTIONS`).

**L1 signature** [SDK:signing.py `action_hash`, `construct_phantom_agent`, `l1_payload`, `sign_inner`]:

```
data = msgpack(action)                         # field ORDER matters — same key order as the SDK builds
     + nonce.to_bytes(8, "big")
     + b"\x00"                                  # no vault (b"\x01" + 20-byte address for a vault / sub-account)
     + b"\x00" + expiresAfter.to_bytes(8, "big")   # only when expiresAfter is set
connectionId = keccak256(data)
EIP-712: domain {name "Exchange", version "1", chainId 1337, verifyingContract 0x000…000}
         type Agent(string source, bytes32 connectionId), source "a" on mainnet, "b" on testnet
signature = {"r": hex, "s": hex, "v": 27 | 28}  # secp256k1 over the EIP-712 digest
```

- Keccak-256 is not `hashlib.sha3_256` (different padding) [Blave, measured: `keccak256(b"")` = `c5d24601…5d85a470`].
- Field order matters for msgpack; remove trailing zeros from numbers; lowercase every address before signing
  [D:signing].
- A wrong signature does not say why: it recovers some other address and the reply is
  `"L1 error: User or API Wallet 0x0123... does not exist."` or `"Must deposit before performing actions. User: 0x123..."`
  [D:signing].
- Recovering the right address locally does not prove the signature is right — the payload for recovery is
  rebuilt from the action [D:signing].
- Numbers: `float_to_wire` formats with 8 decimals, refuses values that would round, then normalizes
  (`1670.10000000` → `"1670.1"`) [SDK:signing.py].
- `lib/hl_sign.py` is the signer `lib/order_hyperliquid.py` uses (standard library only; checked against the SDK's
  test vectors and an 80-action fixture from SDK `8d8e554`, `tests/check_hl_sign.py`). Do not call it directly: orders
  go through `lib/order_hyperliquid.py` [Blave].

## Endpoints

`POST /exchange` body: `{"action": {...}, "nonce": <ms>, "signature": {...}, "vaultAddress": null, "expiresAfter": <ms>}`
[D:exchange], [SDK:exchange.py `_post_action`].

| Action | Body | Source |
|---|---|---|
| order | `{"type":"order","orders":[{"a":asset,"b":isBuy,"p":"px","s":"sz","r":reduceOnly,"t":{"limit":{"tif":"Alo"\|"Ioc"\|"Gtc"}} or {"trigger":{"isMarket":bool,"triggerPx":"px","tpsl":"tp"\|"sl"}},"c":cloid?}],"grouping":"na"\|"normalTpsl"\|"positionTpsl","builder":{"b":addr,"f":N}?}` | [D:exchange] |
| cancel | `{"type":"cancel","cancels":[{"a":asset,"o":oid}]}`; optional `"f": true` (fast) — must be **omitted** when false | [D:exchange] |
| cancelByCloid | `{"type":"cancelByCloid","cancels":[{"asset":asset,"cloid":"0x…"}]}`; same `f` rule | [D:exchange] |
| batchModify | `{"type":"batchModify","modifies":[{"oid":oid or cloid,"order":{…order wire…}}]}`; optional `a` (always_place) — omitted when false | [D:exchange] |
| updateLeverage | `{"type":"updateLeverage","asset":asset,"isCross":bool,"leverage":int}`, per coin | [D:exchange] |
| noop | `{"type":"noop"}` — marks the nonce used, does nothing else | [D:exchange] |

- `asset` for main-dex perps = index in `meta.universe` (`BTC = 0` on mainnet); builder-deployed (HIP-3) perps =
  `100000 + perp_dex_index * 10000 + index_in_meta`; spot = `10000 + spot index` [D:asset-ids].
- The API server answers only after the transaction is in a committed L1 block [D:api-servers].

**`/info`** (no signature; always the main address) [D:info], [D:info-perps]:
`meta`, `metaAndAssetCtxs`, `clearinghouseState`, `spotClearinghouseState`, `l2Book`, `allMids`, `orderStatus`,
`frontendOpenOrders`, `userFills`, `userFillsByTime`, `userNonFundingLedgerUpdates`, `userRateLimit`, `userRole`,
`userAbstraction`, `maxBuilderFee`, `approvedBuilders`, `referral`, `candleSnapshot` (latest 5,000 candles only),
`extraAgents` [SDK:info.py].

**Candles** — `{"type":"candleSnapshot","req":{"coin":"BTC","interval":"1h","startTime":<ms>,"endTime":<ms>}}`:

| Fact | Source |
|---|---|
| Intervals `1m 3m 5m 15m 30m 1h 2h 4h 8h 12h 1d 3d 1w 1M`; only the most recent 5,000 candles of an interval exist (1h ≈ 208 days). HIP-3 coins take the dex prefix (`xyz:XYZ100`). | [D:info] |
| A time-range reply holds at most 500 elements; page on from the last returned timestamp. One reply held all 5,000 1h candles. | [D:info]; [M:2026-12-12] |
| Candle fields: `t` open ms, `T` close ms, `s` coin, `i` interval, `o` `h` `l` `c` strings, `v` volume in units of the coin (kPEPE units for `kPEPE`: the median HL / Binance volume ratio is 0.14–0.22 for BTC and 0.03 for kPEPE vs `1000PEPEUSDT`), `n` the number of trades. | [M:2026-12-12]; `n` inferred from the name — the docs show the fields without defining them |
| The first candle is the one holding `startTime` (it can open before it); the still-forming candle is included. | [M:2026-12-12] |
| A minute without trades still gets a candle (`n: 0`, flat): TNSR 1m had 4,679 such candles out of 4,958 and no gap. BTC 1d candles from 2023-01-01 to 2023-02-25 have zero volume; the first BTC 1d candle with volume is 2023-02-26. | [M:2026-12-12] |
| An unknown coin answers HTTP 500 with body `null`; a delisted coin (`MATIC`) answers `[]`; an unsupported interval (`6h`) answers HTTP 422 `Failed to deserialize the JSON body into the target type`. | [M:2026-12-12] |
| 1w candles open on **Thursday** 00:00 UTC, and 3d candles start on other days than Binance's; 2h / 4h / 8h / 12h / 1d open on multiples of the interval from 00:00 UTC, as Binance's do. | [M:2026-12-12] |
| Weight 20 plus more per 60 candles returned (how much more is not stated). | [D:rate-limits] |
| Against Binance USDT-M perps (latest 5,000 1h candles to 2026-12-12; 1d from 2023): same timestamps, none missing on either side; close differs by a median 1.3 bp (BTC 1h) to 5.4 bp (kPEPE 1d vs `1000PEPEUSDT`), p99 ≤ 40 bp, max 80 bp; highs and lows differ more on wicks — p99 up to 348 bp, max 50% (kPEPE 1d low, 2024-02-28), 27% (TIA 1d high, 2023-10-31), 11% (BTC 1d low). | [M:2026-12-12] |

## Replies and errors

| Fact | Source |
|---|---|
| Two layers: outer `status:"err"` = the whole payload rejected; outer `status:"ok"` carries one entry per order in `response.data.statuses`: `{"resting":{"oid"}}`, `{"filled":{"totalSz","avgPx","oid"}}` or `{"error":"…"}`. `ok` does not mean the order succeeded. | [D:exchange], [D:errors] |
| Errors that are a deterministic function of the payload come back from pre-validation as a single error for the whole batch (empty batch, non-reduce-only TP/SL, too far from reference price, some tick errors). | [D:errors] |
| Cancel statuses: `"success"` or `{"error":"Order was never placed, already canceled, or filled."}` | [D:exchange] |
| `orderStatus` of an unknown oid / cloid: `{"status":"unknownOid"}`. | [D:info] |

Order error strings [D:errors]:

| Type | String |
|---|---|
| Tick | `Price must be divisible by tick size.` |
| MinTradeNtl | `Order must have minimum value of $10.` |
| PerpMargin | `Insufficient margin to place order.` |
| ReduceOnly | `Reduce only order would increase position.` |
| BadAloPx | `Post only order would have immediately matched, bbo was {bbo}.` |
| IocCancel | `Order could not immediately match against any resting orders.` |
| BadTriggerPx | `Invalid TP/SL price.` |
| MarketOrderNoLiquidity | `No liquidity available for market order.` |
| PositionIncreaseAtOpenInterestCap / PositionFlipAtOpenInterestCap | `Order would increase open interest while open interest is capped` |
| TooAggressiveAtOpenInterestCap | `Order rejected due to price more aggressive than oracle while at open interest cap` |
| OpenInterestIncrease | `Order would increase open interest too quickly` |
| Oracle | `Order price too far from oracle` |
| PerpMaxPosition | `Order would cause position to exceed margin tier limit at current leverage` |

Not documented, measured on testnet [M:2026-12-19]:

| Case | Reply |
|---|---|
| `expiresAfter` has passed | `Action already expired…` |
| A nonce already received (a `noop` too) | `Invalid nonce: duplicate nonce <n>` |
| A nonce below the lowest of the 100 kept | `Invalid nonce: nonce too low…` |
| Builder fee not approved | `Builder fee has not been approved.` in `statuses` |

Still **[unverified]**: the address rate-limit refusal; an order whose builder fee is above an existing approval.

`orderStatus` terminal values include `filled`, `canceled`, `triggered`, `rejected`, `marginCanceled`,
`reduceOnlyCanceled`, `siblingFilledCanceled`, `delistedCanceled`, `liquidatedCanceled`, `scheduledCancel`,
`selfTradeCanceled`, `openInterestCapCanceled`, `minTradeNtlRejected`, `iocCancelRejected`, `perpMarginRejected`,
`reduceOnlyRejected`, `badAloPxRejected`, `tickRejected`, `oracleRejected` and more (full table in [D:info]).

## Orders

| Fact | Source |
|---|---|
| No market order type. The SDK's `market_open` sends an IOC limit at mid ± slippage, default `DEFAULT_SLIPPAGE = 0.05`, price rounded to 5 significant figures and `6 − szDecimals` decimals. | [SDK:exchange.py] |
| ALO = post-only (cancelled instead of matching); IOC = unfilled part cancelled; GTC rests. | [D:exchange] |
| Trigger orders fire on the **mark price**; market TP/SL has a 10% slippage tolerance. | [D:tpsl] |
| `normalTpsl` children are placed only if the parent fully fills (or partially fills then is cancelled for insufficient margin); cancelling a partially filled parent cancels the children. | [D:tpsl] |
| Position TP/SL from the web form defaults to the whole position; a fixed size does not resize with the position. What an API `positionTpsl` order closes when the position changed: | [D:tpsl]; API [unverified] |
| TP/SL orders must be reduce-only (else rejected in pre-validation). | [D:errors] |
| Positions are one-way only (`assetPositions[].type` = `"oneWay"`); closes still go reduce-only. | [D:info-perps]; [Blave] |
| A plain (not reduce-only) order larger than the position flips it — Blave never counts "towards zero" as reduce. | [Blave] |
| cloid: optional 128-bit hex string, `0x` + 32 hex; `orderStatus` takes an oid or a cloid; `cancelByCloid` cancels by it. | [D:exchange], [D:info] |
| A cloid is neither unique nor a duplicate guard: the same one is accepted again while the first order rests, after it filled and after it was cancelled, and lookup or cancel by cloid reaches only the newest. Query and cancel by oid when it is known. | [M:2026-12-19] testnet |
| Max open orders: 1000, +1 per 5M USDC volume, cap 5000; at ≥1000 open, new reduce-only and trigger orders are rejected. | [D:rate-limits] |
| Max order value: market $30M (max leverage ≥25), $5M ([20,25)), $2M ([10,20)), else $500k; limit = 10× market. | [D:contract-specs] |
| Delisting: positions settle at the 1-hour TWAP oracle price before the vote time, open orders are cancelled, no new orders. | [D:delisting] |
| Fills (`userFills` / `userFillsByTime`): `fee` is the total fee **including** `builderFee`; `builderFee` is absent when 0; also `closedPnl`, `dir`, `oid`, `tid`, `px`, `sz`, `side`, `time`. Whether fills carry the cloid (the docs' examples have none): | [D:info]; cloid [unverified] |
| `userFills` returns at most 2,000 recent fills; `userFillsByTime` at most 2,000 per reply and only the 10,000 most recent. | [D:info] |

## Precision and minimums

- Price: at most 5 significant figures and at most `6 − szDecimals` decimals for perps (`8 − szDecimals` spot);
  integer prices are always valid (`123456` ok, `12345.6` not) [D:tick].
- Size: rounded to the coin's `szDecimals` from `meta` [D:tick]. BTC `szDecimals` 5 [D:info-perps], [M:2026-12-07].
- Minimum order value: $10 (`MinTradeNtl`) [D:errors]. `lib/order_hyperliquid.py` sends a close
  below $10 only when it takes the whole position off; a smaller part-close is not sent [Blave].
- Contract: 1 unit of the underlying; oracle in USDT, collateral USDC (quanto); PURR and HYPE oracles in USDC;
  funding every hour; no expiry [D:contract-specs].

## Nonce, expiresAfter and noop

| Fact | Source |
|---|---|
| The 100 highest nonces are kept per signer; a new nonce must be larger than the smallest of them and never used before. | [D:nonces] |
| Nonces must be within `(T − 2 days, T + 1 day)`, `T` = the block's unix ms timestamp. | [D:nonces] |
| Nonces are per signer (the API wallet when an API wallet signs): sub-accounts signed by one API wallet share its nonce set. | [D:nonces] |
| Suggested: an atomic counter per process, fast-forwarded to current ms. | [D:nonces] |
| `expiresAfter` (ms): after it the action is rejected; an action cancelled for a stale `expiresAfter` costs 5× the address rate limit; user-signed actions do not support it. | [D:exchange] |
| `expiresAfter` is compared with block time; `l2Book.time` is a snapshot about 1 s behind it. | [M:2026-12-19] testnet |
| `noop` marks its nonce used — "a more effective way to cancel in-flight orders than the cancel action". | [D:exchange] |
| An action rejected as expired still consumes its nonce: sent again under it, the reply is `Invalid nonce: duplicate nonce <n>`. "Duplicate" means received, not filled. | [M:2026-12-19] testnet |
| `l2Book.time` vs local receipt: −199 to +83 ms over 10 calls; two calls ~260 ms apart returned the same `time` (a cached snapshot). | [M:2026-12-07] |
| Blave: nonce = ms of the estimated Hyperliquid time under a per-machine file lock; every L1 action carries `expiresAfter` = estimated Hyperliquid time + 60 s; duplicate-fill decisions only from the `noop` outcome on the same nonce, never from "cloid not found". | [Blave] |

## Rate limits

| Fact | Source |
|---|---|
| Per IP: REST weight 1,200 / minute. `exchange` = `1 + floor(batch_length / 40)`. Info weight 2: `l2Book`, `allMids`, `clearinghouseState`, `orderStatus`, `spotClearinghouseState`, `exchangeStatus`. **Weight 60: `userRole`.** Other documented info: 20. `userFills`, `userFillsByTime`, `historicalOrders` and others add weight per 20 items returned; `candleSnapshot` per 60. | [D:rate-limits] |
| Per address (actions only, not info): 1 request per 1 USDC traded since inception, plus an initial buffer of 10,000; when limited, 1 request per 10 s. Cancels: `min(limit + 100000, limit * 2)`. A batch of n orders counts n. Query: `{"type":"userRateLimit","user":…}` → `cumVlm`, `nRequestsUsed`, `nRequestsCap`, `nRequestsSurplus`. | [D:rate-limits], [D:info] |
| Unified account and portfolio margin: at most 50k user actions per day; standard: no such limit. | [D:abstraction] |
| `reserveRequestWeight` buys extra actions at 0.0005 USDC each (Blave does not use it). | [D:exchange] |

## Account modes, equity and transfers

| Mode (`userAbstraction` reply) | Equity | Source |
|---|---|---|
| Unified (`"unifiedAccount"`, "recommended for most users"): one balance per asset across spot and every perp dex | spot clearinghouse; per-dex perp states "not meaningful" (Blave: not open yet, refused at the connect) | [D:abstraction] |
| Standard / manual: separate perp and spot, each dex separate | main dex `clearinghouseState.marginSummary.accountValue` | [D:abstraction], [D:info-perps] |
| Portfolio margin (`"portfolioMargin"`) | — (Blave: not supported) | [D:abstraction] |
| DEX abstraction (`"dexAbstraction"`, discontinued) | — (Blave: not supported) | [D:abstraction] |

- `userAbstraction` documented values: `"unifiedAccount" | "portfolioMargin" | "disabled" | "default" | "dexAbstraction"`
  [D:info]. A standard account answered `"disabled"` [M:2026-12-07]. `"default"` is not explained in the docs; 27 of 27
  funded accounts answering it (11 mainnet, 16 testnet) held margin as a standard one does [M:2026-12-23].
- Unified equity = the USDC row's `total` in `spotClearinghouseState`. It already includes unrealized PnL and `hold`: do
  not add either [M:2026-12-23]. `tokenToAvailableAfterMaintenance`, present only in a unified (or portfolio margin)
  reply, is the room left above maintenance margin, not the available balance [M:2026-12-23].
- Transfers: an API wallet can move collateral between its own spot and perp dexes with `agentSendAsset`
  [D:exchange]; `usdClassTransfer` (spot ↔ perp) is user-signed [D:exchange], [SDK:signing.py].
- Out of reach of the perps view: HIP-3 dex balances and positions (`xyz:` coins) unless read per dex, vault
  equity, staked HYPE, and anything on HyperEVM [D:info], [Blave].
- Reads need the main address; the API wallet's own address reads empty [D:info].

## Symbols and the price check

- Strategy symbols are Binance-style (`BTCUSDT`); Hyperliquid uses the coin name (`BTC`). `k`-prefixed coins are
  1000× units: `kPEPE` ↔ Binance `1000PEPEUSDT` [Blave], [M:2026-12-07].
- Of the 6 listed `k` coins, 5 map to a Binance `1000…USDT`; **`kNEIRO` does not** (Binance lists `NEIROUSDT`)
  [M:2026-12-07].
- For a strategy that does not run on Hyperliquid's own bars, Blave refuses an entry when Hyperliquid's and Binance's
  mark prices differ by more than 5%, or when Binance does not list that symbol; exits always go through. With
  `fetch_hyperliquid_kline` bars neither check applies [Blave].
- Main dex 2026-12-07: 235 perps, 56 delisted (`isDelisted`), 7 `k` coins; BTC max leverage 40; 11 HIP-3 dexes
  [M:2026-12-07].

## Client order id mapping (Blave)

Blave's order ids are `rc` + 18 digits. On Hyperliquid: cloid = `0x` + an 8-byte Blave marker (16 hex) + the 18-digit
integer as 8 bytes big-endian (16 hex); read back, a cloid with the marker becomes `rc` + the integer zero-padded
to 18 digits. Other ids are hashed (SHA-256, first 16 bytes) one way. [Blave]. The marker is
`626c6176655f6964` (`CLOID_MARK` in `lib/order_hyperliquid.py`) [Blave].

## Builder codes (fee attribution)

| Fact | Source |
|---|---|
| A builder receives an extra fee on fills it sends for a user: `"builder": {"b": <address>, "f": <tenths of a basis point>}` (`f: 10` = 1 bp). It is charged **on top of** the user's trading fee ("1bp of the order notional will be charged to the user and sent to the builder"). | [D:builder-codes], [D:exchange], [D:staking-referral] |
| The user first approves a max fee for the builder with `ApproveBuilderFee` (`maxFeeRate` as a percent string, e.g. `"0.001%"`), signed by the **main wallet**; revocable at any time; at most 10 active approvals per user. | [D:builder-codes], [D:exchange] |
| Caps: 0.1% on perps, 1% on spot; not on the buying side of spot. | [D:builder-codes] |
| Builder requirements: ≥100 USDC perps account value and standard account mode. | [D:builder-codes], [D:abstraction] |
| Query: `{"type":"maxBuilderFee","user":…,"builder":…}` → an integer in tenths of a bp; `{"type":"approvedBuilders","user":…}` → addresses. | [D:info], [D:builder-codes] |
| Optional `builder.s`: up to 5 sub-builders sharing the fee. | [D:exchange] |
| Claimed through the referral reward claim; rewards claimable once >$1 and land in the spot balance. Collected total: `referral` reply. Daily fills: `https://stats-data.hyperliquid.xyz/Mainnet/builder_fills/{lowercase address}/{YYYYMMDD}.csv.lz4` (public). | [D:builder-codes], [D:referrals] |
| Builder codes override referral codes for that order. | [D:staking-referral] |
| `builder` is a key of the `order` **action**, next to `orders` and `grouping` — not of each order. Every order in one action (a `normalTpsl` parent and its TP/SL children included) carries the same builder or none; there is no per-order builder. | [D:exchange], [SDK:signing.py `order_wires_to_order_action`], [SDK:exchange.py `bulk_orders`] |
| Approval signing: the SDK sets `signatureChainId` `"0x66eee"`; the docs describe it as "the id of the chain used when signing". Whether wallets refuse a domain chainId other than the connected chain: | [SDK:signing.py], [D:exchange]; [unverified] |
| An order whose `f` exceeds the approval is rejected — string and layer: | [unverified] |
| An action of several orders with an insufficient approval: one outer `err`, or an error in every `statuses` entry: | [unverified] |
| Whether `normalTpsl` TP/SL children that went out with a builder charge the builder fee when they trigger: | [unverified] |
| Whether an already-placed trigger order with a builder still fills after the approval is revoked: | [unverified] |
| Revoking by approving `"0%"`: | [unverified] |
| Blave sends no builder code today. | [Blave] |

## Sources

- [D:exchange] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/exchange-endpoint
- [D:info] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint
- [D:info-perps] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint/perpetuals
- [D:nonces] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/nonces-and-api-wallets
- [D:rate-limits] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits
- [D:tick] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/tick-and-lot-size
- [D:signing] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/signing
- [D:errors] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/error-responses
- [D:asset-ids] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/asset-ids
- [D:api-servers] https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/api-servers
- [D:builder-codes] https://hyperliquid.gitbook.io/hyperliquid-docs/trading/builder-codes
- [D:abstraction] https://hyperliquid.gitbook.io/hyperliquid-docs/trading/account-abstraction-modes
- [D:contract-specs] https://hyperliquid.gitbook.io/hyperliquid-docs/trading/contract-specifications
- [D:tpsl] https://hyperliquid.gitbook.io/hyperliquid-docs/trading/take-profit-and-stop-loss-orders-tp-sl
- [D:delisting] https://hyperliquid.gitbook.io/hyperliquid-docs/trading/delisting
- [D:referrals] https://hyperliquid.gitbook.io/hyperliquid-docs/referrals
- [D:staking-referral] https://hyperliquid.gitbook.io/hyperliquid-docs/referrals/proposal-staking-referral-program
- [SDK:…] https://github.com/hyperliquid-dex/hyperliquid-python-sdk at `8d8e554` (PyPI 0.24.1): `hyperliquid/exchange.py`,
  `hyperliquid/info.py`, `hyperliquid/utils/signing.py`, `examples/basic_agent.py`
- [M:2026-12-23] measured by Blave on the public mainnet and testnet APIs (`userAbstraction`, `spotClearinghouseState`,
  `clearinghouseState`, `portfolio`) over addresses taken from public recent trades, 2026-12-23
- [M:2026-12-19] measured by Blave with its own testnet accounts, 2026-12-19
- [M:2026-12-12] measured by Blave on the public mainnet API (`candleSnapshot`, `metaAndAssetCtxs`) and
  Binance `fapi/v1/klines` on 2026-12-12
- [M:2026-12-07] measured by Blave on the public mainnet API (`meta`, `perpDexs`, `l2Book`, `userAbstraction`)
  and Binance `fapi/v1/exchangeInfo` on 2026-12-07
- [Blave] Blave Agent design rule, not a Hyperliquid fact

Official docs read 2026-12-08; exchange endpoint, info endpoint and rate limits re-read 2026-12-12.

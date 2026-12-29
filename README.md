# Blave Quant Skill

Quant infrastructure for AI agents — the data layer and exchange-trading references your agent needs to research, backtest, and execute strategies. It gives your agent:

1. **Blave market data** — Crypto alpha indicators (holder concentration, whale hunter, taker intensity, and more), raw cross-exchange base data, Hyperliquid top trader tracking
2. **Taiwan stock data** — Daily and minute OHLCV, institutional flows, margin, shareholding, fundamentals, dividends, broker branch buy/sell (分點), market-wide TAIEX series
3. **Futures OHLCV** — CME / ICE (WTI, gold, Brent) and Taiwan Futures (TXF)
4. **BitMart Futures** — Trade perpetual futures contracts on BitMart
5. **BitMart Spot** — Buy and sell spot assets on BitMart
6. **OKX** — Spot and perpetual swap trading on OKX
7. **Bybit** — Spot and derivatives/perpetual swap trading on Bybit
8. **BingX** — Spot and perpetual swap trading on BingX
9. **Bitget** — Spot and futures trading on Bitget
10. **Binance** — Spot and USDS-M futures trading on Binance
11. **Bitfinex** — Spot, margin, and funding/lending on Bitfinex
12. **KuCoin** — Spot and futures trading on KuCoin
13. **Gate.io** — Spot and USDT-settled perpetual futures trading on Gate.io
14. **Bitunix** — USDT-M perpetual futures trading on Bitunix
15. **StockCoin** — USDT perpetuals on US / KR stocks, ETFs and commodities on StockCoin (no spot); plus US stock perps on Binance, Bybit, BingX and Bitget
16. **Hyperliquid** — USDC perpetuals on Hyperliquid; in Blave Agent, on cloud machines and in the desktop app (0.2.8 or newer)
17. **CoinW** — USDT-margined perpetual futures trading on CoinW

Official website: [https://blave.org](https://blave.org) | For more details, visit the [Blave Docs](https://blave.org/docs/en)

## Security

This skill is **documentation only** — it contains no executable code, scripts, or binaries.

- All files are plain Markdown (`.md`)
- No `package.json`, no scripts, no dependencies
- All API calls are made directly by your agent — this skill only provides the instructions
- Your API keys stay in your local `.env` file. This skill contains no executable code and does not transmit keys itself — however, following the instructions will cause your agent to send keys to Blave, BitMart, OKX, Bybit, BingX, Bitget, Binance, Bitfinex, KuCoin, Gate.io, Bitunix, CoinW and StockCoin APIs when making calls. We recommend using API keys with minimum required permissions and enabling IP whitelisting where possible.
- API request signing (HMAC-SHA256) is performed by your agent in code — the reference docs include `openssl`/`curl` shell examples for illustration only. No local shell tools are required by this skill.

You can inspect the full source at: [https://github.com/Blave-TW/blave-quant-skill](https://github.com/Blave-TW/blave-quant-skill)

---

## Install

```bash
npx -y skills add https://github.com/Blave-TW/blave-quant-skill -a openclaw -s blave-quant -y
```

The `-a openclaw -s blave-quant -y` flags skip the interactive picker — required for agents driving the install via tmux/SSH (the TUI breaks with arrow-key navigation in those environments). For `claude-code`, replace `-a openclaw` with `-a claude-code`.

## Update

Run the same install command again — it overwrites the existing skill in place.

```bash
npx -y skills add https://github.com/Blave-TW/blave-quant-skill -a openclaw -s blave-quant -y
```

Or just tell your agent: **"Update the blave-quant skill"** — the agent will run the command above on your behalf.

---

## Setup

### Blave API

#### 1. Get a Blave API Plan

Subscribe to the **API Plan** to get API access. First-time subscribers get a **14-day free trial** (credit card required).

👉 [https://blave.org/landing/en/pricing#api](https://blave.org/landing/en/pricing#api)

#### 2. Create Your Blave API Key

👉 [https://blave.org/landing/en/api?tab=blave](https://blave.org/landing/en/api?tab=blave)

#### 3. Add Blave Credentials

Add the following to your `.env` file:

```
blave_api_key=YOUR_API_KEY
blave_secret_key=YOUR_SECRET_KEY
```

---

### BitMart API (Futures & Spot)

#### 1. Create Your BitMart API Key

1. Register at **[https://www.bitmart.com/invite/cMEArf](https://www.bitmart.com/invite/cMEArf)** (if you don't have an account) then log in
2. Go to **Account → API Management**:
   👉 [https://www.bitmart.com/api-config/en](https://www.bitmart.com/api-config/en)
3. Click **Create API Key**
4. Set a label and enter a **Memo** (a passphrase you choose — required for signing requests)
5. Enable permissions:
   - **Read-Only** — for balance and order queries
   - **Spot Trade** — for spot buy/sell
   - **Futures Trade** — for contract trading
6. Complete 2FA and save your credentials:
   - **API Key**
   - **Secret Key** (shown only once — save it immediately)
   - **Memo** (the passphrase you entered)

#### 2. Add BitMart Credentials

Add the following to your `.env` file:

```
BITMART_API_KEY=YOUR_API_KEY
BITMART_API_SECRET=YOUR_SECRET_KEY
BITMART_API_MEMO=YOUR_MEMO
```

---

### OKX API

#### 1. Create Your OKX API Key

1. Register at **[https://okx.com/join/58510434](https://okx.com/join/58510434)** (if you don't have an account)
2. Go to **Account → API Management**
3. Click **Create API Key**
4. Enable permissions: **Read** + **Trade** (do NOT enable Withdraw)
5. Set a **Passphrase** (required for signing requests)
6. Save your credentials:
   - **API Key**
   - **Secret Key** (shown only once — save it immediately)
   - **Passphrase** (the one you just set)

#### 2. Add OKX Credentials

Add the following to your `.env` file:

```
OKX_API_KEY=YOUR_API_KEY
OKX_SECRET_KEY=YOUR_SECRET_KEY
OKX_PASSPHRASE=YOUR_PASSPHRASE
```

---

### Bybit API

#### 1. Create Your Bybit API Key

1. Register at **[https://partner.bybit.com/b/BLAVE](https://partner.bybit.com/b/BLAVE)** (if you don't have an account)
2. Go to **Account → API Management**
3. Click **Create New Key**
4. Enable permissions: **Read** + **Trade** (do NOT enable Withdraw)
5. Save your credentials:
   - **API Key**
   - **API Secret** (shown only once — save it immediately)

#### 2. Add Bybit Credentials

Add the following to your `.env` file:

```
BYBIT_API_KEY=YOUR_API_KEY
BYBIT_SECRET_KEY=YOUR_API_SECRET
```

---

### BingX API

#### 1. Create Your BingX API Key

1. Register at **[https://bingxdao.com/invite/SU0SEU/](https://bingxdao.com/invite/SU0SEU/)** (if you don't have an account)
2. Go to **Account → API Management**:
   👉 [https://bingx.com/en/account/api](https://bingx.com/en/account/api)
3. Click **Create API Key**
4. Enable permissions: **Read** + **Trade** (enable Withdraw only if you need internal transfers)
5. Save your credentials:
   - **API Key**
   - **Secret Key** (shown only once — save it immediately)

#### 2. Add BingX Credentials

Add the following to your `.env` file:

```
BINGX_API_KEY=YOUR_API_KEY
BINGX_SECRET_KEY=YOUR_SECRET_KEY
```

---

### Bitget API

#### 1. Create Your Bitget API Key

1. Register at **[https://www.bitget.com/](https://www.bitget.com/)** (if you don't have an account). Both **Classic** and **Unified Trading Account (UTA)** accounts are supported
2. Go to **Account → API Management**
3. Click **Create API Key**
4. Set a **Passphrase** (required for signing requests)
5. Enable permissions: **Read** + **Trade** (do NOT enable Withdraw)
6. Save your credentials:
   - **API Key**
   - **Secret Key** (shown only once — save it immediately)
   - **Passphrase** (the one you just set)

#### 2. Add Bitget Credentials

Add the following to your `.env` file:

```
BITGET_API_KEY=YOUR_API_KEY
BITGET_SECRET_KEY=YOUR_SECRET_KEY
BITGET_PASSPHRASE=YOUR_PASSPHRASE
```

### Bitunix API

#### 1. Create Your Bitunix API Key

1. Register at **[https://www.bitunix.com/](https://www.bitunix.com/)** (if you don't have an account). One-way and hedge position modes, cross and isolated margin are all supported
2. Go to **API Management** and create a key with the purpose **Trading API**
3. Enable permissions: **Trade** (do NOT enable Withdraw). A key created as "Bind Third-Party App" is read-only
4. Save your credentials:
   - **API Key**
   - **Secret Key** (shown only once — save it immediately)

#### 2. Add Bitunix Credentials

Add the following to your `.env` file:

```
BITUNIX_API_KEY=YOUR_API_KEY
BITUNIX_SECRET_KEY=YOUR_SECRET_KEY
```

### CoinW API

#### 1. Create Your CoinW API Key

1. Register at **[https://www.coinw.com/](https://www.coinw.com/)** (if you don't have an account). The merged position layout is required; split positions are not supported by Blave Agent
2. Go to **API Management** and create a key. A new key is read-only
3. Enable permissions: **Futures trade** (do NOT enable Withdraw)
4. Save your credentials:
   - **API Key**
   - **Secret Key** (shown for a limited time — save it immediately)

#### 2. Add CoinW Credentials

Add the following to your `.env` file:

```
COINW_API_KEY=YOUR_API_KEY
COINW_SECRET_KEY=YOUR_SECRET_KEY
```

### Hyperliquid (Blave Agent)

There is no key to create or paste. Open the connect exchange box: on the Blave web page for your cloud machine, or in the Blave desktop app (0.2.8 or newer) for that computer or your cloud machine. Then sign with MetaMask in a computer browser. The account mode on Hyperliquid must be **standard**. Never give anyone, or any agent, your wallet's private key.

---

## Usage Examples

### Blave Market Data

- "Use Blave to check the Holder Concentration trend for BTCUSDT over the past week"
- "Use Blave to fetch the alpha table and find the top 5 coins with the highest holder concentration"
- "Use Blave to get the Whale Hunter signal for ETHUSDT using score_oi"
- "Use Blave to check the current market direction and capital shortage indicators"
- "Use Blave to fetch 1h candlestick data for BTCUSDT over the past 3 months"

---

- "用 Blave 幫我看 BTCUSDT 的籌碼集中度過去一週的趨勢"
- "用 Blave 抓 alpha table，篩選出籌碼集中度最高的前 5 個幣"
- "用 Blave 查 ETHUSDT 的巨鯨警報，score_type 用 score_oi"
- "用 Blave 看一下目前市場方向和資金稀缺指標"
- "用 Blave 抓 BTCUSDT 過去三個月的 K 線（1h）"

---

### BitMart Futures

- "Open a long position on BTCUSDT with 10x leverage, 0.01 BTC, market order"
- "Check my current futures positions on BitMart"
- "Set a take profit at 100000 and stop loss at 90000 for my BTCUSDT long"
- "Cancel all open orders for ETHUSDT futures"

---

- "用 BitMart 開一個 BTCUSDT 10 倍槓桿多單，0.01 BTC，市價"
- "查看我目前的 BitMart 合約倉位"
- "幫我的 BTCUSDT 多單設定止盈 100000、止損 90000"
- "取消 ETHUSDT 所有掛單"

---

### BitMart Spot

- "Buy 100 USDT worth of BTC on BitMart spot"
- "Sell 0.5 ETH at 4000 USDT limit order on BitMart"
- "Show my BitMart spot balance"
- "Cancel my open BTC buy order"

---

- "用 BitMart 現貨買 100 USDT 的 BTC"
- "用 BitMart 現貨掛限價單賣 0.5 ETH，價格 4000"
- "查看我的 BitMart 現貨餘額"
- "取消我的 BTC 現貨買單"

---

### OKX

- "Buy 100 USDT worth of BTC on OKX spot"
- "Open a long position on BTC-USDT-SWAP with 10x leverage on OKX"
- "Check my OKX account balance"
- "Set take profit at 100000 and stop loss at 90000 for my OKX BTC swap position"

---

- "用 OKX 現貨買 100 USDT 的 BTC"
- "用 OKX 開 BTC 永續合約 10 倍槓桿多單"
- "查看我的 OKX 帳戶餘額"
- "幫我的 OKX BTC 永續倉位設定止盈 100000、止損 90000"

---

### BingX

- "Buy 50 USDT worth of BTC on BingX spot"
- "Open a long position on BTC-USDT with 10x leverage on BingX"
- "Check my BingX account balance (fund, spot, and swap)"
- "Place a TWAP order to buy 0.1 BTC over 30 minutes on BingX"

---

- "用 BingX 現貨買 50 USDT 的 BTC"
- "用 BingX 開 BTC-USDT 永續合約 10 倍槓桿多單"
- "查看我的 BingX 帳戶餘額（資金、現貨、合約）"
- "用 BingX 的 TWAP 分批買入 0.1 BTC，30 分鐘內完成"

---

### Bitget

- "Buy 100 USDT worth of BTC on Bitget spot"
- "Open a long BTCUSDT futures position with 10x leverage on Bitget"
- "Check my Bitget account balance"
- "Show my Bitget futures positions"

---

- "用 Bitget 現貨買 100 USDT 的 BTC"
- "用 Bitget 開 BTCUSDT 合約 10 倍槓桿多單"
- "查看我的 Bitget 帳戶餘額"
- "查看我的 Bitget 合約倉位"

---

### Binance

- "Buy 100 USDT worth of BTC on Binance spot"
- "Open a long BTCUSDT futures position with 10x leverage on Binance"
- "Check my Binance account balance"
- "Set take profit and stop loss for my Binance BTC futures position"

---

- "用 Binance 現貨買 100 USDT 的 BTC"
- "用 Binance 開 BTCUSDT 合約 10 倍槓桿多單"
- "查看我的 Binance 帳戶餘額"
- "幫我的 Binance BTC 合約倉位設定止盈止損"

---

### Binance API Setup

#### 1. Create Your Binance API Key

1. Register at **[https://www.binance.com/](https://www.binance.com/)** (if you don't have an account)
2. Go to **Account → API Management**
3. Click **Create API**
4. Enable permissions: **Enable Reading** + **Enable Spot & Margin Trading** + **Enable Futures** (do NOT enable Withdraw)
5. Save your credentials:
   - **API Key**
   - **Secret Key** (shown only once — save it immediately)

#### 2. Add Binance Credentials

Add the following to your `.env` file:

```
BINANCE_API_KEY=YOUR_API_KEY
BINANCE_SECRET_KEY=YOUR_SECRET_KEY
```

---

## Disclaimer

This skill is provided for informational and automation purposes only. It does not constitute financial, investment, or trading advice. Cryptocurrency trading — especially futures and leveraged products — involves substantial risk of loss and may not be suitable for all users. Past performance is not indicative of future results.

By using this skill, you acknowledge that:

- All trading decisions are solely your own responsibility
- The authors and maintainers of this skill are not liable for any losses incurred
- You should consult a qualified financial advisor before making investment decisions

**本 Skill 僅供資訊參考與自動化操作使用，不構成任何投資建議。加密貨幣交易（尤其是合約與槓桿產品）具有高度風險，可能導致重大損失。過去績效不代表未來結果。使用本 Skill 即表示您同意，所有交易決策均由您自行負責，作者與維護者不對任何損失承擔責任。**

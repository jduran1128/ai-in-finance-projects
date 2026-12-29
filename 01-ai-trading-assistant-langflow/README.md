# AI Trading Assistant (Langflow)

**Langflow, OpenRouter (gpt-4o-mini), Yahoo Finance and Google News data, simulated paper account** · November 2026

## Goal
Build an AI assistant for a university investment club that turns a client's plain-English request into an NVIDIA (NVDA) trade on a $100,000 paper account, while following the club's rules.

## How it works
1. **Market Snapshot** pulls NVDA's latest price, trend signal and volatility.
2. **News Analyst** (an AI agent) reads recent headlines and rates the sentiment.
3. **Trading Brief** (which I built) combines the snapshot, the news analysis, the house rules and the client's request.
4. **NVDA Trading Assistant** (an AI agent I built) decides on an order and explains it in a fixed four-line format: client request, order, reason, risk.
5. **Paper Order check** re-verifies the order in code (whole shares, the $5,000 cap, buying power) before simulating it.
6. **Order Ticket** (which I built) shows the final result.

**House rules:** use the client's exact amount; no order over $5,000 (reduce it and say so); no short selling; when asked for advice, follow the trend signal and news sentiment.

## Results
All runs showed NVDA in a **downtrend** with **negative** news sentiment and **53.9%** volatility.

| Request | AI decision | Result | Shares |
|---|---|---|---|
| Buy $3,000 of NVDA | BUY $3,000 | Bought at about $153.43 | 19 |
| Buy $8,000 of NVDA | BUY $5,000 (capped by rule 2) | Bought at about $153.22 | 32 |
| Sell 10 shares of NVDA | HOLD (account held 0 shares, so this would be a short sale) | No order | 0 |
| Should I buy NVDA today? | HOLD (downtrend + negative news, no shares to sell) | No order | 0 |

## What I learned
- **The AI decides, code enforces.** The agent only said "BUY $3,000"; the order box did the share math ($3,000 ÷ $153.43 = 19.55, rounded down to 19). Keeping hard limits in code means a model mistake can't push through an order the club doesn't allow.
- **Models don't always follow every instruction.** The agent capped the $8,000 order correctly but never said it reduced the order, even after I added that instruction twice.
- **Limits have to match everywhere.** If the cap changes in the prompt but not in the code check (or the reverse), the AI and the safety check disagree.

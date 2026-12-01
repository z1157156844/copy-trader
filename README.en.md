# Copy Trader — managed multi-exchange copy trading

**No software download.** You keep your funds in your own exchange account and hand over one
API key that can **trade but never withdraw**. I run the engine on my own execution host and
mirror the lead trader you pick, at the multiplier you set. Monthly subscription, cancellable
at any time — the fastest way to stop is to delete the key in your exchange backend.

![dashboard](assets/screenshots/01-panel.png)

## What this is

You bring the account, I bring the execution.

| | You | Me |
|---|---|---|
| Funds | in your exchange account, untouched by me | — |
| Withdrawal | your key has no withdrawal scope | — |
| Trading | you authorise one account | the engine trades that account |
| Who to follow | your choice of lead, or your own other account | Binance / OKX / Gate |
| Visibility | read-only dashboard, 24/7 | every action logged |

Multiple accounts and multiple leads are supported; each account has its own multiplier, risk
limits and ledger.

## Why the engine is not distributed

The engine runs only on my host — it is not packaged, not open-sourced, and not shared.

- A copy-trading tool in wide circulation means everyone hits the same price in the same
  second. Slippage turns a good signal into a losing trade.
- Upgrades and venue changes happen in one place. You install nothing and track no releases.
- **You do not have to trust my code — you only have to trust your key's scope.** Read +
  futures-trade only, never withdrawal, bound to an IP allowlist. If anything looks wrong,
  delete the key in your exchange backend and my access dies instantly, without my consent.

> I will never ask for your password, fund password, 2FA code, or withdrawal permission.
> Anyone asking for those in my name is a scammer.

## Getting started

1. A **futures** account (USDT-margined perp) on Binance, OKX or Gate.
2. Create an API key with **read + futures trade only** (no withdrawal), pinned to my egress IP.
3. Tell me the lead, the per-account multiplier, the cap per account, and start in
   `listen` mode for a day.

## How sizing works

The engine computes a **target position per account** and trades the delta — it does not
forward fills:

```text
new position            →  lead × k
add (same side grows)   →  mine + Δ × k
reduce (same side)      →  mine × (after / before)      # ratio, not absolute delta
lead goes flat          →  0
flip                    →  close, then open
```

The result is clamped to `[0, lead × k]` (or `[lead × k, 0]` for shorts), which kills two
expensive failure modes: overshooting the lead's exposure, and opening a position in the
opposite direction when the lead merely trimmed. Leverage mirrors the lead, capped by your
risk limit.

## Safety

- per-order / per-symbol / per-account notional caps, min lot, margin check, signal age, cooldown
- ambiguous order results are **never retried**: marked unknown, reconciled by client id, and new
  entries on that account halt until a human looks at it
- drawdown limit pauses new entries automatically
- every action, including the reason for every *skip*, is written to an operation log
- **no withdrawal code path exists** — the key has no such scope

## Screenshots

| Ledger (real-fill reconciliation + latency) | History |
|---|---|
| ![ledger](assets/screenshots/04-ledger.png) | ![history](assets/screenshots/05-history.png) |

Captured from the running service. API keys are masked in the UI by design — there is no way
to display one in full.

## Honest limits

- **No capital protection, no return guarantee.** Copying scales the lead's losses, fees and
  slippage equally. Risk only what you can afford to lose entirely.
- **Binance lead data is minutes behind** — that cadence is Binance's, not the tool's. OKX
  public positions are usually 1–3 s. For scalping that gap is fatal; for swing trading it is tolerable.
- Binance and Gate lead data come from unofficial web endpoints and can break on a redesign.
  When they break the service reports an error and stops; it does not silently skip.
- The execution host must stay online. Outages are not back-filled; only new signals are followed.
- This is an execution service, not investment advice, and no returns are promised.

## Contact

| | |
|---|---|
| Telegram | [@KHZB12233](https://t.me/KHZB12233) |
| QQ group | **675535596** (Copy-trader) |

<img src="assets/qq-group.png" width="240" alt="QQ group 675535596">

**Never paste an API key into a group chat** — it is never needed, not even to me.

## Disclaimer

Leveraged futures can lose more than your deposit. The lead's strategy may lose money; this
service only executes what you configure. Nothing here is investment advice. Check that
automated trading is permitted where you live, and only use accounts you are authorised to operate.

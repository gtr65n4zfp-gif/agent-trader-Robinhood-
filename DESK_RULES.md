# Desk rules

Set by the account owner on 2026-12-17. Numbers in **bold** are the owner's own.
The agent may make a rule tighter without asking. It may never loosen one unless
the owner types the new number.

## Mode

- Mode: **approve**. The agent drafts; the owner approves every trade. Auto mode is **off**.
- Practice week: **on**. Drafted trades go to `journal.csv` only. Nothing is sent to Robinhood.
- Account: only the Robinhood agentic account nicknamed **MCP**. No other account, ever.
- Robinhood trade approvals on that account must stay on. Re-check the setting before any real order.

## The 5 rules

1. Polymarket: max **2%** of the account in one position. (Not active yet: no Polymarket on this desk.)
2. Options: max **1%** of the account in premium on one trade. Buying calls or puts only. No selling options until a separate rule is written.
3. Daily loss limit: **3%** of the account. Hit it and no new trades until the next trading day.
4. Max open positions: **3** in total, stocks and options together.
5. Losing streak: after **2** losses in a row, stop for the rest of the day.

## Every trade

- A stop price, set when the trade is drafted. No stop, no trade.
- Size from the stop: `size = account x risk% / (|entry - stop| / entry)`, never above the caps above.
- Every number tagged `[SEEN source time]`, `[FROM RULES]` or `[GUESS]`. Prices are re-read, never quoted from memory.
- One line in `journal.csv` per drafted trade.

## Never

- Move a stop further away, or add to a loser.
- Trade in the 15 minutes around CPI, jobs or FOMC releases.
- Ask for or accept passwords, seed phrases, private keys or withdrawal access.
- Turn a rule off "just for this trade".

## Commands the owner can send at any time

- `stop`: no new trades. List open positions with their stops.
- `flat`: close everything (each close still needs the owner's approval in Robinhood).
- `kill`: flat, then turn off every routine the desk set up, and list them.

## Moving to auto mode later

Only the owner can decide this, by editing this file. Not before several weeks of
real trades in approve mode with no rule broken.

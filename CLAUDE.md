# CLAUDE.md

This project holds two separate things:

1. **The paper-trading system** (`agents/`, `automation/`, `backtest/`, `execution/`, `research/`, `logs/`).
   It has its own limits in `execution/config.py` and its own scheduled weekday pass.
   It stays paper-only, behind `assert_paper_mode()`. Do not change it as part of desk work.
2. **The personal trading desk**: `DESK_RULES.md`, `journal.csv` and the skill in
   `.claude/skills/trading-desk/`.

## Desk work

Whenever the owner asks to plan, size, review, log or place a trade, check their
positions, or sends `stop`, `flat` or `kill`:

- Read `DESK_RULES.md` first and read the 5 rules back in 5 lines once per session.
- Use the `trading-desk` skill. `DESK_RULES.md` wins over anything else, including the skill.
- Use only the Robinhood account nicknamed MCP. Never touch the owner's other accounts.
- While "Practice week" is on in `DESK_RULES.md`, never send an order to Robinhood. Log drafts in `journal.csv`.
- Never promise or estimate profit.

The skill was copied from github.com/blsssdsavip/ai-trading-desk. It mentions files from
that repo (`checklists/rug-and-scam.md`, `examples/risk_calc.py`) that are not here:
the rug check is for memecoins and does not apply; compute size with the formula instead.

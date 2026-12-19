# Regime Desk
A crypto regime dashboard on a 2–3 week window.

## Rules
- Informational only: no buy or sell advice, no price targets.
- Red means derisk, green means add.
- Phases: bear, accumulation, uptrend, euphoria, cooling.
- Paid model calls run on Sonnet with a Haiku fallback. Code pushes must not rerun them.
- Wallet addresses live only in the sealed `desk_private.bin`, never in plain text. This repo is public.

## Build and deploy
- GitHub Pages serves `main` at gameofnocks.github.io/regime-desk. The page and its data are encrypted.
- `tools/daily_run.py`: each morning; wallets, stories, data and brief. Makes paid calls.
- `tools/flows_fetch.py`: hourly money flows from public data.
- `tools/paper_engine.py`: hourly simulated book, with one paid review a day.
- Page only: `python3 tools/build_site.py --app <page.html> tools/site_pub.pem <out dir>`.
- The readable page source is not in this repo, only the encrypted `app.bin`.
- Jobs commit to `main` every hour: pull before you push.

## CURRENT STATE (19 Dec 2026)
- Done: v3 with the Conditions score; AIXBT removed.
- Open: whether to drop the Nansen panels. No Nansen key is set, so that job does nothing.
- Open: a push can still trigger paid calls if it changes `tools/paper_backtest.py` or its workflow, or the daily-run code before that day's run has succeeded.
- Open: the paper review and replay have no Haiku fallback.
- Next action: decide on the Nansen panels.

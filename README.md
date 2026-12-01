# Regime Desk

A private dashboard, served as a static site.

The page and its data are encrypted (`app.bin`, `data.bin`, `flows.bin`, `paper.bin`). Each file is locked with the site's
public key (`tools/site_pub.pem`), so anything can build an update without holding a secret. They open only in the owner's
browser, with a personal link and a passphrase. Neither is stored here. `key.json` holds the private key in locked form.

GitHub Actions keep the data current: `tools/daily_run.py` rebuilds the data files each morning, `tools/flows_fetch.py`
refreshes the money flows, and `tools/paper_engine.py` runs the paper desk. `tools/build_site.py --app` rebuilds the page.

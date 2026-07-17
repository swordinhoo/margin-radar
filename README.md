# Margin Radar

A private companion app to the competition tracker. It reads the tracker's live
data and shows, per site and per competition, the operator's payout structure
and the profit margin they're working towards:

- League table of sites ranked by margin kept at full sellout.
- Per-comp: ticket revenue vs total prize pool, payout %, and the full
  instant-win tier structure.

Reads data from the tracker's public feed — no separate scraper. Carley and
Red Lemon X are exact (their own figures); other sites are estimated.

## Hosting

Static site via GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

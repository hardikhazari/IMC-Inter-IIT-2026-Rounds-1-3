# IMC Autonomous Dealer Bot: Rounds 1–3

An introduction to market making for club members: write a bot that prices customer requests, manages inventory and hedges. It is adapted from Rounds 1–3 of the IMC challenge at the Inter IIT Tech Meet 15.0 ("Autonomous Dealer Bot: Strategize on market microstructure").

| Round | Products | New idea | Points (P) |
|---|---|---|---|
| 1 | A, B = 2A | Fair value, inventory, hedging | 200 |
| 2 | A–E, with a basket | Netting two risks, two-tier limits | 200 |
| 3 | A, B, C = A + B | Informed customers | 600 |

The rules are in `PS_Rounds_1-3/`. The original nine-round problem statement is not included here.

## Contents

| Path | What it is |
|---|---|
| `PS_Rounds_1-3/PROBLEM_STATEMENT_Rounds_1-3.md` / `.pdf` | **The rules for this edition.** §13 lists the changes from the original |
| `Round_1/GUIDE.md` | **Start here.** The problem in one page; assets A and B (B settles at 2 × A) and their relationship; what to exploit; market making, inventory and hedging; checks; every kit file explained |
| `Round_1/HINTS.md` | Where to point your work from day one: inventory, zero exposure, efficient hedging, buying RFQs for points, adapting to the opponent pool |
| `Round_1/official_kit/` | Official Round 1 kit: `rfq/` engine, `demo/` simulator, data, holdout data, rules, starter bot, `examples/`, `PARTICIPANTS.md` |
| `Round_2/GUIDE.md` | Round 2: assets A–E (C = 2A, D = 2B, E = C + D), two-tier limits, basket arbitrage, kit files |
| `Round_2/HINTS.md` | Where to point your work from day one: the same direction across A–E and two-tier limits |
| `Round_2/official_kit/` | Official Round 2 kit (`r2/`, shared `kit/` simulator) |
| `Round_3/GUIDE.md` | Round 3: assets A–C (C = A + B), named and **informed customers**, the RFQ history, kit files |
| `Round_3/HINTS.md` | Where to point your work from day one: adds informed customers: which RFQs are cheap, drift positions, protecting the average |
| `Round_3/official_kit/` | Official Round 3 kit (`r3/` with `r3_rfqs.csv`) |

The kits' code and data are unchanged from the competition material. Their `README.md` and `PARTICIPANTS.md` were edited to match this edition's rounds and scoring.

## Credits

The problem, kits and data come from IMC and the Inter IIT Tech Meet 15.0. The Rounds 1–3 version, guides and hints were prepared by [Raj-Karmhe](https://github.com/Raj-Karmhe).

## Quick start

Each kit runs on its own. You need Python 3.11 or later.

```bash
cd Round_1/official_kit
python -m venv .venv
.venv\Scripts\activate                      # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python demo/run_demo.py --bot demo/demo_participant.py        # Round 1

cd ../../Round_2/official_kit && python r2/r2_demo.py                       # Round 2 (same venv works)
cd ../../Round_3/official_kit && python r3/r3_demo.py                       # Round 3
```

On Windows, set `PYTHONUTF8=1` if the console shows encoding errors.

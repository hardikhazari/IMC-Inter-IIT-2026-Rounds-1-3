# Autonomous Dealer Bot: Rounds 1–3

Build a bot that runs its own trading desk. Customers ask for prices, your bot quotes them, and it has to manage whatever it ends up holding. It's a hands-on way to learn market making, and you don't need any trading experience to start.

There are three rounds, and each one builds on the last:

| Round | Products | What you'll learn | Points |
|---|---|---|---|
| 1 | A, and B = 2A | Fair value, inventory and hedging | 200 |
| 2 | A to E, including a basket | Handling two risks at once, with two sets of limits | 200 |
| 3 | A, B, and C = A + B | Spotting customers who know more than you do | 600 |

## Where to start

1. Read the [problem statement](PS_Rounds_1-3/PROBLEM_STATEMENT_Rounds_1-3.md) ([PDF](PS_Rounds_1-3/PROBLEM_STATEMENT_Rounds_1-3.pdf)). It covers the game, the three rounds and the scoring.
2. Read the [Round 1 guide](Round_1/GUIDE.md). It explains the products, what to look for and what each file does.
3. Run the demo below to watch the starter bot trade.
4. When you're ready to improve it, open the [Round 1 hints](Round_1/HINTS.md).

Rounds 2 and 3 work the same way: guide first, then hints.

## Run the demo

You need Python 3.11 or later.

**Windows (PowerShell):**

```powershell
cd Round_1/official_kit
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python demo/run_demo.py
```

**macOS or Linux:**

```bash
cd Round_1/official_kit
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python demo/run_demo.py
```

This plays the starter bot against two example dealers for about a minute, then shows how it did. Don't worry if it loses money in Round 1: it's a simple baseline, and beating it is your first goal.

To test your own bot, add `--bot myteam_round1.py`.

The same environment works for the other rounds:

```bash
cd ../../Round_2/official_kit
python r2/r2_demo.py

cd ../../Round_3/official_kit
python r3/r3_demo.py
```

If the Windows console shows encoding errors, run `$env:PYTHONUTF8=1` first.

## What's inside

| Folder | Contents |
|---|---|
| `PS_Rounds_1-3/` | The problem statement |
| `Round_1/`, `Round_2/`, `Round_3/` | A `GUIDE.md` and a `HINTS.md` for each round |
| `Round_*/official_kit/` | The starter bot, simulator, data and technical reference (`PARTICIPANTS.md`) |

## Credits

The problem, kits and data come from IMC and the Inter IIT Tech Meet 15.0. The code and data in the kits are unchanged; the documents were adapted for these three rounds. The guides and hints were prepared by [Raj-Karmhe](https://github.com/Raj-Karmhe).

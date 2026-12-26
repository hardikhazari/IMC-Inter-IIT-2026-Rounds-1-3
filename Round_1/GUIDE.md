# Round 1 guide (Beginner): Twins A and B

Read this before opening any code. It covers:
1. the problem in one page;
2. Round 1's assets and how they relate;
3. what to exploit;
4. market making, inventory management and hedging;
5. the checks before you submit;
6. every file in `official_kit/`: what it is and how to use it.

Sources: the Rounds 1–3 problem statement (`../PS_Rounds_1-3/`) and the official Round 1 kit (`official_kit/`). Numbers marked *measured* come from `demo_data.csv`. They describe the released history, not the live sessions.

---

## 1. The problem in one page

You write a **dealer bot**: one Python class, `Dealer`, with two methods.

| Method | Called | You return |
|---|---|---|
| `quote(orders, market, portfolio)` | at the start of each interval, and after every price update | `{order_id: price}`; `None` withdraws a quote |
| `hedge(market, portfolio)` | after every price update, and once after your fills arrive | `[(product_id, "BUY"/"SELL", quantity), ...]` to trade on the exchange now |

**A session:**
- A session is a run of 5-second **intervals**, with 10 exchange price updates per interval (every 0.5 s).
- Each interval, customers send **RFQs** (product, side, quantity). Every dealer sees the same RFQs. In the Round 1 demo there are 3 per interval.
- At the end of the interval, each RFQ goes to the **best price inside the customer's hidden limit**: a maximum distance from the exchange price, different for every order and never published. Lowest ask for a customer buy, highest bid for a customer sell, ties at random. Fills are all-or-nothing.
- After the last interval comes a **2-second final window**: no RFQs, only `hedge()`, and `market["closing"]` is `True`.
- Then every position is **settled** using the settlement rules.

**Score:** net PnL = cash (customer trades, exchange trades, fees, penalties) + positions × settlement prices − starting cash (100,000).

**Points (P = 200 in Round 1, quadratic in rank; N = number of teams, r = number of teams ranked above you, so 1st place has r = 0):**

| Ranking | Points |
|---|---|
| PnL | ((N − r) / N)² × P |
| Customer notional | ((N − r) / N)² × P/2 |
| Customer orders filled | ((N − r) / N)² × P/2 |

Only teams with a **positive average PnL** score at all, and exchange trades never count for volume or orders.

---

## 2. Assets and their relationship

| Asset | What it is | Settles at | Start price | Typical move per update (*measured*) | Limit (long / short) | Penalty per unit over | Fee per unit |
|---|---|---|---|---|---|---|---|
| **A** | Base asset: a random walk | its **last exchange price** | 100 | ±0.34 | 50 / 50 | 1.00 | 0.01 |
| **B** | Twin of A | **exactly 2 × A's settlement price** | 200 | ±0.68 | 25 / 25 | 2.00 | 0.02 |

**How A and B relate:**
- **At settlement:** B = 2A exactly. One B carries the same risk as two A.
- **On the exchange:** B trades *near* 2 × A, plus a gap that comes and goes.
- *Measured* for the gap `B − 2A`:
  - mean ≈ 0, sd ≈ 0.10;
  - it reverts with a half-life of about 1 interval (5 s): a gap mostly closes within 1–2 intervals.
- **Risk in one number:** A-exposure = position A + 2 × position B.
- **Limits in A-units:** 50 A = 25 B = 50 A-units. Both limits allow the same exposure.
- **Fees per unit of risk:** the same for both: 0.01 per A, and 0.02 per B = 0.01 per A-unit.

---

## 3. What to exploit

1. **Value B at 2 × A, not at B's own exchange price.** A customer's hidden limit is measured from B's exchange price. When B is rich (above 2A), a customer buying B accepts a price above B's true value; when B is cheap, a customer selling B gives it to you below value.
2. **Trade the gap.** When `B − 2A` is several standard deviations from 0 and beats the fees on both legs, sell the rich side and buy the cheap side in a 1 : 2 ratio. +1 B / −2 A has **no price risk**. It earns when the gap closes, or exactly at settlement, where the gap is 0.
3. **Net A and B against each other.** A customer who sells you B and one who buys A from you can cancel out (1 B ≈ 2 A) with no exchange fee.
4. **The one-move problem.** Matching happens at one price, but you learn about the fill only after prices move once more. One update moves A by about 0.34, while customer limits sit only about 0.03–0.30 from the exchange price. Hedging every fill at once pays that move every time. Offsetting fills, and quoting wide enough, protect you.
5. **The limits are small and penalties are charged at every interval boundary.** A customer fill of 10 B can push you past 25. Decline (`None`) RFQs you couldn't hedge back inside the limit.

---

## 4. Market making, inventory management, hedging

**Market making:**
- **Quote around fair value:** A = exchange price; B = 2 × A.
- **Pick the markup that balances win probability against margin.** A wider quote earns more per fill but falls outside more hidden limits and is beaten more often.
- **Learn the competition.** `on_customer_result(result)` gives every RFQ's winning price, including those you lost. Track how far from the exchange price the winners quote, and quote just inside when it pays.
- **Skew by inventory.** When long, bid lower and ask closer, so customers take your position off you for free.

**Inventory management:**
- Track A-exposure, not two positions.
- Keep exposure inside a band you're comfortable with, and act only outside it.
- Remember that customer fills can push you over a limit, and that penalties are charged at every boundary.

**Hedging:**
- Hedge net A-exposure, in whichever product has room in its limit.
- Each hedge costs a fee and locks in the move that has already happened, so don't hedge every tick.
- **Final window (`market["closing"]`):**
  - close unmatched exposure;
  - get inside the limits;
  - keep a matched +B / −2A pair only if its gap is in your favour.
- **Never crash.** An exception, a call over 1 s, or a wrong return type disconnects you for the session, and your positions stay open until settlement. Wrap both methods in `try/except`.

---

## 5. Checks before you submit

1. The file is named `<team_code>_round1.py`, holds a class `Dealer`, and `Dealer()` works with no arguments.
2. It imports only the standard library, numpy and `rfq.sdk`, and does no file, network, thread or process I/O.
3. It returns plain Python numbers, with prices through `round_quote` and quantities through `round_lot`.
4. It reads limits and fees from `market["products"]`, not hard-coded.
5. Every call takes well under 1 s.
6. `python demo/run_demo.py --bot <file>` passes the pre-flight check and ends with "✓ Your bot connected, quoted, traded, and stayed up for the whole session."
7. **Out of sample:**
   - several `--seed` and `--start-row` values;
   - a final test on `demo_data_holdout.csv`: `--data demo/demo_data_holdout.csv`.
8. **In `trades.csv`:** markup earned vs price moves paid, fees, penalties, and your final positions.

---

## 6. The kit, file by file (`official_kit/`)

| File | What it is | What's inside | How to use it |
|---|---|---|---|
| `README.md` | Setup | venv, install, the first demo command | Read first |
| `PARTICIPANTS.md` | **Technical reference** | Session timeline, exact call order, the fields of `orders`, `market`, `portfolio`, fills and results, exchange rules, rejection codes, output files, FAQ | Read §1–5 before coding |
| `demo/demo_participant.py` | **Starter bot** | A working `Dealer` with `quote()` and `hedge()`, settlement-aware fair value and limit helpers, with marked places for your logic | Copy it to `<team_code>_round1.py` and build on it |
| `demo/run_demo.py` | **Simulator** | Pre-flight check, then a real-time session against example dealers, then a report of your PnL, trades, fees, penalties and rejections | `python demo/run_demo.py --bot mybot.py`; options include `--seed`, `--start-row`, `--intervals`, `--rfqs`, `--data`, `--rules`, `--params`, `--check-only` |
| `demo/demo_exchange.py` | Demo exchange | Product specs for A and B (limits, penalties, fees); replays a price CSV and settles with the rules CSV | Read the specs |
| `demo/demo_data.csv` | Price history | `time_s, round, price_version, A, B`, 1,201 rows (120 intervals) | Measure volatility, the B − 2A gap and its decay |
| `demo/demo_data_holdout.csv` | Second history | Same format, an independent path | Final out-of-sample test only |
| `demo/demo_settlement_rules.csv` | Settlement rules | `A,LAST_PRICE` and `B,2*A` | Fair value and exposure |
| `examples/dealer.py` | Baseline opponent | Random markup of 0.03–0.20, flattens every position | The demo's opponents; a bar to beat |
| `rfq/sdk.py` | **The only kit module your bot may import** | `round_quote(price, tick, side)`, `round_lot(qty, lot)` | Import in your bot |
| `rfq/engine.py`, `exchange.py`, `runner.py`, `models.py`, `settlement.py`, `store.py` | The organisers' engine | Matching, limits, penalties, fees, settlement; the websocket exchange; the runner that calls your bot | Don't import. Read `engine.py` for the exact rules and `runner.py` for the exact call order |
| `requirements.txt`, `environment.json` | Environment | Pinned packages; time and message limits | `pip install -r requirements.txt` |
| `gitignore` | Ignore list | Output folders and caches | Rename to `.gitignore` if you version your work |

**Outputs of every demo run** (in `run_demo/`):
- `results.json`: final prices and every account.
- `trades.csv`: every trade. `price − reference_price` is your markup.
- `audit.sqlite`: every message.

**Workflow:**
1. Read this guide and `PARTICIPANTS.md` §1–5.
2. Analyse `demo_data.csv`.
3. Build on the starter: fair value → exposure → quotes → hedging → close.
4. Run the demo with several seeds and start rows.
5. Test on the holdout file.
6. Run the pre-flight check, then submit.

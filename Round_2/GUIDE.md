# Round 2 guide (Beginner): five products, two families, one basket

This guide covers:
1. what changed since Round 1;
2. Round 2's assets and how they relate;
3. what to exploit;
4. market making, inventory management and hedging;
5. the checks before you submit;
6. every file in `official_kit/`.

The game, API and scoring are as in Round 1 (`../Round_1/GUIDE.md` §1), with P = 200. Numbers marked *measured* come from `r2_data.csv`.

---

## 1. What changed since Round 1

- **Five products in two independent families,** plus a basket that joins them.
- **Two-tier position limits:**
  - during the session you may hold **twice** the end-of-session limit;
  - only the end-of-session limit applies at settlement;
  - the same penalty per unit applies at both.
- **The simulator moved:** it is now in a shared `kit/` folder, and the round's files are in `r2/`.

---

## 2. Assets and their relationships

| Asset | What it is | Settles at | Start price | Typical move per update (*measured*) | End limit | During-session limit | Penalty | Fee |
|---|---|---|---|---|---|---|---|---|
| **A** | Base asset 1 | its last price | 100 | ±0.32 | 50 | 100 | 1.00 | 0.01 |
| **B** | Base asset 2, **independent of A** | its last price | 50 | ±0.20 | 50 | 100 | 0.50 | 0.01 |
| **C** | Twin of A | **2 × A** | 200 | ±0.64 | 25 | 50 | 2.00 | 0.02 |
| **D** | Twin of B | **2 × B** | 100 | ±0.40 | 25 | 50 | 1.00 | 0.02 |
| **E** | Basket | **C + D = 2A + 2B** | 300 | ±0.74 | 20 | 40 | 3.00 | 0.03 |

**How they relate:**
- **Two independent risks.** A and B are unrelated (*measured* correlation of moves ≈ 0). Every product is a combination of them:

  | Product | A-weight | B-weight |
  |---|---|---|
  | A | 1 | 0 |
  | B | 0 | 1 |
  | C | 2 | 0 |
  | D | 0 | 2 |
  | E | 2 | 2 |

  Your whole risk is two numbers: **A-exposure** = Σ position × A-weight and **B-exposure** = Σ position × B-weight.
- **Gaps** (*measured*). Each formula product trades near its settlement value plus a gap that reverts, with a half-life of about 1.2 intervals:

  | Gap | sd |
  |---|---|
  | `C − 2A` | 0.11 |
  | `D − 2B` | 0.11 |
  | `E − C − D` | 0.11 |
  | `E − 2A − 2B` | 0.19 (it includes C's and D's gaps) |

- **Limits in exposure terms:**
  - A-exposure: 50 A = 25 C;
  - B-exposure: 50 B = 25 D;
  - a full E position of 20 is 40 A-units and 40 B-units, which fits inside the A and B limits, so E can always be hedged.

---

## 3. What to exploit

1. **Fair values from the formulas:**
   - fair C = 2A, fair D = 2B, fair E = 2A + 2B, all from **exchange** prices;
   - quote around these values, not around each product's own exchange price.
2. **Customer limits are measured from each product's own exchange price.** When a product is rich against its formula, customers buying it accept prices above fair value, and the reverse when it is cheap.
3. **Gap and basket trades:**
   - C against 2A, D against 2B, and E against C + D or against 2A + 2B;
   - each pair converges exactly at settlement, so large gaps are risk-free if they beat the fees and you have limit room.
4. **Netting across products.** A customer buying E and another selling C partly cancel (both carry 2 A-units). Net everything into the two exposures before hedging.
5. **Two-tier limits:**
   - use the larger during-session room to absorb customer flow;
   - plan to be inside the end-of-session limits before settlement;
   - the final window has only 3 price updates.
6. **The one-move problem is still there.** One update moves C and E by about 0.6–0.7, larger than most markups.

---

## 4. Market making, inventory management, hedging

**Market making:**
- Quote around formula fair values.
- Choose markups that balance win probability against margin, and learn competitors' winning prices from `on_customer_result`.
- Skew quotes by your A and B exposures.
- Give tighter quotes to RFQs that reduce your exposure: they save a hedge.

**Inventory management:**
- Manage two exposures, not five positions.
- **Check before quoting** that a fill would still be hedgeable inside the other products' limits. A big E position uses room in A and B, or in C and D.
- Watch both limit tiers. `market["products"][id]` has `interval_max_long/short` (during the session) and `max_long/short` (end).

**Hedging:**
- Hedge each exposure through the product with room and the lowest cost per unit of risk:
  - A-exposure costs 0.01 per unit via A or via C (0.02 per C = 0.01 per A-unit);
  - B-exposure costs 0.01 per unit via B or via D.
- Use a band, not continuous re-hedging.
- **Final window:**
  - reduce every position to its end limit;
  - close unmatched exposure;
  - keep only matched formula pairs whose gap favours you.
- Wrap everything in `try/except`: a crash leaves positions open until settlement.

---

## 5. Checks before you submit

1. The file is named `<team_code>_round2.py`, `Dealer()` works with no arguments, and it uses only allowed imports and no I/O.
2. It returns plain numbers, rounded with `round_quote` / `round_lot`.
3. It reads both limit tiers and the fees from `market["products"]`.
4. Its positions at settlement are inside the **end** limits: check the final positions in the demo report.
5. `python r2/r2_demo.py --bot <file>` passes the pre-flight check and ends with the ✓ line.
6. Tested with several `--seed` and `--start-row` values. Fit on one part of `r2_data.csv` and test on another.
7. `trades.csv`: no penalties, fees small next to your markup, and gap trades closing in your favour.

---

## 6. The kit, file by file (`official_kit/`)

| File | What it is | What's inside | How to use it |
|---|---|---|---|
| `README.md`, `PARTICIPANTS.md` | Setup and technical reference | As in Round 1, updated for two-tier limits | Read the two-tier limit sections |
| `r2/r2_participant.py` | **Starter bot** | `Dealer` for A–E, `SETTLES_AS = {C: 2A, D: 2B, E: C + D}`, a `limit_pair()` helper that picks the binding limit (during-session or final) | Copy it to `<team_code>_round2.py` |
| `r2/r2_demo.py` | **Simulator** with Round 2 defaults | Pre-flight check, then a real-time session, then a report | `python r2/r2_demo.py --bot mybot.py` (same options as Round 1) |
| `r2/r2_exchange.py` | Round 2 exchange | End limits, the 2× during-session multiple, penalties, fees | Read the specs |
| `r2/r2_data.csv` | Price history | `time_s, round, price_version, A, B, C, D, E`, 1,201 rows | Volatilities, the four gaps, half-lives |
| `r2/r2_settlement_rules.csv` | Rules | `A, B: LAST_PRICE`; `C: 2*A`; `D: 2*B`; `E: C + D` | Exposure table and fair values |
| `kit/run_demo.py`, `kit/replay_exchange.py` | Shared simulator and replay exchange | The demo engine behind `r2_demo.py` | Run through `r2_demo.py` |
| `examples/dealer.py` | Baseline opponent | Random markup of 0.03–0.20, flattens positions | A bar to beat |
| `rfq/sdk.py` | Allowed helpers | `round_quote`, `round_lot` | Import in your bot |
| `rfq/` (others) | The engine | Matching, two-tier limits, penalties, settlement, runner | Read, don't import |
| `requirements.txt`, `environment.json` | Environment | Pinned packages and limits | `pip install -r requirements.txt` |

**Workflow:**
1. Build the exposure table.
2. Measure the gaps.
3. Write fair values, exposures and limit checks.
4. Write quoting, then hedging, then the close.
5. Run the demo with several seeds and start rows.
6. Run the pre-flight check, then submit.

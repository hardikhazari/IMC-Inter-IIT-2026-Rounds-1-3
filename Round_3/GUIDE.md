# Round 3 guide (Moderate): a basket and informed customers

This guide covers:
1. what changed since Round 2;
2. Round 3's assets and how they relate;
3. what to exploit, informed customers above all;
4. market making, inventory management and hedging;
5. the checks before you submit;
6. every file in `official_kit/`.

The game, API and scoring are as in Round 1 (`../Round_1/GUIDE.md` §1), but **P = 600**, three times Round 1 or Round 2. Numbers marked *measured* come from `r3_data.csv` and `r3_rfqs.csv`.

---

## 1. What changed since Round 2

- **Fewer products:** two independent bases and one basket.
- **Named customers.** Every RFQ carries a `customer_id` from a fixed roster of 12, the same in the history and in every live session.
- **20 RFQs per interval:** *measured* about a third each on A, B and C, with quantities 2, 4 or 10.
- **Some customers are informed.** After an informed customer asks, the price tends to move in their direction over the following intervals, **whether or not anyone fills their RFQ**. The PS calls these "information-driven customers, who trade when they know something you don't".
- **An RFQ history,** `r3_rfqs.csv` (6,000 RFQs over 300 intervals), in step with `r3_data.csv`.
- **Two-tier limits,** as in Round 2.

---

## 2. Assets and their relationships

| Asset | What it is | Settles at | Start price | Typical move per update (*measured*) | End limit | During-session limit | Penalty | Fee |
|---|---|---|---|---|---|---|---|---|
| **A** | Base asset 1 | its last price | 100 | ±0.38 | 50 | 100 | 1.00 | 0.01 |
| **B** | Base asset 2, **independent of A** | its last price | 50 | ±0.20 | 50 | 100 | 0.50 | 0.01 |
| **C** | Basket | **A + B** | 150 | ±0.43 | 25 | 50 | 1.50 | 0.02 |

**How they relate:**
- **Two independent risks.** A and B are unrelated (*measured* correlation of moves ≈ 0).
- **C is one A plus one B:**
  - A-exposure = pos A + pos C;
  - B-exposure = pos B + pos C.
- **The gap** `C − A − B`: *measured* sd ≈ 0.10, reverting with a half-life of about 1 interval. It is exactly 0 at settlement.
- **Hedging C uses both other limits.** 25 C (the end limit) needs 25 A and 25 B to hedge, which fits inside their 50 limits.
- **Trends from informed flow.** *Measured* over the 300-interval history, A ranged from 89.5 to 151.6, much wider than in Rounds 1–2. Part of that move is informed flow.

---

## 3. What to exploit

### Carried over from Rounds 1–2
- **Fair value C = A + B** from exchange prices.
- **Trade C's gap** against A + B when it beats the fees.
- **Net exposures, two-tier limits, and the one-move problem,** exactly as in Round 2.

### Informed customers: the main edge of Round 3
1. **Find them in the history.**
   - For every RFQ in `r3_rfqs.csv`, compute its product's price move over the next H intervals, signed by the customer's side (+ when a buyer is followed by a rise).
   - Average per `customer_id`, with a standard error. Try H = 5, 10, 20, 30.
   - This is a first look, not a final answer. The windows overlap and several customers trade at once, so the averages are noisy and some informed customers will not stand out.
   - For a sharper test, regress each interval's price move on every customer's recent signed notional (quantity × price, + for buys, − for sells), all customers together. Remember that an RFQ for C can move both A and B.
2. **Check it is real.**
   - Split the history into halves: the same customers should show the same sign and a similar size in both.
   - Among 12 customers, one at about 2 standard errors happens by chance.
3. **Measure the effect:**
   - its size per RFQ, and whether it scales with quantity and price;
   - how many intervals it lasts;
   - how an RFQ for C moves A and B.
4. **Use it three ways:**
   - **Quoting.** Selling to an informed buyer means selling something about to rise: quote wider or decline. Uninformed customers are safe to quote tightly, and they give you the volume and order points.
   - **Fair value.** Fair value = current price + the drift still expected from informed RFQs in force. Quote everyone around it.
   - **Positioning.** Don't hedge to zero. Hold exposure in the direction of the predicted drift, sized by your confidence and your limits.
5. **Mind the clock.** Drift predicted beyond the last interval is worth nothing. Count only what arrives before settlement.
6. **The signal is public.** Every team sees the RFQs, and the move happens whether or not anyone fills. Edge comes from using it better.

**Where to put it.** `r3_participant.py` has a `CUSTOMER_EDGE` table: extra markup per `customer_id`. That is the simplest start. A predicted-drift fair value is the stronger version.

---

## 4. Market making, inventory management, hedging

**Market making:**
- Quote around drift-adjusted fair values.
- Learn competitors' winning prices from `on_customer_result`.
- With 20 RFQs per interval, look for offsetting flow.
- Avoid filling informed customers cheaply.

**Inventory management:**
- Your target is the drift-implied exposure, not zero.
- Keep it inside the during-session limits (100 A, 100 B, 50 C).
- Reach the end-of-session limits (50, 50, 25) by the close.
- Cap the position any single signal can create.

**Hedging:**
- Hedge the gap between your exposure and the target, through A and B (or C for a combined move), with a band.
- **Final window:** the drift no longer pays, so flatten to the end limits.
- Holding drift positions widens the spread of your results. A negative *average* PnL scores zero, so keep the worst sessions in view.
- Wrap everything in `try/except`.

---

## 5. Checks before you submit

1. The file is named `<team_code>_round3.py`, `Dealer()` works with no arguments, it uses only allowed imports and no I/O, and it returns plain numbers.
2. The informed customers are verified on both halves of the history.
3. Behaviour stays sensible if a customer you think is informed is not: positions are capped.
4. Every call stays fast with 20 RFQs per interval.
5. `python r3/r3_demo.py --bot <file>` passes the pre-flight check, tested on several `--start-row` stretches you didn't fit on and several `--seed` values.
6. `trades.csv`: small losses on informed customers' fills, drift positions earning on average, and the end limits met.

---

## 6. The kit, file by file (`official_kit/`)

| File | What it is | What's inside | How to use it |
|---|---|---|---|
| `README.md`, `PARTICIPANTS.md` | Setup and technical reference | Updated for customer IDs and the RFQ history | Read the customer and RFQ-history sections |
| `r3/r3_participant.py` | **Starter bot** | `Dealer` for A–C, `SETTLES_AS = {"C": {"A": 1, "B": 1}}`, an empty `CUSTOMER_EDGE` table, limit helpers | Copy it to `<team_code>_round3.py`, fill in `CUSTOMER_EDGE`, then build drift logic |
| `r3/r3_demo.py` | **Simulator** with Round 3 defaults | Pre-flight check, then a real-time session that **replays the history's RFQs, customer IDs included,** alongside its prices | `python r3/r3_demo.py --bot mybot.py --start-row N --seed S` |
| `r3/r3_exchange.py` | Round 3 exchange | Specs (both limit tiers, penalties, fees); replays `r3_data.csv` and `r3_rfqs.csv`, with hidden limits 0.05–0.25 drawn at random | Read the specs and the RFQ alignment |
| `r3/r3_data.csv` | Price history | `time_s, round, price_version, A, B, C`, 3,001 rows (300 intervals) | Volatility, the C gap, price moves after RFQs |
| `r3/r3_rfqs.csv` | **RFQ history** | `interval_id, order_id, customer_id, product_id, side, quantity`, 6,000 rows; `interval_id` matches the data's `round` | Find and measure the informed customers |
| `r3/r3_settlement_rules.csv` | Rules | `A, B: LAST_PRICE`; `C: A + B` | Fair values and exposures |
| `kit/run_demo.py`, `kit/replay_exchange.py` | Shared simulator and replay exchange | As in Round 2 | Run through `r3_demo.py` |
| `examples/dealer.py`, `rfq/`, `requirements.txt`, `environment.json` | As in Rounds 1–2 | | `rfq/sdk.py` is the only import allowed |

**Joining the two files.** RFQs with `interval_id = i` arrive at the start of the interval whose price rows have `round = i`. The row with `price_version = 10 × (i − 1) + 1` is the price the customer saw, and the rows after it show what happened next.

**Workflow:**
1. Run the per-customer drift study, with the split-half check.
2. Write the drift model: size, lifetime, product mapping.
3. Add drift-adjusted fair values and quotes, then target-exposure hedging, then the close.
4. Run the demo on stretches you didn't fit on.
5. Run the pre-flight check, then submit.

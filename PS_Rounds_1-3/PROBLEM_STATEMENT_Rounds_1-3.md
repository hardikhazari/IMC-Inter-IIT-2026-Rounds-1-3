# Autonomous Dealer Bot: Strategize on market microstructure

**Club edition, Rounds 1–3. Adapted from the Inter IIT Tech Meet 15.0 problem statement.**

> This document is the official problem statement cut down to **Rounds 1–3**. The wording is the official one wherever it still applies. The round specifications in §5 come from the official Round 1–3 development kits (`Round_1/official_kit/`, `Round_2/official_kit/`, `Round_3/official_kit/`). Every change from the official PS is listed in [§13](#13-changes-from-the-official-problem-statement). The original is not included in this repository.

---

## 1. Introduction

This challenge is an introduction to market making for club members. It is adapted from the problem statement IMC set for the Inter IIT Tech Meet 15.0, and uses the first three of its nine rounds.

## 2. Problem statement

Build an autonomous dealer bot that intelligently prices customer requests, competes against other dealers to win trades, and manages inventory risk to maximise net profit over repeated trading sessions. Customers enter the market with requests to buy or sell an asset at a given time, and every participating dealer receives the same request simultaneously. Your bot must independently evaluate each opportunity, decide whether to participate, and determine the price at which it is willing to trade. Since the best eligible price wins the trade, the bot must strike a balance between quoting competitively enough to secure transactions and maintaining sufficient margins to remain profitable.

Every successful trade changes the bot's inventory position, introducing exposure to future price movements. The bot must continuously monitor its holdings, assess the associated market risk, and decide whether to hedge its position through subsequent trades or retain it in anticipation of favourable price movements.

The bot must operate autonomously across multiple trading sessions, processing incoming customer requests, generating quotes, executing trades, and adjusting its inventory strategy without manual intervention once a session begins. Its decision-making framework should adapt to evolving market conditions and balance trade execution, profit margins, inventory exposure, and risk management.

## 3. The challenge

You run a **dealer**: a market maker that customers come to when they want to trade.

- **Customers broadcast requests for quote (RFQs).** Each RFQ names a product, a direction (buy or sell), a quantity and a response deadline. Every dealer receives the same RFQ and may quote a price or decline.
- **The customer picks the best eligible price.** For a customer buy, the lowest ask wins; for a sell, the highest bid wins. Ties are broken at random.
  - "Eligible" means the price is within that customer's hidden limit: a maximum distance from the exchange price at the moment of matching, unique to each order and never published.
  - Example: a customer wants to buy 10 lots, and the dealers quote 10, 11 and 12. The customer takes 10, but only if 10 is within their limit (say, at most 0.158 above the exchange price). If not, nobody trades.
- **Winning a trade gives you a position, and with it risk.** You can hedge on the exchange (which costs fees) or hold the position, hoping later customer flow offsets it.
- **At the end of each session, every position is valued at its settlement price.** Your result is your **net PnL**: customer trades, hedging costs, fees, penalties and the value of your positions at settlement.

**What separates good bots:**
- **Competitive pricing:** tight enough to win, wide enough to earn.
- **Avoiding adverse selection:** trades that look good but aren't.
- **Smart hedging:** what to hedge, when, and at what cost.
- **Staying inside the risk limits.**

## 4. Dates of the rounds

There are **3 rounds in two difficulty tiers**. You get time to improve your bot between rounds. Dates are subject to change; any change will be announced on the club's official channel.

| Round | Date | Days from previous round | Tier | Round points |
|---|---|---|---|---|
| Round 1 | To be announced | – | Beginner | 200 |
| Round 2 | To be announced | 5 days | Beginner | 200 |
| Round 3 | To be announced | 4 days | Moderate | 600 |

| Milestone | Date |
|---|---|
| Kick-off: competition repository, dev kit, and Round 1 data released | With PS |
| Submission deadline for each round | EoD (11:59 pm) of the day on which the round occurs |
| Final submission deadline of report | To be announced |
| Presentation | To be announced |

| Tier | Rounds | What to expect |
|---|---|---|
| Beginner | 1–2 | Published fixed relationships (e.g. B settles at 2 × A), several independent groups, baskets, inventory management |
| Moderate | 3 | A published basket (C = A + B), independent products, mean-reverting spreads, and customer behaviour to be estimated from data |

- All products are cash securities; there are no options.
- In these rounds, prices move independently of what dealers do. Hedging is simple execution at the exchange price.
- Customers: behaviour becomes more varied. From Round 3 it includes information-driven customers, who trade when they know something you don't.
- Any change to the API or the trading rules for a round is announced with that round's data release.

### Round conduct

**How a round runs:** Round x−1 ends → Round x data released (data, settlement rules, demo exchange) → development window (build, and test on the product specifications) → submission deadline → Round x evaluated (repeated sessions, reset portfolios) → results.

- **Data release.** When round x − 1 is complete, you receive the data for round x. Round 1's data comes with the kick-off.
- **Development window.** Improve your bot and test it locally with the development simulator.
- **Submission.** Upload `<team_code>_<round_name>.py` before the deadline.
- **Evaluation.** The organisers run your bot, with no manual intervention, across repeated sessions:
  - each with configurations you haven't seen, drawn from the same model as the released data;
  - each starting from a reset portfolio.
- **Results.** A public leaderboard per round (each team's net PnL, customer orders and customer notional), plus, privately to each team, its own trades and results for every session. Other teams' trades and quotes, the full audit log and the session seeds are not shared.

### Data you receive for each round

| File | Contents |
|---|---|
| `data_round_x.csv` | Historical prices of every product in round x: a simulated history from the same price model as the live sessions, at the live resolution. Columns: `time_s, round, price_version, <one column per product>`. Use it to estimate volatility, correlations, spreads and lead–lag. |
| `settlement_rules_round_x.csv` | How each product settles: `LAST_PRICE`, or an exact formula of other products' settlement prices (e.g. `B = 2*A`, `BASKET = 0.5*A + 0.5*C`). Exact relationships are published where they exist; statistical relationships must be estimated from the data. |
| Product specifications | Tick size, lot size, position limits, breach penalties and exchange fees per product. Also available live to your bot in `market["products"]`. |

**The live sessions follow different random paths from the released history.** The data tells you how products behave, not what the prices will be.

## 5. Round specifications

These come from the official development kit of each round. Every number is also in that kit's exchange file and is sent live in `market["products"]`. All products have tick size 0.01 and lot size 1.

### Round 1 (Beginner): kit `Round_1/official_kit/`, data `demo/demo_data.csv`

| Product | Settles at | Position limit (long / short) | Breach penalty per unit | Exchange fee per unit |
|---|---|---|---|---|
| A | `LAST_PRICE` | 50 / 50 | 1.00 | 0.01 |
| B | `2*A` | 25 / 25 | 2.00 | 0.02 |

- B settles at exactly 2 × A's settlement price. On the exchange B trades near 2 × A.
- One limit per product.
- Demo customers: 3 RFQs per interval.
- `demo/demo_data_holdout.csv` is a second history from the same model, for testing on data you didn't tune on.

### Round 2 (Beginner): kit `Round_2/official_kit/`, data `r2/r2_data.csv`

| Product | Settles at | End-of-session limit | During-session limit | Breach penalty | Exchange fee |
|---|---|---|---|---|---|
| A | `LAST_PRICE` | 50 | 100 | 1.00 | 0.01 |
| B | `LAST_PRICE` | 50 | 100 | 0.50 | 0.01 |
| C | `2*A` | 25 | 50 | 2.00 | 0.02 |
| D | `2*B` | 25 | 50 | 1.00 | 0.02 |
| E | `C + D` | 20 | 40 | 3.00 | 0.03 |

- A and B are independent. C, D and E trade near their settlement values, each with a gap that reverts to zero.
- **Two-tier position limits:**
  - **During the session** (`interval_max_long` / `interval_max_short`): twice the end-of-session limits. Checked at every interval boundary, before matching. Exchange trades that would take a position further beyond them are rejected.
  - **End of session** (`max_long` / `max_short`): checked at settlement.
  - The same penalty per unit beyond a limit applies at both.

### Round 3 (Moderate): kit `Round_3/official_kit/`, data `r3/r3_data.csv` and `r3/r3_rfqs.csv`

| Product | Settles at | End-of-session limit | During-session limit | Breach penalty | Exchange fee |
|---|---|---|---|---|---|
| A | `LAST_PRICE` | 50 | 100 | 1.00 | 0.01 |
| B | `LAST_PRICE` | 50 | 100 | 0.50 | 0.01 |
| C | `A + B` | 25 | 50 | 1.50 | 0.02 |

- C trades near A + B, with a gap that reverts to zero. Two-tier limits work as in Round 2.
- **Customers:** 20 RFQs per interval from a fixed roster of customers, each named by `customer_id`. The roster is the same in the history and in every session.
- **Some customers are informed:** after they ask, the price tends to move their way over the following intervals, whether or not anyone fills them.
- `r3_rfqs.csv` holds the RFQs of the 300-interval history, in step with `r3_data.csv`. Use it to work out who the informed customers are.

## 6. Trading format

A session is a sequence of RFQ cycles. These are the defaults; each round's specifications confirm the actual values.

| Item | Default |
|---|---|
| RFQ cycle ("interval") | 5 seconds |
| Exchange price updates | 10 per interval (every 0.5 s) |
| RFQs per interval | Grows with the round (3 in Round 1's demo, 20 in Round 3) |
| Final hedge window | 2 seconds after the last interval: no new RFQs, exchange trading only |
| A session | A sequence of intervals; each round is evaluated over many sessions |
| Starting capital | Equal for all teams (100,000 in the demo; confirmed per round) |
| Session start | Interval 1 begins when every team's bot has connected (or after a grace period) |

**In every interval:**
- New RFQs are published to all dealers with current exchange prices and the deadline (`closes_at`).
- Until the deadline, you can quote and re-quote as prices update. Only your latest quote counts.
- At the deadline, each RFQ goes to the best eligible quote. Fills are all-or-nothing, at your quoted price.
- You can trade on the exchange at any time, at the latest price plus fees, to hedge or reposition.

**At the end of the session:**
- **Penalties:** positions beyond their limits are charged.
- **Settlement:** every position is valued at its settlement price, following the published rules.
- **Score:** net PnL = cash (customer trades, exchange trades, fees, penalties) + positions × settlement prices × multiplier − starting capital. The multiplier is 1 unless a product's specification says otherwise.

| Rule | Effect |
|---|---|
| Position limits (long and short, per product) | Exchange trades that would take you further beyond a limit are rejected. Customer fills can breach a limit, and are then penalised |
| Breach penalty | Charged per unit beyond the limit, at every interval boundary and at settlement, until you reduce the position |
| Exchange fees | Per unit and/or a percentage of notional, on exchange trades only. Customer trades are free |
| Compute and API budget | Equal for all teams: each call must return within 1 second, plus message-rate caps (see PARTICIPANTS.md) |

| Your bot can see | Your bot cannot see |
|---|---|
| Public market data: exchange prices and every RFQ | Customers' limits and motives |
| Your own quotes, fills, inventory, cash, fees and penalties | Other teams' quotes, inventory or cash during the session |
| Each RFQ's outcome: the winning price and whether it filled | Future prices or upcoming market changes |

## 7. API guidelines

You write one Python class. The organiser's runner handles all networking, timing and reconnection. Full reference: `PARTICIPANTS.md` in each round's kit.

```python
from rfq.sdk import round_lot, round_quote

class Dealer:
    def __init__(self, edge=0.10):              # every parameter needs a default
        self.edge = edge

    def quote(self, orders, market, portfolio):
        """Return {order_id: price or None}. Called each interval and after every price update."""
        quotes = {}
        for o in orders:
            fair = market["prices"][o["product_id"]]
            tick = market["products"][o["product_id"]]["tick_size"]
            price = fair + self.edge if o["side"] == "BUY" else fair - self.edge   # side = CUSTOMER's side
            quotes[o["order_id"]] = round_quote(price, tick, o["side"])
        return quotes

    def hedge(self, market, portfolio):
        """Return [(product_id, "BUY" | "SELL", quantity), ...] to trade on the exchange now."""
        return [(k, "SELL" if q > 0 else "BUY", round_lot(abs(q), market["products"][k]["lot_size"]))
                for k, q in portfolio["positions"].items() if abs(q) >= market["products"][k]["lot_size"]]
```

### Rules for your code

| Rule | Detail |
|---|---|
| Language | Python 3.11 |
| Allowed imports | Python standard library, numpy 2.3.5, `rfq.sdk`. Nothing else unless approved. If you need another module (e.g. scipy), ask the organisers on the club's official channel. Approved modules are added to the environment for all teams and announced, with pinned versions. Plan for a request to take effect from the next round |
| No I/O | No files, network, threads or subprocesses. Estimate parameters offline and put them in your code |
| Time | Each call must return in under 1 second |
| Robustness | An exception, a timeout or a wrong return type disconnects your bot for the rest of the session. Your open positions stay open and are settled, with penalties if they're beyond limits |
| Fair play | No attempts to interfere with the exchange, other bots or the evaluation infrastructure; exploiting bugs in it is grounds for disqualification. Report bugs to the organisers |

## 8. Development kit

Each round has its own kit (`Round_1/official_kit/`, `Round_2/official_kit/`, `Round_3/official_kit/`). Round 1's kit uses the `demo/` folder; Rounds 2 and 3 use `r2/`, `r3/` and the shared `kit/` simulator.

| Item | Use |
|---|---|
| `demo/demo_participant.py` (Round 1), `r2/r2_participant.py`, `r3/r3_participant.py` | Baseline bot and starting template |
| `demo/run_demo.py --bot myteam_round1.py` (Round 1), `r2/r2_demo.py`, `r3/r3_demo.py` | Development simulator: checks your file, then runs a full session against example opponents on the round's data. The demo replays the same data each run, so vary `--seed` and `--start-row` before trusting a result |
| `examples/dealer.py` | Baseline opponent bot used by the simulator |
| `demo/demo_data.csv`, `demo/demo_settlement_rules.csv`; `r2/…`, `r3/…` | The round's data, in the release format |
| `demo/demo_data_holdout.csv` | A second sample history from the same model, for testing on data you didn't tune on |
| Output of each run | `results.json`, `trades.csv` (every trade), `audit.sqlite` (every message), for analysis |
| `README.md` | Setup and the command for a first local session |
| `PARTICIPANTS.md` | The technical reference: session flow, the quote / hedge interface, data formats, exchange rules, and how to read results |
| `demo/demo_exchange.py`, `r2/r2_exchange.py`, `r3/r3_exchange.py` | The local exchange the simulator uses. It replays the sample prices and settles with the sample rules |
| `rfq/sdk.py` | The only helpers your bot may import: `round_quote` and `round_lot`. The rest of `rfq/` is the local runner and exchange; your bot does not import it |
| `requirements.txt`, `environment.json` | The pinned packages (Python 3.11, numpy 2.3.5) and the submission limits |

## 9. Submission format

| Item | Requirement |
|---|---|
| File name | `<team_code>_<round_name>.py`, e.g. `myteam_round1.py` |
| team_code | Your registered team name: lowercase letters and digits only, no spaces, the same every round |
| round_name | Round 1 through 3 |
| Contents | One self-contained file with a class named `Dealer` implementing `quote()` and `hedge()` |
| Constructor | `Dealer()` must work with no arguments; set your parameters as defaults |
| Where | To be notified before the first round starts |
| Resubmissions | Allowed until the deadline; the latest file counts |
| Missed deadline | No points awarded for that round |

Before you submit, check that the round's simulator (e.g. `python demo/run_demo.py --bot <team_code>_<round_name>.py`) passes the pre-flight check and completes a session. A file that fails to load scores nothing for the round.

## 10. Scoring mechanism

### Points within a round

Each round has a points value P: **200 for Round 1, 200 for Round 2 and 600 for Round 3**. Points come from three rankings, where P = base points, N = number of teams that submitted in that round, and r = the number of teams ranked above you (r = 0 for 1st place, 1 for 2nd, and so on). The most a team can score in a round is 2 × P: first in all three rankings.

| Ranking | Who is ranked | Score |
|---|---|---|
| A. Net PnL | Teams with a positive average net PnL, by that average | ((N − r) / N)² × P |
| B. Customer volume | Teams with a positive average net PnL and at least one customer trade, by executed customer notional (Σ quantity × price × multiplier), summed over the round's sessions | ((N − r) / N)² × P/2 |
| C. Customer orders | The same teams as B, by the number of customer RFQs filled, summed over the round's sessions | ((N − r) / N)² × P/2 |

In every ranking the 1st position gets full points, because r = 0.

**How the rankings are computed:**
- **Average PnL** is over all of the round's sessions. A session where your bot didn't connect counts as 0. A session where it crashed counts at its actual PnL, settled with any open positions.
- **Rounding:** PnL and notional are rounded to 0.01 before ranking.
- **Ties:** the tied teams share equally the total points of the places they occupy. For example, if two teams tie for 2nd, each gets the average of the points for r = 1 and r = 2.
- **Zero PnL:** a team with zero or negative average PnL gets no points from any ranking in that round.
- **Hedge turnover** (trading on the exchange) earns no volume or order points. Only trades with customers count.

**Worked example (Round 3, P = 600, N = 10 teams).**
- **Team X** finishes 2nd in PnL (r = 1), 1st in customer volume (r = 0) and 3rd in customer orders (r = 2):
  - PnL: (9/10)² × 600 = 486
  - customer volume: (10/10)² × 300 = 300
  - customer orders: (8/10)² × 300 = 192
  - **total: 978 points** out of a possible 1,200.
- **Team Y** records the highest customer volume but has a negative average PnL. It is ineligible for points in the round, and the customer volume points go to the highest-ranked eligible team.
- **Team Z** is profitable but does not trade with customers (exchange trading only). It can earn PnL points based on its rank, but gets no points for customer volume or customer orders.

### Scoring matrix

| Component | Weight | What is assessed |
|---|---|---|
| Results and rubrics | 50% | Your total round points, normalised against the top score and ranked |
| Final evaluation | 37.5% (75% idea + 25% documentation) | Submission of report, results in all rounds, changes and approach |
| Presentation | 12.5% | Clarity, delivery, explanation |

## 11. Deliverables

**Per round submission:** a deployable dealer bot, compatible with the competition API: your final `<team_code>_<round_name>.py`.

**Final submission:**
- **A concise report explaining your strategy idea** (10 pages, PDF only; the page limit includes the cover and appendix). It should answer:
  - How did you come up with it?
  - What did you use to test it?
  - What conditions does it underperform in?
  - How did it perform in each round, and what changes did you make to improve it?
- **The scripts, settings and seeds needed to reproduce your results**, using the development simulator.
- **Reproducible evidence:**
  - baseline comparisons: your bot against the provided baseline bots;
  - ablation studies: what each component of your bot contributes;
  - failure analysis: where and why your bot lost money.

No additional submissions of any kind are to be made unless specified otherwise.

## 12. Rules and fair play

- Team composition, and one submission per team per round.
- Your bot must be your own team's work. Sharing code between teams is not allowed.
- Equal conditions: all teams get equal starting capital, common risk limits, and equal compute and API budgets.
- No manual intervention: bots run unattended during evaluation.
- Scoring rules are published in advance of each round, and the organisers' decision on scoring is final.
- Questions and clarifications go through the club's official channel.

### FAQ

**Do I have to hedge?** No. Holding positions is allowed, but they carry price risk, limit penalties and settlement exposure.

**Can I quote only some RFQs?** Yes. Return `None` for an order to withdraw your quote. Leaving it out keeps any quote you already sent.

**Will the live prices match the released data?** No. Same model, new random path. Learn the behaviour, not the numbers.

**Can I use a library other than numpy?** Not unless the organisers approve it.

**Can my bot read the CSV files during a session?** No. Do the analysis offline and put the parameters you estimate in your code.

**What if my bot crashes mid-session?** It's disconnected for that session, and its open positions are settled, with penalties if they're beyond limits. Other sessions in the round start fresh.

**Does trading volume with the exchange count?** No. Only customer volume and customer orders count, and only for teams with positive average PnL.

**Will the API change between rounds?** The interface (quote/hedge) stays the same. New features are announced with the round's data release.

**How do I know I'm ready to submit?** The round's simulator passes its pre-flight check and ends with "✓ Your bot connected, quoted, traded, and stayed up for the whole session." If it lists things that need a look, read them first.

---

## 13. Changes from the official problem statement

| Section | Official PS | This version |
|---|---|---|
| Rounds | 9 rounds in three tiers (Beginner 1–2, Moderate 3–5, Difficult 6–9) | Rounds 1–3 only (Beginner 1–2, Moderate 3). Dates are set by the club. Points are 200, 200 and 600 (official: 100, 100 and 1,000) |
| Tier descriptions | Difficult tier: nonlinear relationships, regime changes, market impact, a shared order book | Removed, with the later-round notes on market impact and order books |
| Round specifications | Released with each round's data, not in the PS | Added as §5, copied from the official Round 1–3 kits |
| Mid evaluation | 9 Nov 2026, after Round 5, weighted 20% | Removed: it fell after Round 5 |
| Scoring matrix | Mid 20%, results 40%, final 30%, presentation 10% | Results 50%, final 37.5%, presentation 12.5% (the official weights rescaled after removing the mid evaluation) |
| Final report | 5 Dec 2026, 15 pages | Date set by the club, 10 pages |
| "Best 3 out of 4" rule | For the Difficult rounds after mid evaluation | Removed (no Difficult rounds) |
| Worked example | Round 4, P = 1,000, no numbers | Round 3, P = 600, worked through with numbers |
| Rank in the scoring formula | "r = rank", with 1st place getting full points | r is the number of teams ranked above you, so 1st place has r = 0 |
| Ties | Mentions both dense ranking and sharing points | Tied teams share the points of the places they occupy |
| Moderate tier description | Probabilistic relationships to be estimated | Describes what Round 3 contains |
| Introduction, file naming and channels | IMC introduction, IIT codes, penalties for revealing the IIT, Discord | Club introduction, team codes, the club's official channel |
| `round_name` | Round 1 through 9 | Round 1 through 3 |
| Development kit table | The Round 1 demo kit | The Round 1–3 kits |
| FAQ on API changes | Mentions an order book and market impact as future features | Generalised: those features belong to later rounds |

# Autonomous Dealer Bot

**Rounds 1–3: an introduction to market making**

Imagine you run a small trading desk. All day, customers come to you and ask, "What's your price?" Ask for too much and they go to another dealer. Ask for too little and you win the trade but lose money on it. And every trade you win leaves you holding something whose price won't sit still.

In this challenge, you'll build a bot that does this job on its own.

## 1. What you're building

Your bot is a **dealer**, also called a market maker. It competes with other teams' bots for the same customers, over many trading sessions, and nobody can step in once a session starts.

It has two decisions to make, again and again:

- **What price should I quote?** Every dealer sees the same customer request at the same time. The best price wins.
- **What should I do with what I'm holding?** Each trade changes your position. You can hedge it on the exchange for a small fee, or hold it and hope that later customers take it off your hands.

A good bot does four things well:

- **It prices sensibly:** tight enough to win trades, wide enough to earn from them.
- **It avoids bad trades:** some look attractive only because the customer knows more than you do.
- **It hedges with a reason:** hedging everything, all the time, is expensive.
- **It respects the risk limits:** going over them costs money.

## 2. How a session works

A session is a series of 5-second **intervals**. In each one:

1. Customers send out **requests for quote (RFQs)**. Each names a product, a side (buy or sell) and a quantity.
2. Exchange prices move ten times, once every half second. You can change your quote after each move, and only your latest one counts.
3. When the interval ends, each RFQ goes to the best price the customer will accept. If the customer is buying, the lowest offer wins. If they're selling, the highest bid wins. Ties are settled at random.
4. You find out what you won, and the next interval begins.

**Customers have a hidden limit.** They won't trade if the best price is too far from the exchange price. The limit is different for every request and is never published. Say a customer wants to buy 10 units and the dealers offer 10, 11 and 12. The customer picks 10, but only if 10 is within their limit. Otherwise nobody gets the trade.

**You can trade on the exchange at any time**, at the latest price plus a fee. In these rounds your own trades don't move the price.

**When the last interval ends, you get two more seconds.** There are no new customers in this window, only a last chance to tidy up your positions. After that, everything you still hold is valued at its **settlement price**.

Your result for the session is your net PnL:

> cash + (positions × settlement prices) − starting cash

Cash already includes your customer trades, exchange trades, fees and penalties. Everyone starts with the same amount, which is 100,000 in the demo.

| Your bot can see | Your bot can't see |
|---|---|
| Exchange prices and every RFQ | Customers' hidden limits and reasons for trading |
| Its own quotes, trades, positions, cash, fees and penalties | Other teams' quotes, positions or cash during the session |
| The winning price of every RFQ, even the ones it lost | What prices will do next |

## 3. The three rounds

Each round adds something new, so what you build in one carries into the next. All products have a tick size of 0.01 and trade in whole units.

| Round | Level | Products | What's new | Points |
|---|---|---|---|---|
| 1 | Beginner | A, B | Fair value, inventory and hedging | 200 |
| 2 | Beginner | A, B, C, D, E | Two separate risks and a basket | 200 |
| 3 | Moderate | A, B, C | Customers who know something you don't | 600 |

In the tables below, `LAST_PRICE` means a product settles at its own final exchange price. A formula such as `2*A` means it settles at exactly twice A's settlement price.

### Round 1: two products that belong together

| Product | Settles at | Position limit (long / short) | Penalty per unit over the limit | Exchange fee per unit |
|---|---|---|---|---|
| A | `LAST_PRICE` | 50 / 50 | 1.00 | 0.01 |
| B | `2*A` | 25 / 25 | 2.00 | 0.02 |

B always *settles* at twice A, but during the session it only trades *near* twice A. That small gap is worth studying. The demo has 3 RFQs per interval.

### Round 2: five products, two risks

| Product | Settles at | Limit at the end | Limit during the session | Penalty per unit over the limit | Exchange fee per unit |
|---|---|---|---|---|---|
| A | `LAST_PRICE` | 50 | 100 | 1.00 | 0.01 |
| B | `LAST_PRICE` | 50 | 100 | 0.50 | 0.01 |
| C | `2*A` | 25 | 50 | 2.00 | 0.02 |
| D | `2*B` | 25 | 50 | 1.00 | 0.02 |
| E | `C + D` | 20 | 40 | 3.00 | 0.03 |

It looks like five products, but there are only two real sources of risk: A and B, which move independently. Everything else is built from them.

Limits now come in two sizes. You can hold twice as much during the session as you can at the end, so leave yourself time to come back down.

### Round 3: some customers know more than you

| Product | Settles at | Limit at the end | Limit during the session | Penalty per unit over the limit | Exchange fee per unit |
|---|---|---|---|---|---|
| A | `LAST_PRICE` | 50 | 100 | 1.00 | 0.01 |
| B | `LAST_PRICE` | 50 | 100 | 0.50 | 0.01 |
| C | `A + B` | 25 | 50 | 1.50 | 0.02 |

There are now 20 RFQs per interval, and every customer has a name. The same customers appear in the history and in every session.

Some of them are **informed**. After they ask for a price, the market tends to move their way, whether or not anyone trades with them. We won't tell you who they are. The file `r3_rfqs.csv` holds 300 intervals of past requests, and finding the informed customers in it is a big part of this round.

### How the limits work

- Limits are checked at the end of every interval, just before RFQs are matched, and again at settlement. You pay the penalty for each unit over the limit at every check until you bring the position down.
- The exchange rejects trades that would push you further over a limit. A customer trade can still take you over, and then you pay the penalty.
- Customer trades have no fee. Only exchange trades do.

## 4. The data

Each round comes with a price history and a file of settlement rules. Round 3 adds the history of customer requests.

Use the history to learn how the products behave: how much they move, how they relate, and how quickly gaps close. Don't try to memorise it. **Live sessions come from the same model but follow different paths**, so a bot tuned to these exact prices will struggle.

## 5. How you score

Each round has a points value, **P**: 200 for Round 1, 200 for Round 2 and 600 for Round 3. Your bot plays many sessions, and you're ranked in three ways:

| Ranking | What counts | Points |
|---|---|---|
| Profit | Your average net PnL per session | ((N − r) / N)² × P |
| Customer volume | Total value of your customer trades (quantity × price) | ((N − r) / N)² × P/2 |
| Customer orders | Number of customer requests you filled | ((N − r) / N)² × P/2 |

**N** is the number of teams in the round and **r** is the number of teams ranked above you, so first place has r = 0. Coming first in all three rankings gives you 2 × P.

A few things to know:

- **You have to be profitable.** If your average PnL is zero or negative, you get no points from any ranking in that round.
- **Only customer trades count for volume and orders.** Trading back and forth on the exchange won't help. You also need at least one customer trade to be ranked in either.
- **Tied teams share the points** for the places they take up. If two teams tie for second, each gets the average of the second- and third-place points.
- **Crashes count.** If your bot crashes, that session counts at whatever PnL its open positions end up with. If it never connects, the session counts as zero.
- PnL and volume are rounded to 0.01 before ranking.

**An example.** Ten teams play Round 3, where P = 600. Your team comes 2nd on profit, 1st on volume and 3rd on orders:

| Ranking | Calculation | Points |
|---|---|---|
| Profit | (9/10)² × 600 | 486 |
| Customer volume | (10/10)² × 300 | 300 |
| Customer orders | (8/10)² × 300 | 192 |
| **Total** | | **978 out of 1,200** |

Another team has the highest volume of all but loses money on average. It scores nothing, and the volume points go to the best profitable team.

## 6. Writing your bot

You write one Python class called `Dealer`, with two methods. The kit takes care of the networking and timing.

Your code needs to follow a few rules:

- **Python 3.11**, using only the standard library, numpy 2.3.5 and `rfq.sdk`. If you need something else, ask the organisers first.
- **No files, network, threads or subprocesses.** Do your analysis beforehand and put the numbers you find into your code.
- **Each call must finish within 1 second.**
- **Don't let it crash.** An error, a slow call or a wrong return type shuts your bot down for the rest of the session. Its positions stay open and can keep losing money.

Here is a complete, very simple bot:

```python
from rfq.sdk import round_lot, round_quote

class Dealer:
    def __init__(self, edge=0.10):              # every parameter needs a default
        self.edge = edge

    def quote(self, orders, market, portfolio):
        """Return {order_id: price or None}. Runs each interval and after every price update."""
        quotes = {}
        for o in orders:
            fair = market["prices"][o["product_id"]]
            tick = market["products"][o["product_id"]]["tick_size"]
            # o["side"] is the CUSTOMER's side: on a BUY, you are the seller
            price = fair + self.edge if o["side"] == "BUY" else fair - self.edge
            quotes[o["order_id"]] = round_quote(price, tick, o["side"])
        return quotes

    def hedge(self, market, portfolio):
        """Return [(product_id, "BUY" | "SELL", quantity), ...] to trade on the exchange now."""
        trades = []
        for product, position in portfolio["positions"].items():
            quantity = round_lot(abs(position), market["products"][product]["lot_size"])
            if quantity:
                trades.append((product, "SELL" if position > 0 else "BUY", quantity))
        return trades
```

It adds a fixed markup to every price and hedges everything straight away. It runs, but you can do much better.

Each kit's `PARTICIPANTS.md` has the full technical details.

## 7. What's in the kit

Every round has its own kit in `Round_1/official_kit/`, `Round_2/official_kit/` and `Round_3/official_kit/`. Each one includes:

- **a starter bot** to copy and build on;
- **a simulator** that checks your file, then runs a full session against example dealers;
- **the price history and settlement rules** for that round;
- **`PARTICIPANTS.md`**, the technical reference.

Round 1 also has a second price history, `demo_data_holdout.csv`. Keep it aside and use it only to test your finished bot.

The simulator replays the same prices every time. One good run doesn't prove much, so try different `--seed` and `--start-row` values before you trust a result. Each run saves its results and every trade, which is the best place to find out where your money came from and where it went.

New to this? Start with `Round_1/GUIDE.md`, then read `Round_1/HINTS.md`.

## 8. Fair play

- Write your own bot. Don't share code with other teams.
- Don't try to interfere with the exchange, other bots or the systems that run them. If you find a bug, report it. Exploiting one can get your team disqualified.
- Every team has the same starting cash, risk limits and time limits.

## 9. Common questions

**Do I have to hedge?**
No. You can hold a position if you think that's the better choice. You just carry the risk.

**Do I have to quote on every request?**
No. Return `None` for any order you want to skip. Be careful, though: if you leave an order out of your answer, any quote you already sent stays live.

**Will live prices match the history?**
No. They behave the same way but follow a different path.

**Can my bot read the CSV files while it runs?**
No. Work out what you need beforehand and store it in your code.

**Does trading on the exchange earn volume points?**
No. Only trades with customers do.

**How do I know my bot works?**
Run the round's simulator. A healthy run ends with "✓ Your bot connected, quoted, traded, stayed up for the whole session, and made money." If it lists things that need a look, start there.

---

*Adapted from Rounds 1–3 of the IMC challenge at the Inter IIT Tech Meet 15.0.*

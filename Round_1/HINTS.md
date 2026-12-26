# Round 1 hints: where to point your work from day one

Read `GUIDE.md` first for the rules, the assets and the kit. These hints say **what to work on, and in what order**.

---

## Hint 1: Inventory management comes first

Your PnL is decided far more by the inventory you carry than by the markup you earn.
- One price update moves A by about ±0.34. Customer limits sit only about 0.03–0.30 from the exchange price.
- So a single unhedged move wipes out several trades' markup.

**Build first:** a clean view of your inventory at every call (positions, exposure, room left in each limit), and the rules that act on it.

## Hint 2: Aim for zero exposure to individual asset moves

You are a dealer, not a speculator. The target state is **no net exposure to A's price**, whatever positions you hold.
- B = 2A at settlement, so **A-exposure = pos A + 2 × pos B** is your only risk. Keep it near zero.
- Positions can be large while exposure is zero. +10 B / −20 A has no price risk, and earns if the B − 2A gap is in your favour.
- Track exposure, not positions. Every quoting and hedging decision should ask: *what does this do to my A-exposure?*

## Hint 3: Hedge efficiently, not often

Every hedge costs a fee and locks in the move that has already happened.
- **Net before you hedge.** Opposite customer trades cancel for free. Hedge only the *net* exposure that is left.
- **Use a band.** Leave small exposure alone and hedge only when it leaves the band, or before a limit check.
- **Pick the cheaper leg.** A (0.01 per A) and B (0.02 per B = 0.01 per A-unit) cost the same per unit of risk, but their limits differ: hedge where there is room.
- **Skew quotes instead of hedging.** Letting customers take your inventory off you costs no fee and often earns markup.
- **Check yourself:** fees + price moves paid on hedges, compared with the markup earned. Read them from `trades.csv`.

## Hint 4: This is a game of points, not of PnL

Read the scoring again. Each round gives:
- **PnL rank:** ((N − r)/N)² × P;
- **customer notional rank:** ((N − r)/N)² × P/2;
- **customer orders rank:** ((N − r)/N)² × P/2.

That makes **half of a round's maximum points come from winning customer RFQs**, and only a positive average PnL is required to collect them.

So **don't expect to profit on every customer order.** Sometimes the right move is to **take an RFQ at a small loss**:
- you quote so tightly that the *customer* is the one profiting, not you;
- you pay that loss from the PnL your base model earned;
- in exchange you gain orders and notional rank.

**A worked example** (N = 20 teams, P = 200, r = 0 for 1st place):

| Change | Points |
|---|---|
| Dropping from 1st to 2nd on PnL | −(1 − 0.95²) × 200 = **−19.5** |
| Rising from 5th to 1st on orders | +(1 − 0.80²) × 100 = **+36.0** |
| Rising from 5th to 1st on notional | **+36.0** |

Giving up a little PnL rank to win both volume rankings can be worth **+52 net points**.

## Hint 5: Find the most efficient way to buy RFQs

Once your base model is profitable and well hedged, your main goal is **acquiring RFQs at the lowest cost per point**. Both orders and notional points come only from filled customer RFQs.
- **Cost of one RFQ** = how much margin you give up to win it, plus the risk it adds.
- **Cheapest RFQs to buy:**
  - ones that **reduce** your exposure, which saves a hedge;
  - ones in the product where your hedge is cheapest;
  - ones where the B − 2A gap already pays you.
- **Most valuable RFQs:**
  - **Orders points** count fills, so small RFQs (quantity 2) buy an order point most cheaply.
  - **Notional points** count quantity × price, so large RFQs and the higher-priced product (B ≈ 200) buy notional most cheaply.
- **Build a cost curve:** points gained against PnL spent. Buy RFQs from the cheap end until the next point costs more than it is worth.

## Hint 6: Decide dynamically from the opponent pool, aiming for the top of the total

You don't need to be first in every bracket. You need the **highest total points**.
- **Read the field live.** `on_customer_result` gives every RFQ's winning price. From it you can tell:
  - how aggressive the other dealers are;
  - how many RFQs you'd win at each markup;
  - roughly how much PnL they're giving up.
- **Choose your spend to fit the field:**
  - **Weak field** (wide quotes): you win plenty of RFQs at a profit, so don't overpay.
  - **Aggressive field:** buying first place on volume may cost too much. Take a strong PnL rank instead, and fill volume where it's cheap.
- **Keep a PnL budget.** Spend only from PnL already earned this session, and never let the *average* go to zero or below: a non-positive average scores **nothing** in all three brackets.
- **Test against more than one field.** Put copies of your bot with different aggressiveness in the demo's opponent slots or your own backtests. A strategy tuned only against weak bots will overspend or underspend live.

---

### Suggested order of work
1. **Base model:** fair value (B = 2A), exposure tracking, limit checks, crash-proofing.
2. **Zero-exposure hedging:** netting, a band, the cheapest leg, and the close.
3. **Profitable quoting:** markup vs win rate, and inventory skew.
4. **RFQ acquisition:** the cost-per-point curve, and buying the cheapest RFQs first.
5. **Dynamic spend:** read the field, set the budget, protect the average PnL.

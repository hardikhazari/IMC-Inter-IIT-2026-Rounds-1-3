# Round 2 hints: where to point your work from day one

Read `GUIDE.md` first for the rules, the assets (A–E) and the kit. The direction is the same as in Round 1, applied to five products and two independent risks.

---

## Hint 1: Inventory management comes first

With five products and two limit tiers, inventory is where Round 2 is won or lost.
- **At every call, know:**
  - positions;
  - the two exposures (A-units, B-units);
  - room left in each product's **during-session** limit and its **end-of-session** limit.
- Penalties are charged at every interval boundary, and customer fills can push you over a limit. Inventory control must run before any profit-seeking.

## Hint 2: Zero exposure to each individual asset

Every product reduces to A and B:

| Product | A-weight | B-weight |
|---|---|---|
| A | 1 | 0 |
| B | 0 | 1 |
| C = 2A | 2 | 0 |
| D = 2B | 0 | 2 |
| E = C + D | 2 | 2 |

- **Target:** A-exposure ≈ 0 **and** B-exposure ≈ 0, both at once.
- **Large positions are fine if they cancel.** For example, +10 E / −10 C / −10 D is zero risk, and earns from the basket gap.
- **Ask of every decision:** *what does this do to my A- and B-exposure, and to my limit room?*

## Hint 3: More efficient hedging

- **Net across products before trading.** A customer buying E and another selling C partly cancel. Net everything into the two exposures, then hedge only what is left.
- **Cost per unit of risk:**
  - A-exposure costs 0.01 via A, and 0.02 per C = 0.01 per A-unit;
  - B-exposure costs 0.01 via B, and 0.02 per D = 0.01 per B-unit.
  - Pick the leg with **limit room**, and the one whose gap pays you.
- **Hedge the basket smartly.** E can be hedged through C + D or through A + B. Choose by fees, gaps and limit room.
- **Use a band, and skew quotes.** Let customers flatten you before you pay fees.
- **Use the two tiers.** During the session you have twice the room, so absorb flow and net it out. Plan the close early: only the end limits count at settlement, and the final window has just 3 updates.
- **Check before quoting** that a fill would still be hedgeable inside the other products' limits.

## Hint 4: It's a game of points, so expect to pay for some RFQs

As in Round 1:
- half the points come from **customer orders and customer notional** ranks;
- all three brackets need only a **positive average PnL**.

So **don't expect to gain on every customer order.** Part of the PnL your base model earns should be **spent** winning RFQs: quote so tightly that the customer gains and you lose a little, in exchange for orders and notional rank.

With quadratic points, a small drop in PnL rank can be outweighed by large gains in both volume rankings. Work it out for your expected N: going from 2nd to 1st in a bracket is worth much more than going from 10th to 9th.

## Hint 5: The most efficient way to buy RFQs

After the base model works, your main task is **acquiring RFQs at the lowest cost per point.**
- **Cheapest RFQs:**
  - ones that **reduce** your A- or B-exposure (they save a hedge);
  - ones where the product's gap already favours you;
  - ones in products with spare limit room.
- **Best value per point:**
  - **Orders points:** small RFQs are cheapest per fill.
  - **Notional points:** E (≈ 300) and C (≈ 200) give the most notional per unit of markup given up. They also carry the most exposure, so they need limit room.
- **Watch what each fill blocks.** A fill that eats limit room stops you winning later RFQs. Count that in its cost.
- **Build the curve:** points gained against PnL spent. Buy from the cheap end until the next point costs more than it is worth.

## Hint 6: Read the opponent pool, and aim for the top of the total

The goal is the **highest total points**, not first place in every bracket.
- **Use `on_customer_result`.** Every RFQ's winning price tells you how aggressive the other dealers are, per product. Estimate what it costs you to win at each markup.
- **Adjust your spend live:**
  - **Weak field:** win volume cheaply and keep PnL high.
  - **Very aggressive field:** taking first place on volume may cost more than it's worth. Settle for a strong PnL rank, and buy only the cheap volume.
- **Keep a running PnL budget for RFQ spending.** Protect the session's PnL, and never let the average drop to zero or below: then you lose **everything**.
- **Test against several fields:** aggressive, passive and mixed opponents, including copies of your own bot.

---

### Suggested order of work
1. **Base model:** the exposure table, formula fair values, both limit tiers, crash-proofing.
2. **Zero-exposure hedging:** netting, the cheapest leg with room, the basket, and the close.
3. **Profitable quoting:** gap-aware fair values and inventory skew.
4. **RFQ acquisition:** cost per point, cheapest first.
5. **Dynamic spend:** read the field, budget the PnL, maximise total points.

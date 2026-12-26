# Round 3 hints: where to point your work from day one

Read `GUIDE.md` first for the rules, the assets (A, B, C = A + B), the informed customers and the kit. Everything in the Round 1 and Round 2 hints still holds. Round 3 adds one new idea, **informed customers**, and is worth P = 600.

---

## Hint 1: Inventory management and zero exposure still come first

- **Your risks:**
  - A-exposure = pos A + pos C;
  - B-exposure = pos B + pos C.
- **Keep both near your target.** Your target is zero, unless Hint 4 gives you a reason to hold a position.
- **Limits:** 100 / 100 / 50 during the session and 50 / 50 / 25 at the end. C uses room in both A and B when you hedge it.

## Hint 2: Hedge efficiently

- **Net first:** 20 RFQs per interval give plenty of opposite flow to net.
- **Use a band.**
- **Hedge C through A + B** (or the reverse) when the `C − A − B` gap pays you.
- **Skew quotes** so customers flatten you.
- **Close** inside the end limits.

## Hint 3: Points, not just PnL

As in Rounds 1–2:
- half the points come from customer orders and notional;
- you need only a positive average PnL to collect them.

Expect to **spend some PnL buying RFQs**: quote so the customer profits, in exchange for order and notional rank. Find the **cheapest RFQs per point** and decide your spend from the **opponent pool**, aiming for the highest total rather than first place in each bracket.

## Hint 4: Informed customers change which RFQs are cheap

Some customers are **informed**: after they ask, the price tends to move their way over the next intervals, whether or not they trade. You find them by relating price moves to each `customer_id`'s signed RFQs in `r3_rfqs.csv` (a regression on all customers together is much sharper than simple averages), and checking the result on both halves of the history.

**How it changes your work:**
- **Uninformed customers are the cheap RFQs.** Buy volume and orders from them: their flow carries no hidden move against you.
- **Informed customers are the expensive RFQs.** Filling an informed buyer cheaply means selling just before a rise.
  - Quote them wide or decline them.
  - Win them only when your quote already prices in the move.
- **Their RFQs are a free signal.** You don't have to win them to profit. Add the expected drift to your fair value, and **hold exposure in the drift's direction** instead of hedging to zero. This is the one deliberate exception to Hint 1.
  - Size the position by your confidence and your limits.
  - Count only the drift that arrives before settlement.
- **Value every RFQ with the drift included.** An uninformed customer selling A while informed buyers push A up is a very cheap RFQ to win. You can quote it aggressively and still profit.

## Hint 5: Read the opponent pool, and protect the average

- **Use `on_customer_result` to see:**
  - how aggressively others quote;
  - whether they are avoiding the informed customers too.
- **Spend PnL on RFQs only from what you have earned,** mostly from drift and gap gains.
- **Drift positions raise the spread of your results.** A few bad sessions can make the *average* non-positive, which scores **zero** in all brackets. Cap your positions.
- **Test against several fields,** including opponents that also exploit the informed customers: the drift edge is shared.

---

### Suggested order of work
1. **Base model:** C = A + B fair value, exposures, limits, crash-proofing.
2. **Efficient zero-exposure hedging,** and the close.
3. **Informed-customer study:** who they are, how big the effect is, how long it lasts, verified on both halves of the history.
4. **Drift-aware fair value,** quotes and target positions.
5. **RFQ acquisition from uninformed flow:** cost per point, cheapest first.
6. **Dynamic spend** against the field, protecting the average PnL.

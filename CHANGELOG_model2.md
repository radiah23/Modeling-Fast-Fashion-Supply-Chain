# Model 2: changes since the previous version (from the professor meeting)

## 1. Minimum wage as a weighting factor (sections 1 and 3)

- Each anonymous producer (X–W) now has its real counterpart's monthly minimum wage, also shown in the producer table.
- Spare capacity is now weighted by wage, where before it was not: `SPARE = 0.4 · wage / max wage`.
  - Cheap producers are already maxed out: Y has 6% room and W 8%.
  - Expensive producers can still increase production: Z 10%, X 29%, V 40%.
- Section 4 results updated: when X loses 50%, the price rises 43% and trade falls 22%. V takes over most of the gap, while Y and W barely grow.

## 2. New section 5: how the market changes over time

- The model now runs month by month instead of jumping straight to the new equilibrium.
- **Reaction speed:** a producer can close only 30% of the gap to its capacity each month, and only for output above its normal level. Normal output restarts as soon as it is repaired.
- **Building capacity:** while the price is high, expensive producers build new capacity, scaled by their wage.
- **Capital, workforce, material:** capacity = min(capital, workforce, material). Each event hits one input, and each input recovers at its own rate:

| Event | Input hit | Repaired per month | Price back to normal |
|---|---|---|---|
| Fire / collapse | capital | 8% | ~8 months |
| Strike | workforce | 50% | ~2 months |
| Fabric shortage | material | 25% | ~3 months |

- Right after the shock the price is 51% higher, above the instant equilibrium (+43%), because the other producers haven't reacted yet.
- New plots:
  - price and trade over time for the three events;
  - each producer's output after a fire, with a legend ordered by wage.

## 3. New section 6: oil as the reference point (Abqaiq attack, 2019)

- The same time model is run on oil in daily steps, with real numbers:
  - 5.7 million b/d lost, about 5% of world supply;
  - spare capacity mostly in Saudi Arabia (2.27 of OPEC's 3.2 million b/d).
- Two unknowns are fitted to the real Brent price path (+14.6% on day 2, about +8% on day 3, about +1.5% on day 12, 0% on day 13):
  - repair half-life: **5.5 days**;
  - inventory cover: **66%** of the lost output.
- Check against data not used in the fit: the model gets Saudi output back in 9 days, against 2–4 weeks reported. That is slightly fast, but the right order of magnitude.
- **Applied to clothing:** retailers hold about 2 months of sales in stock (H&M 17% of yearly sales, Inditex about 73 days) and use the inventory cover fitted on oil.
  - The peak price drops from +51% to +15%.
  - 54% of the stock is still left a year after a fire.
- What is not carried over from oil: its demand elasticity and its repair speed. Clothing keeps its own.
- Every figure has a source link in the notebook.

## 4. Other

- The animation moved from section 5 to section 7; it is otherwise unchanged.

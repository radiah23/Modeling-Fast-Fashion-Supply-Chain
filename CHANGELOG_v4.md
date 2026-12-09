# Model v4: changes since v3 (from Andras's notes)

New notebook: `Networks_FP_Model_v4.ipynb`. v3 is unchanged.

## 1. Every producer has its own supply curve (section 3)

Until v3 every producer had the same unit cost (0.5), so all supply curves had the same shape.

- **Automation level** a_i per producer (share of the work done by machines, chosen, no data): X (China) 0.50, Y (Bangladesh) 0.15, Z (Vietnam) 0.25, V (Turkey) 0.45, W (India) 0.20.
- **Minimum price** (below it the producer makes nothing): materials + labour + machines,
  `c_i = 0.30 + 0.35 · (1 − a_i) · W_i / W_max + 0.20 · a_i`.
  - Result: Y 0.38, W 0.39, Z 0.42, X 0.53, V 0.58.
- **Shape:** `S_i(p) = min(K_i, P_i · ((p − c_i)/(1 − c_i))^(1 − a_i))`.
  - Labour-intensive producers: almost straight line (they hire workers step by step).
  - Automated producers: output jumps up just above the minimum price, then the curve is steep.
- Every curve still passes through today's output at price 1, so the baseline still clears at p* = 1. Spare capacity is still weighted by the wage.
- **New market figure:** before/after, on the same axes as before. It shows the five producer curves, their sum (total supply) and demand. After X loses 50%, X's curve stops early and total supply shifts left.
- **Results:**
  - At 50% the other producers are all at full capacity, so the price (+43%) and trade (−22%) do not change.
  - For small shocks the price now rises a little faster: +5.2% instead of +4.3% when X loses 10%.

## 2. Producers rank the markets by cost (section 2)

Until v3 flows were proportional, `w_ij = P_i · C_j / Q`, so every producer split 70/30 like demand.

- **Cost of serving a market:** `T_ij = (1 + tariff_ij) · (1 + 0.0025 · distance_ij in 1000 km)`. Tariffs and distances are those of the real counterpart in 2024.
- **Ranking:** a producer's first choice is the cheapest market. How much more it sends there depends on the cost gap: weight `T_ij^−θ`, with trade elasticity θ = 5 (Head & Mayer 2014).
- **Balancing:** rows and columns are scaled until each producer ships its output and each market gets its demand (structural gravity). θ = 0 gives back the old proportional rule.
- **Result:** all producers rank A (EU) first, but A only buys 70%. B is served by the producers with the smallest extra cost for B:

| Producer | Share of output sent to B |
|---|---|
| X (China) | 33% |
| W (India) | 34% |
| Z (Vietnam) | 30% |
| Y (Bangladesh) | 24% |
| V (Turkey) | 24% |

- The network plots (sections 2 and 4) and the animation use the new flows.

## 3. To check before the final version

- The tariffs and distances are approximate: check them against WITS/TRAINS.
- The automation levels and the cost weights (0.30 / 0.35 / 0.20) are our choices. They can be changed in `AUTO` and `PARAMS`.

## 4. Visuals

- **New colours** for the five producers: blue, orange, aqua, yellow, pink. The old palette failed a colour-blind check: Z (gold) and V (orange) were hard to tell apart even with normal vision. Markets are violet, the hub attack is red and a random failure is grey.
- **Market figures:**
  - first figure, two plots side by side: each producer's own curve (its minimum price shown as a dot), and the five curves stacked sideways, where each coloured band is one producer and the edge of the stack is total supply;
  - second figure, separate: the same stack after X loses 50%. X's band gets thinner and total supply shifts left.
- **Section 2** shows only the network plot. The table above it still gives each producer's share sent to B.
- Lighter grid, labels in dark text (a readable letter colour on each node and band), and fewer annotation lines crossing the curves.
- With the new curves a fire takes about 9 months to recover, not 8. The text is updated.

## 5. Other

- The animation cell skips rendering with a message if ffmpeg is not installed (Colab has it).

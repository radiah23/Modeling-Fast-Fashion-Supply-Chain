# Fast Fashion Network

**Radiah Khan & Flora Resika · Complex Networks · Final project**

We model global clothing trade as a bipartite network of producer and consumer countries, coupled to a supply-and-demand market. We use it to study what happens to prices, trade volumes and production when the biggest hub loses its factories.

**Storymap:** https://radiah23.github.io/Modeling-Fast-Fashion-Supply-Chain/

---

## Repository contents

| File | What it is |
|---|---|
| `Fast_Fashion_Network_Final_Model.ipynb` | **Final model.** All code, figures and results, with outputs saved. |
| `Fast_Fashion_Network_Report.pdf` | Report: what each plot shows, and the economics and network science behind it. |
| [Storymap](https://radiah23.github.io/Modeling-Fast-Fashion-Supply-Chain/) | Visual story of the project and its results (GitHub Pages, source in `docs/`). |
| `fast_fashion_dataset/producers.csv` | Producer countries: 2024 clothing exports, minimum wage (USD/month), factories, workers, rights and environment scores, with source notes. |
| `fast_fashion_dataset/consumers.csv` | Consumer markets: 2023 clothing imports and world share. |

---

## Pipeline

```mermaid
flowchart LR
    D[Data<br/>producers.csv<br/>consumers.csv] --> W[1. The world<br/>power-law sizes,<br/>wages, automation]
    W --> N[2. The network<br/>cost-ranked flows<br/>structural gravity]
    W --> M[3. The market<br/>supply curves,<br/>one world price]
    N --> H
    M --> H[4. Removing the hub<br/>attack vs. random failure]
    H --> T[5. Over time<br/>month-by-month<br/>recovery]
    O[6. Oil reference<br/>Abqaiq 2019 fit] --> C[Clothing with<br/>retail stock]
    T --> C
```

The notebook runs these steps in order:

1. **Load the data.** Read the top 5 clothing exporters (China, Bangladesh, Vietnam, Turkey, India) and two markets (EU, USA) from `fast_fashion_dataset/`.
2. **The world (section 1).** Fit a power law in rank to the real export shares (α = 1.42). This gives the five model producers X, Y, Z, V and W. Each one gets its real counterpart's minimum wage and an automation level.
3. **The network (section 2).** Compute each producer's cost of serving each market from tariffs and distance. The flows w_ij ∝ P_i C_j T_ij^(−θ), with θ = 5, are balanced by iterative proportional fitting so that each producer ships its output and each market gets its demand.
4. **The market (section 3).** Each producer has its own supply curve. Its minimum price comes from materials, labour and machines, its shape depends on automation, and it is capped at capacity. Markets have linear demand. One world price clears supply and demand, at p* = 1 today.
5. **Removing the hub (section 4).** X loses a share f of its factories, from 0 to 100%, and the equilibrium is solved again each time. This is compared with a random failure. The section shows who takes over the lost production and the network before and after a 50% loss.
6. **Over time (section 5).** X loses 50% of its factories, and the model runs month by month. The other producers ramp up gradually, X rebuilds slowly, and expensive producers build new capacity while the price is high.
7. **Oil as the reference point (section 6).** The repair half-life and the inventory cover are fitted to the real Brent price after the 2019 Abqaiq attack. The clothing model is then run again with retail stock and the fitted cover.

---

## Running it

Requirements: Python 3 with `numpy`, `pandas`, `networkx`, `matplotlib` and `scipy`.

Open `Fast_Fashion_Network_Final_Model.ipynb` from the repository root and run all cells. The notebook reads `fast_fashion_dataset/` next to itself. If that folder is missing (for example on Colab), it clones this repository to get the data.

---

## Main results

- Losing 50% of the hub raises the world price by **43%** and cuts trade by **22%**. The same loss at a random producer costs only 12% in price and 6% in trade.
- The other producers can only grow as far as their spare capacity. Turkey's counterpart (V, highest wage) takes over most of the gap. The low-wage producers (Bangladesh, India) are already at full capacity.
- Over time, the price first overshoots to +51% because the other producers can't react at once. The market is back to normal after about 9 months.
- With retail stock and the inventory cover fitted on oil, the peak price rise falls from +51% to +15%.

---

## Sources

Main sources: WTO export and import statistics (2023–2024), ILO and H&M Group wage data, ITUC Global Rights Index 2026, Yale EPI 2026, and Head & Mayer (2014) for the trade elasticity. For the 2019 Abqaiq attack, section 6 uses news reports and a Congressional Research Service brief. The notebook links to each source where it is used.

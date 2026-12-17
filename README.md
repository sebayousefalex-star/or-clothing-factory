# Clothing Factory Production Optimizer

An Operations Research project: a decision-support page that works out **which garments a clothing factory should make this month, and how many of each**, to earn the highest net profit within its fabric stock, stage hours and setup budget. The mixed-integer model is solved in the browser, next to a traditional greedy rule, so the two plans can be compared on the same resources.

**Live page:** https://clothing-factory-optimizer-seba-yousef.vercel.app/

**Team:** Seba Yousef · Ganna Azmi · Nour Khater

---

## The problem

A garment factory has 15 products it can make in a month. Each product uses one of four fabrics (Jersey, Fleece, Denim, Woven) and takes minutes in each of four stages (Cutting, Sewing, Finishing, Packing). Every product has a profit per unit, a one-time setup cost for opening its line, a minimum batch, and a maximum the market will take.

The factory has to choose a production plan: a quantity for each product. Producing anything at all on a line costs its setup, so the decision is not just "how much", it is also "whether to open the line". Fabric, stage time and the setup budget are all limited, so the products compete for the same resources.

The simplest rule of thumb is greedy: sort products by profit per unit and fill each one up to the limit of demand and remaining capacity. It is intuitive and fast, but it ignores setup costs and never revisits a choice, so it can leave profit on the table. This project measures exactly how much.

Baseline resources (monthly, from the page):

| Resource | Capacity |
| --- | --- |
| Jersey fabric | 4,000 m |
| Fleece fabric | 2,800 m |
| Denim fabric | 2,500 m |
| Woven fabric | 4,500 m |
| Cutting | 800 h |
| Sewing | 3,500 h |
| Finishing | 700 h |
| Packing | 250 h |
| Setup budget | 30,000 EGP |

## The model

A mixed-integer linear program with **30 decision variables** and **39 constraints**:

- \`x_i ∈ ℤ, x_i ≥ 0\` — units produced of product *i* (15 integer variables)
- \`y_i ∈ {0, 1}\` — 1 if the line of product *i* is set up (15 binary variables)

Objective: maximise monthly net profit

\`\`\`
max Z = Σ_i ( p_i · x_i − c_i · y_i )
\`\`\`

where \`p_i\` is profit per unit and \`c_i\` is the one-time setup cost.

Constraints:

1. **Fabric stock**, one per fabric (4): \`Σ_{i ∈ I_f} m_i · x_i ≤ A_f\`
2. **Stage time**, one per stage (4): \`Σ_i t_{i,s} · x_i ≤ H_s\`
3. **Minimum batch and demand**, linking quantities to setup (30): \`L_i · y_i ≤ x_i ≤ U_i · y_i\` — nothing is produced unless the setup is paid, and then only between the minimum batch and market demand
4. **Setup budget** (1): \`Σ_i c_i · y_i ≤ B\`

The **LP relaxation** (continuous \`x\`, \`0 ≤ y ≤ 1\`) gives a profit no feasible plan can beat. The dashboard reports the optimal plan as a share of that ceiling, so the quality of the integer solution is visible rather than assumed.

## How it is solved

The model is solved in the page itself, with no server and no external solver: branch and bound over LP relaxations, with a time budget, running in a Web Worker (and falling back to the page thread if a worker cannot start). A separate greedy heuristic produces the comparison plan: sort by profit per unit, take the smallest of market demand, fabric left and minutes left in every stage, and skip a product when its setup no longer fits the budget or its batch would fall below the minimum.

Because a solver saying "optimal" is not proof, every constraint of both plans is recomputed **outside the solver** on the Validation tab.

## Results (baseline)

| Measure | Value |
| --- | --- |
| Optimal net profit (MILP) | **616,900 EGP / month** |
| Greedy rule, same resources | 557,650 EGP |
| Gain | **+59,250 EGP (+10.6%)** |
| Optimal plan vs LP upper bound | **99.5%** |
| Units made | 6,140 (greedy: 4,530) |
| Product lines opened | **9 of 15**, setup spend 29,400 EGP of 30,000 |
| Constraint checks | **85 of 85 passed**, both plans feasible |

## What the page contains

1. **Production plan** — the plan itself, the comparison with greedy, and where the profit comes from by product and fabric
2. **Resources** — capacity use per resource, plus a re-solve with 10% more of each resource to show where an investment pays
3. **Greedy step by step** — the heuristic's decisions in order, with the budget left after each one
4. **What-if analysis** — sensitivity of profit to any resource, and scenario presets (extra cutting shift, fleece shortage, sewing absence, tight budget, growth plan)
5. **Product data** — every input number, editable, with re-optimisation
6. **Validation** — every constraint recomputed for both plans
7. **Model** — the formulation above

The product data is a realistic simulated monthly dataset prepared by the team, in EGP.

## Running it

There is nothing to build and nothing to install. Open \`index.html\` in any modern browser — the whole tool is one self-contained file with no dependencies and no network calls.

## The notebook

`OR_Clothing_Factory_Optimization.ipynb` is the Python model behind the page: data preparation, the greedy baseline, the OR-Tools MILP (SCIP), the LP relaxation bound, constraint validation and the result charts. It was written for Google Colab and also runs locally:

    pip install -r requirements.txt
    jupyter notebook OR_Clothing_Factory_Optimization.ipynb

It reads `data/products.csv` and `data/capacities.csv`.

---

Operations Research project · Seba Yousef, Ganna Azmi, Nour Khater

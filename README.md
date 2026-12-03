# Oral-B Italy 2027: choosing stores for a geolocated campaign in KNIME

A KNIME workflow that estimates which Italian stores are likely to make an Oral-B in-store campaign profitable, and turns those estimates into a 2027 store list with its cost and expected return.

Group project, Business and Marketing Analytics (Prof. Andrea De Mauro), BSc in Management and Artificial Intelligence, Luiss Guido Carli University, Rome, academic year 2026/2027, on a business case provided by Procter & Gamble (P&G).

**Team:** Petra Babic, Bianca Maria Carla Marino, Tommaso Moriondo, Lorenzo Pazienza, Eleonora Raimondo, Deniz Mehmet Taylan, Alessandro Torre, and Linda Carla Zorzoli

## The problem

In 2026, P&G ran a geolocated campaign for Oral-B toothpaste in 170 of 480 Italian stores, and the campaign succeeded in 108 of them. For 2027, the task was to recommend which stores to activate to maximize profit, to estimate the Size of Prize against the 2026 campaign, and to propose how to talk to consumers in the selected stores.

The case fixes the economics: a successful store generates €2,500 in incremental sales, each activation costs €1,500, and an unsuccessful store generates nothing. A store is therefore worth funding only if its probability of success is above 60%. At these values, the 2026 campaign returned €270,000 in incremental sales for €255,000 in costs, a net of €15,000.

## The workflow

The course required the analysis to be built in KNIME Analytics Platform. The final workflow has 130 standard KNIME nodes, no code snippets, and a plain-language comment on every node. The screenshot below shows the part that compares the three models.

![KNIME workflow](images/workflow.png)

| Step | What it does |
|---|---|
| Link activations to stores | Matches the 2026 activations to the national store list by store code, and the 18 activations without a code by their exact coordinates: 170 stores with a known outcome, 310 never activated |
| Prevent leakage | Keeps only store traits known before the campaign; removes campaign details, identifiers, coordinates, and an online consumption index that may have been measured after the campaign |
| Explore | Compares successful and unsuccessful stores, trait by trait and by region |
| Compare models | Random forest (100 trees), decision tree, and logistic regression, all evaluated with the same stratified five-fold cross-validation, so every store is scored by a model that never saw its outcome |
| Apply the business rule | Funds a store only when its estimated probability of success is above the 60% break-even point; an exact tie is not funded |
| Build the 2027 plan | Scores the 310 new stores with a forest trained on all 170 activations and computes spend, expected return, and the Size of Prize |

## What the data showed

Distance from the nearest dentist separated the outcomes more than any other trait. The median distance was 9.0 for successful stores and 155.0 for unsuccessful ones (the data do not state the unit). Success also varied by region: 36% of activated stores succeeded in the North, against 90% in the Centre and 89% in the South. Within the North, distance from a dentist still separated successes from failures (median 18.8 against 157.1). These are associations observed in 170 stores, not causes.

![Distance from a dentist, successful and unsuccessful stores](images/eda-dentist-distance.png)

## Model comparison

Results on the 170 activated stores, each scored by a model trained without it:

| Model | Net (€) | AUC |
|---|---:|---:|
| Activate all stores (2026 campaign) | 15,000 | n/a |
| Logistic regression | 84,500 | 0.90 |
| Decision tree | 86,000 | 0.85 |
| **Random forest, 100 trees** | **90,000** | **0.94** |

The random forest earned the most and ranked stores best, so it selects the new stores. Its advantage over the single decision tree is small, and the tree did better in a stricter test that held out whole geographic areas. For this reason the team presented the 2027 list as a plan to test in a pilot, not as proven national profitability.

![ROC curves of the three models](images/roc.png)

## The 2027 recommendation

- Repeat the 108 stores that succeeded in 2026.
- Add the 168 of the 310 never-activated stores where more than 60 of the 100 trees vote for success.

| Scenario | Stores | Spend (€) | Forecast net (€) |
|---|---:|---:|---:|
| 2026 campaign, actual | 170 | 255,000 | 15,000 |
| Repeat the same 170 stores in 2027 | 170 | 255,000 | 13,000 |
| Top 170 stores of the plan, same budget as 2026 | 170 | 255,000 | 142,075 |
| **Full 2027 plan** | **276** | **414,000** | **176,525** |

The 2027 figures are expected values (€2,500 × probability of success − €1,500 for each funded store), computed from the forest's probabilities; they are forecasts, not measured gains. The team therefore recommended a capped pilot that compares the plan with current practice at equal spend, with the minimum acceptable return set before launch. In the selected stores, the campaign would test a simple shelf guide organized by shopper need and a short demonstration of the brushing routine.

## Running the workflow

The P&G case and data are not included in this repository. To run the workflow you need the two course files, `Activated_Stores.xlsx` and `Italian_Stores.xlsx`, and KNIME Analytics Platform 5.12 or later.

1. In KNIME, choose **Import workflow** and select `workflow/oral-b-italy-2027.knwf`.
2. Copy the two Excel files into the workflow's `data/inputs` folder, inside your KNIME workspace (`<workspace>/oral-b-italy-2027/data/inputs`).
3. Click **Execute all**. The result tables are written to `data/outputs` inside the workflow.

## Repository contents

```text
workflow/oral-b-italy-2027.knwf   final KNIME workflow, exported without data
images/                           screenshots of the workflow and its charts
LICENSE                           MIT License
```

## License

The workflow and documentation are released under the MIT License (see [`LICENSE`](LICENSE)). The business case and the store data belong to P&G and are not part of this repository.

# When stochastic fleet plans lose their sample advantage

Technical report · decision-aware-ev-fleet-planning

The depot study couples demand forecasts to fleet allocation, charging and recourse. Its central comparison asks whether a first-stage plan selected against a distribution of demand reduces cost on scenarios outside the optimization sample.

## What is held fixed

The forecast ladder records prediction error, upper-quantile calibration and downstream cost. In the stored medium reference run the selected Poisson forecast has MAE 8.90292 and empirical P90 coverage 0.885714. The planner compares a deterministic expected-demand allocation with scenario-based alternatives. To value a first-stage allocation, fix it and solve the allowed recourse problem on each scenario.

For costs, define $VSS=J(x_{EV})-J(x_{SP})$, where $J$ averages optimized recourse and first-stage cost over a common scenario set. Optimizing $x_{SP}$ on that same set favors it by construction. Evaluating both fixed plans on fresh scenarios removes that guarantee. The perfect-information comparison allows a different first-stage choice per scenario and answers a separate question.

## Release candidate results by profile

| Profile | Sample VSS | Held-out empirical VSS | Implication |
| --- | ---: | ---: | --- |
| Smoke | 741.66 | 738.10 | Positive on both sets |
| Medium | 605.57 | −408.86 | Retain the deterministic base |

The medium comparison reverses sign by 1,014.43 cost units. The table comes from the release candidate evidence. The separate reference files contain other realizations. Their sample and held-out values are 288.36 and −890.00 for smoke and 1,137.59 and −69.33 for medium. For example, the latter held-out value follows directly from 10,725.03 minus 10,794.36. Profile names alone do not identify a run.

A separate 240-run deterministic-to-risk-neutral policy replay reports mean savings of 125.06 with a 95% interval from −93.95 to 359.66. Its mean service gain is 0.00420. Do not substitute this replay contrast for the fixed-allocation VSS calculation.

## Later forecast comparison

The July 2026 EV fleet technical report (section 8) compares a decision-calibrated ensemble against the strongest classical forecast on two synthetic horizons. On the first, v0.8.1, MAE fell from 17.671 to 17.301 and simulated decision cost fell from 48,280.16 to 47,993.73. On the later v0.8.2 horizon, MAE went from 22.429 to 22.449. The paired daily cost interval [−456.75, 269.90] included zero. The initial cost gain did not replicate convincingly. These are forecast comparisons, separate from the stochastic-plan estimates above.

## Reproduction

Run the smoke and medium configurations into separate directories. Reconcile solver feasibility, objective values and recourse costs before comparing outcomes. Match scenarios across policies, then inspect service and shortage alongside cost. The smoke solver's zero reported gap establishes optimization accuracy for that instance. It cannot rule out distributional error or establish realized fleet savings.

## Source record

- [Release candidate evidence](https://github.com/ReviveCoding/decision-aware-ev-fleet-planning/blob/d4922aee9e1eb366a93b880d36c3b598f4aa3873/docs/release_candidate_evidence.json)
- [Project documentation at d4922aee9](https://github.com/ReviveCoding/decision-aware-ev-fleet-planning/blob/d4922aee9e1eb366a93b880d36c3b598f4aa3873/README.md)
- [reference_results/medium/reports/model_and_optimization_card.md](https://github.com/ReviveCoding/decision-aware-ev-fleet-planning/blob/d4922aee9e1eb366a93b880d36c3b598f4aa3873/reference_results/medium/reports/model_and_optimization_card.md)
- [reference_results/medium/paired_policy_comparison.csv](https://github.com/ReviveCoding/decision-aware-ev-fleet-planning/blob/d4922aee9e1eb366a93b880d36c3b598f4aa3873/reference_results/medium/paired_policy_comparison.csv)
- [reference_results/medium/stochastic_value.json](https://github.com/ReviveCoding/decision-aware-ev-fleet-planning/blob/d4922aee9e1eb366a93b880d36c3b598f4aa3873/reference_results/medium/stochastic_value.json)
- [reference_results/smoke/stochastic_value.json](https://github.com/ReviveCoding/decision-aware-ev-fleet-planning/blob/d4922aee9e1eb366a93b880d36c3b598f4aa3873/reference_results/smoke/stochastic_value.json)

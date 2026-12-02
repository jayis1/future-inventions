# Impact Analysis — Sidestream Nitrous-Oxide Bioreduction Cassette

**Author: jayis1** · Illustrative engineering scenarios, not measured outcomes or carbon credits.

## Boundary and counterfactual

Functional unit: one enclosed sidestream vessel served for one year. Compare optimized vessel operation *without* the cassette to identical optimized operation *with* the cassette; the pre-existing cover, stack and treatment performance must be held comparable. Account for inlet/outlet dry off-gas, all bypass flow, dissolved N₂O sent downstream, start-up/shutdown losses, electricity, acetate production/oxidation, maintenance, membranes and waste. Do not apply a generic whole-plant emissions factor to the treated gas or count upstream process improvements twice. The original README describes the invention and its prior-art context.[1][2]

## Input assumptions (not observations)

- Source gas: 100 Nm³/h dry at 0 °C and 1 atm; 500 ppmv N₂O when emitting; molar volume 22.414 Nm³/kmol and N₂O molecular mass 44 kg/kmol.
- Available emission hours: 6,000 / 8,000 / 8,500 per year (low / central / high); no extrapolation to unobserved hours.
- *Whole-year captured-vessel* reduction including bypass and downtime: 30% / 70% / 85% (low / central / high); targets, not tested removal efficiencies. These fractions apply to total annual inlet N₂O, not just gas that entered the membrane.
- Climate conversion: IPCC AR6 100-year GWP of 273 kg CO₂e per kg N₂O, as summarized by the US EPA.[3] This does not account for lifecycle burdens.

## Arithmetic and illustrative results

`N₂O input (kg/h) = gas flow (Nm³/h) × volume fraction × 44 (kg/kmol) / 22.414 (Nm³/kmol) = 0.09815 kg/h`.

`Gross avoided N₂O (t/year) = 0.09815 × emission hours × annual net-to-stack reduction fraction / 1,000`.

| Assumption case | Emission hours/year | Reduction incl. bypass | Gross N₂O avoided (t/year) | Gross AR6 CO₂e (t/year) |
| --- | ---: | ---: | ---: | ---: |
| Low | 6,000 | 30% | 0.177 | 48.2 |
| Central | 8,000 | 70% | 0.550 | 150.1 |
| High | 8,500 | 85% | 0.709 | 193.6 |

These are rounded *gross direct* figures at a fixed assumed inlet concentration; the lower/upper rows are scenarios, not statistical confidence limits. If inlet N₂O concentration or flow halves while other inputs stay fixed, gross results halve. The central 0.550 t N₂O implies at least ~184 kg acetate ion/year by the README's ideal 0.34 kg/kg stoichiometry; real feed exceeds this when oxygen, biomass and competing electron sinks consume donor. At an illustrative 2× stoichiometric acetate feed, ~369 kg/year is required; that factor is an assumption, not a measured dose. The loop's donor-derived CO₂, supply-chain emissions and COD disposal must be assessed separately, rather than subtracted using an invented emissions factor.

`Net CO₂e/year = gross N₂O avoided × 273 − electricity CO₂e − donor/material/transport CO₂e − additional downstream N₂O/CH₄/CO₂e.` If the last terms cannot be measured or defensibly estimated, **net benefit is unknown**. For each operating interval, close the cassette boundary as `inlet gas N₂O = treated-outlet gas N₂O + bypass gas N₂O + loop inventory change + liquid discharge N₂O + apparent consumption`; apparent consumption is **not** proven conversion until leaks and unmeasured sinks are excluded. Compare paired baseline/trial plant-wide gas and dissolved N₂O loads to detect relocation; sampling uncertainty and analyzer drift must accompany every term. Directly measured N₂ production, where feasible, and controls for alternative sinks can help distinguish conversion from dissolution or storage.

## Scale, cost and uncertainty

For illustration only, 100 qualifying installations at central-case performance would yield ~55 t gross N₂O or ~15,010 t gross CO₂e annually before lifecycle deductions; there is no evidence that 100 eligible sites exist. At the README's unquoted US$2,000–5,000/year operating target, central-case operating cost alone is roughly US$13–33 per gross tonne CO₂e, excluding capital, cover, permits, verification and lifecycle losses. Gross cost is not the price of certified net abatement. Utilization, source dilution, actual removal, maintenance, local electricity intensity and acetate sourcing can reverse the result; a 12-month monitored pilot should publish raw paired loads, uncertainty intervals, downtime and cost before any extrapolation.

## Sources

[1] https://www.nature.com/articles/s41893-024-01420-9
[2] https://pmc.ncbi.nlm.nih.gov/articles/PMC11959682
[3] https://www.epa.gov/ghgemissions/understanding-global-warming-potentials

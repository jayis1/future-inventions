# Dawn Oxygen Refuge Loop — Conditional Impact Analysis

**Author: jayis1.** These are planning scenarios, not measured benefits. The design is an untested TRL 2 concept, with no demonstrated fish survival, whole-pool restoration or greenhouse-gas benefit.

## Boundary and inputs

- Geography: hypothetical approved freshwater drought pools; one 1 L/s loop per eligible pool, with no transfer between water bodies.
- Time horizon: one 12-week (84-day) hot season per year, running 12 h/night when needed. Assumed 80% effective operating fraction captures maintenance, outage and low-irradiance days; actual irradiance and battery autonomy require site tests. No assumption of continuous 24-hour operation.
- **Target**, not observation: 2 mg/L inlet-to-outlet DO increase at 1 L/s = 7.2 g O₂ transferred/h while running, with 50 W combined electrical input. Gross transfer counts water leaving the loop, *not oxygen retained in habitat*.
- Equipment target: US$1,400/unit ex-workshop at 1,000 units/year by 2040; unquoted US$150/unit-year service allowance. No permits, installation, PV replacement, assessment or labour outside the assembly estimate are included. These budgets are not present-day vendor prices.

## Arithmetic

`effective hours/unit = 84 days × 12 h/day × 0.80 = 806.4 h/season`.

`gross O₂/unit = 806.4 h × 7.2 g/h = 5.806 kg/season`; `electricity/unit = 806.4 h × 0.05 kW = 40.32 kWh/season`. The implied loop transfer is `0.144 kg O₂/kWh` at the design point, not a standardized aerator rating. PV energy balance, battery losses and panel yield are unmeasured; the energy figure is load consumption, not grid demand or guaranteed solar output.

| Conditional units across distinct permitted pools | Gross O₂ transferred/season at target | Load electricity/season | Ex-workshop equipment target | Annual service allowance |
| ---: | ---: | ---: | ---: | ---: |
| 10 | 58.06 kg | 403.2 kWh | US$14,000 | US$1,500 |
| 100 | 580.61 kg | 4,032 kWh | US$140,000 | US$15,000 |
| 1,000 | 5,806.08 kg | 40,320 kWh | US$1,400,000 | US$150,000 |

Sensitivity: if actual measured DO gain is 1 mg/L instead of 2 mg/L at the same flow and hours, gross oxygen totals halve; if duty fraction is 40% instead of 80%, both oxygen and load-energy totals halve. Neither change establishes the net refuge effect. For an illustrative 10,000 L *fully mixed* volume, 7.2 g/h without any demand or exchange would be only 0.72 mg/L/h; real demand, nonuniform mixing and losses make this an upper-bound illustration, not a pool prediction. As fish, microbes and sediment consume oxygen, retained DO can be zero or negative even if the transfer target is met.

## What the pilot must establish

Measure intake/outlet flow and calibrated DO with actual temperature/pressure/salinity, fish-depth DO gradients, overnight oxygen demand, sediment disturbance, injury and power availability. Compare hours below the fisheries-approved species/life-stage threshold to a maintained conventional aerator and an untreated site only where ethical. EPA's general fish-stress guidance is not a site-specific clearance threshold.[1] The EPA factsheet documents species- and life-stage-dependent criteria and early-morning minima.[2] USGS DOTABLES supplies saturation estimates across temperature, pressure and salinity.[3] Report confidence intervals, missing-data periods and adverse events before scaling; do not infer fish saved from gross kilograms transferred.

## Sources

[1] https://www.epa.gov/national-aquatic-resource-surveys/indicators-dissolved-oxygen — EPA Indicators: Dissolved Oxygen
[2] https://www.epa.gov/system/files/documents/2021-07/parameter-factsheet_do.pdf — EPA Dissolved Oxygen Factsheet
[3] https://water.usgs.gov/water-resources/software/DOTABLES — USGS DO solubility tables

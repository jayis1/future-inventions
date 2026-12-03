# Community Seed Viability Vault — Impact Analysis

**Author: jayis1. Status: illustrative scenario model, not measured impact or a forecast.** All three cases assume only eligible orthodox planting seed; a sealed cabinet is not a genebank, and passing germination is not field establishment. See [README](README.md) for design and source references [1] (FAO genebank standards) and [2] (seed-storage classification).

## Boundary and inputs

- Time horizon: 10 operating years after procurement; no discounting, inflation, cabinet failure or salvage included. The same 25-lot/25 kg cabinet is used in each case, with a maximum of 1 kg per occupied lot.
- Unit design capex: **US$260/cabinet** at an *unverified* 2038 production goal of 10,000/year, not a current market quote; applying it to even 10 cabinets is deliberately optimistic. Transport, training, calibrated meters, initial seed, assay equipment, backup stock and disposal are excluded from capex. Compare actual bids before investment.
- Baseline comparator: 25 identical airtight vessels without silica, matched by source lot and storage exposure, plus separately measured refrigerated storage where accessible. There are **no measured relative-benefit data** yet; differences in seed retained, avoided loss, yields and revenue therefore remain unquantified.
- Scenario annual operating budgets per cabinet are illustrative allowances for staff, tests, seals and silica: low US$180, base US$120, high US$80. These are **not quotes** and may be inadequate; add meter, shipping, backup, regeneration and disposal costs when known. Passive storage electricity is 0 kWh/year by design; optional solar regeneration energy is unmeasured, and test equipment or laboratory electricity is excluded.
- Occupancy counts represent lots, not distinct varieties: repeat accessions may share a variety. A passing lot means its *tested germination* meets a locally approved absolute planting threshold after 12 months; the assumed pass fractions below are hypothetical, **not demonstrated advantages over control**. Annual replacement is a scenario flow of occupied lots, not additional simultaneous capacity.

## Ten-year scenario arithmetic

| Assumption or output | Low | Base | High |
|---|---:|---:|---:|
| Cabinets | 10 | 100 | 1,000 |
| Occupancy (fraction of 25 slots) | 60% | 80% | 90% |
| Assumed 12-month passing fraction of occupied lots | 50% | 70% | 85% |
| Assumed annual replacement fraction of occupied lots | 20% | 10% | 5% |
| Occupied lots (= cabinets × 25 × occupancy) | 150 | 2,000 | 22,500 |
| Nominal seed mass at 1 kg/lot (upper bound, kg) | 150 | 2,000 | 22,500 |
| Passing lots at one annual test (= occupied × assumed pass fraction) | 75 | 1,400 | 19,125 |
| Lots needing annual replacement (= occupied × replacement fraction) | 30 | 200 | 1,125 |
| Initial cabinet capex (US$ = cabinets × 260) | 2,600 | 26,000 | 260,000 |
| Annual operating allowance (US$) | 1,800 | 12,000 | 80,000 |
| Ten-year nominal cabinet + operating cost (US$) | 20,600 | 146,000 | 1,060,000 |
| Annualized cost per passing lot-year (US$) | 27.47 | 10.43 | 5.54 |

Cost formula: `(capex / 10 + annual operating allowance) / passing lots`. It assumes the same occupancy and passing fraction in each year and ignores assay sampling losses; these assumptions must be replaced with audited lot histories. Passing lots in the table are **one-year snapshot equivalents**, not ten-year cumulative distinct accessions. The low/high labels are internally consistent *scenarios*, not statistical confidence limits.

## Validation and sensitivity

The existing concept proposes ≥80% retention of each qualified lot's own initial germination percentage at 12 months, under logged 20–35 °C and 60–90% external RH. This is a separate **unvalidated target**, not the 50/70/85% *fraction of lots passing* used above. Report both quantities and their confidence intervals; test at intake, six and 12 months using species-specific replicates, record destructive seed consumption, and compare paired control differences. A cabinet that stores 25 kg but fails identity or viability tests yields **zero releasable planting lots**.

If only half the base-case lots pass rather than 70%, passing lots fall to 1,000 and annualized cost rises to US$14.60 per passing lot-year (US$14,600 annualized / 1,000 lots); the comparator still determines whether any benefit exists. A major heat excursion can affect every lot despite intact seals. Quarantine, retest and replace failures; budget for a separate backup and for legally compliant seed transfer. No credible conversion from stored kilograms to harvest yield, biodiversity gain, livelihoods or people served is available without field trials, grower consent and baseline data.

## Evidence to collect before any impact claim

Track actual unit quotes, technician time, meter calibration, storage and regeneration energy, seed consumed by germination assays, ingress rate and gasket failures, occupation and withdrawal logs, accession identity, genetic representation after regeneration, disposal and maintenance costs. Publish matched control outcomes by crop and site; report uncertainties and adverse events as well as successes. Restrict sensitive provenance and ownership records to authorized stewards. Scaling stops if passing lot-years per full cost are worse than accessible alternatives.

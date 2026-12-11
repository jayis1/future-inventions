# Bridge Scour History Witness

**Author: jayis1** · Research concept (TRL 2) · 2026-12-11

## Problem

Floodwater can remove sediment supporting a bridge pier, and the hole may refill as water falls. A later visual inspection cannot reconstruct the deepest erosion. Bridge owners need timely, interpretable evidence for inspection and closure decisions; a sensor does not replace an engineer's scour plan.[1][2]

## Solution

A removable, bridge-authority-installed probe beside a selected pier records two different views of the bed: a string of individually replaceable heated temperature sections estimates the *current* sediment–water boundary, while a separately serviced mechanical sliding collar retains the *deepest observed* bed lowering. A solar-fed, offline logger records water level, raw thermal responses, collar position, power and sensor health. Its local display shows **inspection needed**, **no threshold crossing observed**, or **unknown**—never “bridge safe.” A bridge engineer specifies probe location, reference datum and action threshold from the site-specific plan; neither this probe nor its software sets structural capacity.

## Key Innovation

Sonar, magnetic sliding collars and driven probes already monitor scour; the collar can retain maximum erosion while sonar follows refilling.[2] Active-heating temperature sensing of the sediment–water interface has also been studied; this is **not a new sensing principle**.[3] The proposed research question is whether a **serviceable, low-energy thermal profile plus independent mechanical maximum-depth memory and explicit unknown-state accounting** can provide useful flood-history evidence at sites where a single sensor is ambiguous or damaged. The mechanical witness and thermal estimate are logged independently, not averaged into false certainty. Unlike this repository's [Chloride-Ledger Bridge Patch](../chloride-ledger-bridge-patch/), which treats chloride in concrete, this measures changing riverbed cover; neither is structural reinforcement. No patent novelty or measured performance is claimed.

## Target Cost

**Unquoted planning target in 2040 US dollars at 1,000 units/year:** US$380 ex-workshop for a 2 m, eight-section probe and logger: US$110 replaceable stainless/HDPE probe, US$90 eight sealed thermal cartridges and harness, US$70 collar/readout, US$65 controller and battery, US$45 small photovoltaic panel and assembly allowance. This is a preliminary allocation, not vendor pricing. Engineering, permitted installation, protective mounting, survey, calibration, traffic management, flood inspections, replacements, taxes and disposal are extra; total installed and annual ownership costs are unknown. Aim for field-replaceable sections, separable recyclable metals/plastics and an owner-replaceable battery rather than disposable embedded transmitters.

## Impact

A 20-site, two-flood-season research pilot would compare time-stamped maximum-depth evidence with surveyed bed elevations and an independently operated conventional sonar/collar where suitable. The design target is to flag a preselected depth threshold within 15 minutes of a confirmed crossing, resolve bed position to one 0.25 m segment, and keep **false reassurance at zero in the controlled fault-injection suite**; these are targets under test, not safety guarantees. Benefits to bridge access or injury prevention are unquantified. Only a bridge authority may act on a reading under an engineer-approved plan; uncertain or missing data trigger inspection, not an automatic declaration of stability.

## Boundaries and validation

- First falsification test: in a flume, compare eight thermal sections in saturated sand, silt, gravel, flowing water and stagnant water at 0–25 °C and 0–2 m/s, including partial burial, infill and seasonal drift. If the boundary cannot be identified within one 0.25 m segment with a pre-registered uncertainty interval, report unknown and abandon the thermal-depth claim.
- Proposed pulse: at most 1 W for 20 s per section, once per 15 minutes during high water. Eight pulses are at most 160 J per complete profile, or approximately 0.178 W time-averaged at one profile per 15 minutes; electronics, level sensing, charging losses and standby power are additional and must be measured. Aim for under 0.5 W average total demand in event mode and seven days on a 100 Wh usable battery **only if** measured consumption supports it.
- Debris impact, collar binding, cable abrasion, corrosion, icing, burial or loss of one section may invalidate evidence. Log heartbeat, battery voltage and pulse current; a missing heartbeat, implausible thermal profile, disagreeing independent sensors or broken cable yields **unknown**. A redeposited bed can conceal a historical maximum: retain the collar event and time-stamped log separately.
- Installation requires hydraulic and structural permissions, protected routing and a location outside the foundation load path; do not drill or weaken a pier, obstruct flow or enter floodwater for servicing. A probe at one location cannot represent the entire foundation. No cameras, personal tracking, automatic closure actuator or remote-control requirement. Local paper export remains possible if telemetry fails.

Technical test plan: [SPECIFICATION.md](./SPECIFICATION.md).

## How It Works

A bridge engineer selects a vulnerable, accessible point beside—not through—the pier, approves a non-load-bearing mounting detail and surveys the carrier and separate collar guide against a stable bridge datum. Eight 0.25 m cartridges span 2 m. During high water, the controller delivers a measured, current-limited heat pulse to each sealed stainless-shell cartridge and compares its two thermistors' baseline-corrected cooling curves with site-calibrated wet-sediment and free-water response distributions. Different heat transfer *may* locate the present bed boundary; silt, pore flow, stagnant water and ice can erase the distinction, in which case the result is **unknown**, not a fabricated depth. The independently sliding magnetic collar follows bed lowering and retains its deepest reached position after infill, subject to jamming and guide movement. Neither instrument directly measures footing strength.[2][3]

Each record binds device ID, calibrated datum, clock time, raw thermal traces, delivered energy, water level, collar position, uncertainty interval and health flags. The operator surveys the mounting datum again after floods; movement invalidates comparisons until reconciled. A verified collar crossing remains an inspection trigger even when the thermal estimate later shows deposition. A missing sample, stale clock, lost power, disagreement or unreadable witness yields **unknown**. Staff use dry-access local readout or paper export after communications loss; qualified bridge personnel apply their own scour plan and decide inspections or closures.

## Technical Architecture

**Wet end → edge logger → human review:** replaceable HDPE/stainless cartridges, separate guided collar and protected water-level pickup feed isolated switches and an offline logger with nonvolatile event records. A solar panel charges a replaceable battery; voltage, pulse current and heartbeat are logged with measurements. Site calibration stores response distributions and datum/sensor identifiers, not a universal bed threshold. The classifier outputs a plausible elevation interval and validity state; a separate rule compares valid observations with a site-specific engineer-set action elevation without collapsing the thermal and collar evidence into one score. A local status display distinguishes **inspection needed**, **no threshold crossing observed** (only for valid coverage), and **unknown**. Optional export is one-way evidence transfer, not automatic bridge control. Mounting, wiring and retrieved hardware must remain serviceable without penetrating the load-bearing pier or entering floodwater.

## Performance Benchmarks

These are **unvalidated prototype targets, not measured results**. Conventional sonar can track a current bed and sliding-collar systems can retain maximum scour; neither is a like-for-like quantified baseline for this proposed paired, serviceable design.[2] Published active thermal sensing establishes a research comparator, not evidence that this implementation outperforms it.[3] The pilot must measure both comparators at the *same site and event* before claiming an advantage.

| Metric | Proposed target and test conditions | Current comparator / evidence gap |
| --- | --- | --- |
| Bed-boundary localization | Correct 0.25 m interval for ≥95% of **classifiable** blind flume profiles across sand/silt/gravel, 0–25 °C and 0–2 m/s; also report abstention rate and uncertainty | Surveyed bed is ground truth; matched sonar error must be measured, not assumed |
| Maximum-depth memory | Within one 0.25 m interval during controlled scour/refill; jammed collar must be flagged | Compare separate collar guide against surveyed deepest bed, including induced jams |
| Crossing latency | ≤15 min from confirmed crossing while powered, **only if** pulse and readout complete within the 15 min sampling interval and crossing persists; test worst-case timing and report missed events | Compare time-synchronised reference monitor and log clock drift |
| Fault indication | Zero false “no threshold crossing observed” indications in a predeclared injected-fault suite; not a field safety guarantee | Test broken leads, mounting drift, ice, burial, loss of power and sensor disagreement |
| Energy and service | ≤160 J per eight-pulse profile (1 W × 20 s each), ≈0.178 W pulse average at 15 min intervals; <0.5 W *total* event-mode target; quarterly inspection target | Meter logger, sensor and charging losses; 100 Wh usable battery has a theoretical seven-day ceiling of 0.595 W average before any additional reserve; 0.5 W would consume 84 Wh, leaving 16 Wh from the stated usable capacity |
| Cost and durability | US$380 ex-workshop planning allocation at 1,000/year in 2040 dollars; two flood seasons at 20 sites | No vendor quotes, installed-cost benchmark or field uptime yet; report actual installed cost, failures and unusable-data fraction |

## Deployment Scenarios

- **Flash-flood rural crossing:** A road authority surveys a protected pier location before storm season. After a rise, crews retrieve the offline history from safe access; a retained collar excursion prompts their prescribed inspection even if sediment has returned.
- **Debris-prone urban bridge:** A bridge engineer trials a guarded probe alongside conventional survey/sonar at one pier, checking whether strikes or local turbulence make readings unusable. An unknown state prompts standard post-event inspection rather than delaying it.
- **Remote seasonal crossing:** A small authority uses local solar power and logged evidence where telemetry is unreliable. Scheduled dry-season service replaces cartridges and battery; no alert receipt is presumed during a communications outage.

## Risks & Mitigations

- **False bed classification or unrepresentative point:** pore flow, temperature gradients, sediment type and spatially uneven scour can confuse the thermal boundary. Blind multi-sediment flume tests, surveyed controls and explicit abstention precede any site-specific threshold use; one point never certifies a whole foundation.
- **Datum drift or damaged mechanics:** debris, abrasion, corrosion, fouling, freeze–thaw, burial and a stuck collar can produce plausible but wrong history. Independently survey datum after floods, inspect guide travel from safe access, compare sensors without voting away disagreement, and replace sealed modules; inability to confirm travel means unknown.
- **Lost or tampered evidence:** dead battery, stale clock, disconnected export or corrupted records can hide an event. Log health and sequence numbers, use integrity checks and operator-controlled read-only exports, and treat gaps or unverified timestamps as unknown; test recovery under power interruption. No network link is required for basic operation.
- **Installation and lifecycle harm:** mounting can alter hydraulics, snag debris or damage habitat; installation needs structural/hydraulic approval and environmental permits where applicable. Reject unsafe sites, keep hardware outside the load path, inspect after floods and retrieve batteries, polymers and metal at end of life. The authority owns records and controls access; no personal surveillance is needed.

## Vision for 2050

If independent pilots show that dual histories improve *interpretation* without hiding invalid readings, bridge owners could maintain a repairable record of where riverbeds moved during floods, alongside surveys and engineering inspection. Standardized raw-event exports could help engineers compare seasonal changes across sites. This is a conditional infrastructure practice, not a forecast of prevented collapses or a replacement for trained inspection: unreadable evidence still means investigate.

## Sources

[1] https://pubs.usgs.gov/of/2005/1374 — USGS Bridge Scour Monitoring Methods at Three Sites in Wisconsin
[2] https://www.fhwa.dot.gov/engineering/hydraulics/pubs/09111/09111.pdf — FHWA HEC-23 bridge scour countermeasures
[3] https://www.mdpi.com/1424-8220/23/7/3758 — High-Resolution Monitoring of Scour Using Fiber-Optic Distributed Temperature Sensing

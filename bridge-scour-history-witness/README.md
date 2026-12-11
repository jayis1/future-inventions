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

## Sources

[1] https://pubs.usgs.gov/of/2005/1374 — USGS Bridge Scour Monitoring Methods at Three Sites in Wisconsin
[2] https://www.fhwa.dot.gov/engineering/hydraulics/pubs/09111/09111.pdf — FHWA HEC-23 bridge scour countermeasures
[3] https://www.mdpi.com/1424-8220/23/7/3758 — High-Resolution Monitoring of Scour Using Fiber-Optic Distributed Temperature Sensing

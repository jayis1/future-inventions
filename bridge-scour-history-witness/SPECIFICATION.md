# Bridge Scour History Witness — Research Specification

**Author: jayis1** · Unvalidated design targets · 2026-12-11

## Architecture and physical mechanism

A removable 2 m slotted HDPE/stainless-steel carrier holds eight sealed 0.25 m thermal cartridges. Each cartridge has a resistive foil heater bonded to a stainless shell and two calibrated thermistors, one near the heater and one as a local reference; an isolated current-limited switch delivers a measured pulse. Thermal conduction into saturated sediment and convection into water can produce different temperature-time curves, but grain size, pore-water movement, ice and stagnant water can erase that contrast. Subtract pre-pulse temperature and compare response shape and delivered electrical energy against *site-calibrated* water and sediment distributions; do not assume one universal threshold. Record raw data and the interval of plausible bed elevations, not just a classifier label. Active thermal scour sensing has published laboratory precedent; this design's performance is untested.[3]

An independently read magnetic sliding collar on a separate anchored guide stores maximum downward travel. The collar is established art and cannot report infill or a missed event caused by binding.[2] Place the two measurements close enough for a useful comparison without assuming the bed is uniform around the pier. A vented, protected water-level sensor establishes the wet/dry condition; its blockage is a detectable fault, not a basis for a depth claim. Survey the probe and collar to an independent bridge datum before and after each flood. Mount only under engineer-approved plans without penetrating a load-bearing pier or interfering with navigation, ecology or hydraulic clearance.

## Prototype acceptance plan

| Gate | Research target, not achieved | Method and rejection |
| --- | --- | --- |
| Boundary localization | Correct 0.25 m interval in at least 95% of classifiable flume profiles; report coverage and all abstentions | Blind comparisons against surveyed bed across sand, silt, gravel, stagnant and moving water, 0–25 °C and 0–2 m/s; reject if uncertainty makes crossing ambiguous |
| Historical maximum | Collar reports deepest mechanically reached 0.25 m interval within one segment | Repeated scour/refill and deliberate collar jamming against measured reference; jamming must be marked unknown |
| Alert latency | Within 15 minutes of confirmed engineered threshold crossing when powered and sampled | Synchronize ground-truth survey/sensor clock; report missed events and false alarms separately |
| Energy | Eight 1 W × 20 s pulses = at most 160 J per event profile, approximately 0.178 W averaged at 15-minute sampling | Meter actual total event-mode load including switches, logger and water-level sensor; target <0.5 W average and seven days from a tested 100 Wh usable battery, with reserve and aging accounted for |
| Fault behavior | Zero false “no threshold crossing observed” indications in the predeclared fault suite | Inject open/shorted leads, dead battery, absent sensor, stuck collar, drift, telemetry loss, buried probe, ice and debris; verify visible unknown state and retained raw log |
| Durability | Two flood seasons at 20 permitted sites, quarterly maintenance target | Inspect seals and abrasion after floods; track failures, actual service time and unusable-data fraction, no assumption of maintenance-free operation |

**Decision rule:** A thermal/collar disagreement or missing heartbeat cannot be adjudicated by voting. The logger retains both independent readings and marks the threshold assessment unknown until a bridge engineer reviews conventional observations. A collar-confirmed crossing remains an inspection trigger even if later thermal readings show infill. A clean reading at a single point never establishes foundation safety. Site-specific action/closure thresholds belong to the bridge owner's engineer-approved scour plan, not to this prototype.[2]

## Failures, service and end of life

Debris and ice may bend the carrier; sand can jam the collar; dissolved salts and biofouling can corrode or insulate sensors; a cable can abrade; photovoltaic output can fall during storms. Use protected downstream routing, strain relief, replaceable sealed harnesses and a visibly checkable local indicator. Inspect after each flood and at least quarterly during pilots. Replace damaged cartridges and battery from dry, permitted access only. If recovery or sealing requires disturbing the foundation or creating habitat/navigation harm, reject that installation. Recover rather than abandon probe, wiring and battery; dispose of electronics/battery under local rules and recycle separated metals where feasible.

No patient or personal data, location tracking of individuals, surveillance sensor or automatic control function is included. This is research instrumentation, not a certified bridge-safety instrument or substitute for inspection.

## Sources

[2] https://www.fhwa.dot.gov/engineering/hydraulics/pubs/09111/09111.pdf — FHWA HEC-23 bridge scour countermeasures
[3] https://www.mdpi.com/1424-8220/23/7/3758 — High-Resolution Monitoring of Scour Using Fiber-Optic Distributed Temperature Sensing

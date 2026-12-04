# Chloride-Ledger Bridge Patch

**Author: jayis1** · Research concept (TRL 2) · 2026-12-04

## Problem

Chloride ingress from road salt and marine spray can corrode steel in reinforced concrete. A U.S. congressional research report counts about 42,000 public-road bridges in poor condition as of June 2025, although this is **not** a count of chloride-damaged bridges and a poor rating does not itself mean unsafe.[4] Repair of a contaminated surface without diagnosing deeper concrete, collecting treatment liquid or preventing renewed ingress can leave the underlying problem unresolved. Bridge closures and detours affect large populations; no population benefit is attributed to this proposal.

## Solution

A **removable, contained treatment mat** for a qualified, accessible, chloride-contaminated bridge-deck patch couples a reusable conductive titanium-mesh external anode to a sealed, replaceable cellulose/synthetic-fiber absorbent liner. A perimeter EPDM gasket and mechanically restrained HDPE tray collect electrolyte rather than letting it run to the deck edge. A licensed bridge engineer first surveys delamination, rebar continuity, prestressing, coatings, cracks, traffic loading and drainage; unsuitable areas are repaired or excluded. During a permitted electrochemical chloride extraction (ECE) treatment, an isolated, current-limited DC supply connects embedded reinforcing steel as cathode and the temporary mesh as anode. Chloride ions migrate toward the anode; laboratory assays of captured liquid and depth-profiled concrete cores track whether the local treatment actually changed chloride distribution.[1][2]

**Prototype scope, not an operating recipe:** a single 1 m² test pad on a noncritical, de-energized laboratory deck specimen, with independent current, voltage and liquid-leak measurements. Treatment duration, charge, electrolyte chemistry and permissible electrical exposure are set by a qualified engineer for the test material, not by this concept. FHWA describes ECE as an established rehabilitation technique and reports that treatment can remove only some of the chloride; remaining chloride and later re-entry still matter.[1][2]

## Key Innovation

ECE, mesh anodes, core sampling and corrosion surveys are prior art.[1][2][3] The proposed research departure is a **reusable, individually isolated patch paired with an auditable mass-and-quality ledger**: each numbered pad has measured input water/electrolyte, collected liquid and chloride assay, leakage blanks, current history and paired concrete depth profiles. A treatment is reported as *unverified*, not successful, if either the capture balance or independent core/survey evidence is missing. The aim is to test whether small, contained, repairable pads can make difficult local interventions more accountable than a conventional blanket ECE job; neither global novelty nor superior performance is established. Unlike the repo's [Electromineral Pipe Regenerator](../electromineral-pipe-regenerator/) for water-pipe lead release and [Continuous-Load-Path Roof Tie](../continuous-load-path-roof-tie/) for wind load transfer, this targets chloride migration inside existing concrete and treatment-effluent containment.

**Proposed, falsifiable gates:** on 12 laboratory 1 m² reinforced specimens with known chloride profiles, compare six patch-treated specimens with six conventional engineer-designed ECE specimens, all receiving matched engineering assessment and sealed runoff collection. Publish measured charge (A·h/m²), treatment electricity (kWh/m²), chloride inventory in captured liquid (g/m²), liquid leakage (L/m²), depth-profile changes with sampling uncertainty, damage and cost. An aspirational containment target is **≥95% recovery of deliberately applied and generated free liquid by volume** in wet, inclined and simulated-rain tests; it is not a chloride-removal or structural-safety claim. Reject the patch if leakage cannot be contained, core profiles do not improve relative to comparator, or any electrical or concrete-damage criterion fails. A liquid chloride balance cannot by itself prove extraction from the steel interface: electrolyte contamination, uncollected pools and coring variability can bias it.

## Target Cost

**Unquoted 2040 planning target in 2040 US dollars at 1,000 reusable pads/year:** US$460 per 1 m² pad ex-workshop: US$150 titanium mesh, US$90 gasket and HDPE tray, US$110 sealed connectors/hoses, US$60 replaceable liner/retainer and US$50 assembly and leak check. Assume 20 qualified uses with replacement liner/gasket at US$35/use, giving a nominal **US$58/use** for pad amortization plus consumables, excluding capital financing and failures. Engineer inspection and design, power supply, electricity, laboratory core and liquid assays, access/scaffolding, traffic management, permits, effluent transport/treatment, concrete repairs, coating, inspection and taxes are **not included**; the actual installed treatment cost is unknown and may dominate. Recycle clean separated HDPE and metal where accepted; classify and dispose of chloride-rich liquid and contaminated liner under local rules, never into soil or storm drains.

## Impact

If independently validated over 10–20 years, local bridge owners could get a documented option for limited accessible chloride-affected areas rather than assume every slab needs the same treatment. The broader 2050 aspiration is longer service of repairable infrastructure and less replacement material, but no service-life extension, avoided emissions, savings or accident reduction is claimed. Compare against conventional repair, cathodic protection, ECE and replacement on whole-life cost and measured corrosion progression; where existing methods win, use them.

## Safety, maintenance and validation

- This is **not a DIY structural repair**. A bridge engineer controls selection, electrical safety, traffic and access, material compatibility, permissible currents and post-treatment sealing. Exclude prestressed or post-tensioned members unless a specialist establishes hydrogen-embrittlement safety; exclude active cracks/delamination, uncertain rebar connections and unknown embedded services. ECE does not restore lost steel or concrete strength. FHWA field work documents failure where cracks, patch quality, electrolyte containment and current distribution were problematic.[3]
- A normally-off isolated supply, independent leakage shutoff, ground-fault protection, locked cables and bunded liquid tank are proposed safety controls. Loss of power or a broken electrode leaves the patch unverified; a leaking gasket, full tank, abnormal current, sensor drift or clogged return line requires immediate stop, capture/cleanup and engineer review. Neither a low current reading nor a dry-looking surface proves containment. Test each pad for leaks before every use and after transport; replace damaged seals and retire cracked trays or corroded connectors.
- Obtain before/after chloride depth profiles at matched locations, concrete condition and corrosion surveys; keep a matched untreated or conventional-treatment control and follow up annually for at least five years. Pre-register measurement uncertainty and failure criteria. Stop if corrosion recurs, chemistry damages concrete, exposure risk rises or retained effluent lacks an approved disposal route. Reducing chloride near the steel is not proof of structural adequacy or permanent passivation.[2][3]
- No cloud, location surveillance or personal tracking is needed; paper or local audit records identify only the site and pad. Pilot only under a bridge authority's permitted, independently monitored research program.

## How It Works

A qualified engineer first maps rebar, cracks, chloride-by-depth and existing deterioration; the patch is for a bounded, sound, accessible area, not for spalled or structurally deficient concrete. On an approved test specimen or permitted bridge pilot, the restrained HDPE tray seats its EPDM seal around the treatment area. An electrolyte-wetted liner maintains ionic contact between concrete and titanium-mesh anode without an open pond. The isolated supply makes the connected reinforcing steel cathodic; negatively charged chloride moves through concrete pore solution toward the positive anode. This is *migration*, not a chemical destruction of chloride, and extraction is nonuniform around steel and through the cover.[1]

Meter input and recovered liquid independently; assay both for chloride and retain blanks to catch contamination. Log current and voltage while a separate leak sensor, bunded tank and shutoff supervise the circuit. After de-energizing and capturing waste, an independent lab compares paired before/after cores by depth alongside condition surveys. A capture ledger can establish accountability for liquid, but cannot substitute for concrete sampling or prove that steel is safe. Engineer-reviewed surface protection and continued inspection address re-entry of chloride.[1][2]

## Technical Architecture

- **Mechanical/chemical boundary:** replaceable absorbent liner inside restrained HDPE tray; EPDM seal and secondary bund route all free liquid to a labeled, closed tank. Match substrate and weather exposure before selecting a seal; inspect for bypass at cracks and joints.
- **Electrical boundary:** reusable titanium mesh, individually identified sealed leads, isolated current-limited DC supply, independent trip circuit and ground-fault protection. A fault or interrupted return path latches treatment off pending inspection; no unattended restart.
- **Evidence path:** calibrated input/output volumes → sealed samples and lab chloride assays → time-stamped current/voltage log → depth-resolved core results and engineer sign-off. An offline, site-specific ledger retains calibration, chain of custody, uncertainty and missing readings; missing records produce *unverified*, not a green status.
- **Operating boundary:** bridge authority owns access, traffic control, permissions, disposal and structural decisions. The pad is removed after treatment; it is not a permanent coating, cathodic-protection system or structural reinforcement.

## Performance Benchmarks

| Metric (basis) | Published comparator | Patch design target / measurement gate |
| --- | --- | --- |
| Chloride removed from concrete | FHWA describes roughly 20–50% removal for a defined ECE process; residual chloride can remain and later re-enter.[1] | **Not yet measured.** Report paired depth profiles and sampling uncertainty for six patch vs six conventional ECE specimens; no 20–50% guarantee. |
| Field treatment time and charge | A reported bridge-pile blanket trial ran 18 days at average 3.3 A/m², accumulating 1,350 A·h/m²; geometry, seawater electrolyte and temperature differ from a deck.[1] | **Not yet measured.** Record actual A·h/m², kWh/m² and elapsed time on matched specimens rather than promising a faster treatment. |
| Liquid containment | FHWA field work describes electrolyte leakage through small cracks on one site; this is a failure example, not a numerical baseline.[1] | **≥95% free-liquid recovery by volume** in wet, inclined and simulated-rain tests, with measured input, collected output and uncertainty; not a chloride-removal rate. |
| Installed economics | No comparable quoted full-service price is established here. | US$58/use pad-and-consumable planning estimate at 20 uses; record actual labor, access, lab, energy, waste and replacement costs separately. |

These are historical research comparators and prospective gates, **not head-to-head measured results**. A trial fails if containment, electrical integrity, concrete condition or independently assessed chloride profiles fail pre-registered criteria; do not infer bridge service life from a short experiment.

## Deployment Scenarios

1. **Laboratory bridge-deck specimen:** a bridge-materials lab compares one-square-metre pads against engineer-designed conventional ECE and untreated references, checking cracked and inclined mock-ups before any public-road exposure.
2. **Municipal winter-salt deck trial:** with bridge-authority permit and traffic closure, an engineer selects a small sound area where access, drainage capture and baseline cores are feasible. Nearby untreated/control areas and annual surveys distinguish local treatment from changing weather or later repairs.
3. **Marine substructure research site:** a coastal owner tests a geometrically suitable, accessible surface only after designing secondary containment and accounting for saline background electrolyte; a failed chloride balance is reported rather than reclassified as success.

## Risks & Mitigations

- **False reassurance and nonuniform treatment:** extraction near one core can miss chloride elsewhere; map multiple depths and locations, retain controls, and keep bridge inspection and structural assessment independent of the ledger.[1][2]
- **Chemical/electrical damage:** high charge or unsuitable electrolyte can harm concrete; FHWA reports softening and cracking under severe laboratory exposure.[1] An engineer sets material-specific limits, monitors anomalies and excludes prestressing absent specialist review.
- **Leaks and waste:** cracked concrete, bad seals, rainfall and tank overflow can release contaminated liquid; use secondary bunds, leak testing, a normally-off interlock and approved waste handling. Stop immediately on unaccounted liquid.
- **Durability and cost:** gaskets, liners, connectors and assays can outlive the economic case or drift out of calibration. Log uses, reject damaged hardware, measure whole-life costs and abandon the approach where conventional repairs perform better.

## Vision for 2050

If long-term pilots show durable corrosion control without hidden leakage or damage, a bridge owner in 2050 could order a targeted, auditable intervention instead of choosing between an undocumented spot treatment and a blanket repair. Each removable pad would travel with its own liquid balance and independent concrete evidence; failed sites would still move to conventional repair or replacement. This is a conditional infrastructure-maintenance scenario, not a forecast of safer bridges, lower emissions or extended life.

## Sources

[1] https://www.fhwa.dot.gov/publications/research/infrastructure/pavements/ltpp/10069/005.cfm
[2] https://www.fhwa.dot.gov/publications/research/infrastructure/pavements/ltpp/10069/002.cfm
[3] https://www.fhwa.dot.gov/publications/research/infrastructure/pavements/ltpp/10069/10069.pdf
[4] https://www.congress.gov/crs-product/R47194

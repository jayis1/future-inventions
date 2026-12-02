# Impact Analysis — Repairable Elastocaloric Cooling Cassette

**Author: jayis1.** Illustrative scenario, not measured performance or a forecast. Functional unit: **192 kWh of cooling delivered to one occupied spot over one illustrative cooling season**. No health benefit is monetized or claimed.

## Boundaries and assumptions

- Load: 0.2 kW useful cooling × 8 hours/day × 120 days/year = **192 kWh thermal/year** per operating unit. Same delivered cooling, indoor/outdoor conditions and humidity are required in an actual comparator trial; this example ignores part-load variation and is not whole-home cooling.
- Comparator: hypothetical efficient low-GWP vapor-compression unit with **wall-plug COP 3.0**, including its relevant fans and controls. This is a *scenario assumption*, not a published performance rating of a named product. Obtain a matched-load measured baseline before claiming advantage.
- Cassette: unmeasured pilot threshold **COP 2.0**; sensitivity case **COP 4.0** is an aspirational case, not an engineering promise. COP = delivered cooling / total wall electricity, including drive, circulation, both fans and controls. No cooling is delivered during outages.
- Fleet illustration: **100,000 operating units**, not a market estimate, with the same duty. Electricity emissions factor **0.4 kg CO2e/kWh** is a hypothetical grid scenario; evaluate actual local marginal or appropriate inventory factors before reporting real climate impact.

## Annual operating result

| Wall-plug COP | Electricity per unit (192/COP) | Difference vs COP 3.0 baseline | 100,000-unit electricity difference | Fleet emissions difference at 0.4 kg/kWh |
| --- | ---: | ---: | ---: | ---: |
| Comparator 3.0 | 64 kWh | 0 | 0 | 0 |
| Cassette threshold 2.0 | 96 kWh | **+32 kWh** | **+3.2 GWh** | **+1,280 t CO2e** |
| Cassette sensitivity 4.0 | 48 kWh | **−16 kWh** | **−1.6 GWh** | **−640 t CO2e** |

Positive differences mean extra consumption/emissions; negative differences mean potential savings. These electricity-only values are annual at full assumed uptake, not cumulative. At zero-carbon operational electricity the emissions difference tends to zero; at 0.8 kg/kWh it doubles. Any change in cooling hours, load or actual comparator COP changes the numbers linearly or through **E = Q/COP**. Demand rebound could increase total cooling even if per-unit COP improves.

## Refrigerant and materials: separate ledger

The cassette's water–propylene-glycol loop has no fluorinated working refrigerant, but the **avoided leakage term is not assigned a number**. A measured comparator's charge, refrigerant identity, annual leak/recovery rates and GWP would be required: avoided direct CO2e = (comparator lifetime kg released − cassette fluorinated kg released) × refrigerant GWP. Use an efficient *low-GWP* comparator, not an obsolete high-GWP straw man. Do not add a generic refrigerant benefit to the electricity table.

Net lifecycle difference over a declared lifetime = electricity difference × site-specific emissions factor × years + difference in manufacturing, replacements, service transport and disposal emissions − measured avoided direct refrigerant emissions. NiTi production, stainless frame, actuator and glycol, premature cassette replacements and take-back processing may reverse any operating benefit. Obtain supplier inventory, cycle-life field data and recycling yield; report ranges rather than zeroing unknown terms. At COP 2.0 in the example, electricity impact is worse even before embodied impacts; adoption requires evidence of a compensating, measured advantage or an improved design.

## Decision gates

Before a climate or affordability claim, independently meter equal delivered cooling at matched weather and humidity, identify a named comparator, test full-system COP and service life, price spares and installation, and audit lifecycle emissions with uncertainty ranges. Public-health evaluation must compare measured occupant heat exposure and comfort alongside shade and ventilation; this analysis projects **no lives saved**. Published NiTi regenerator results and a coil-bending mechanical-power COP are research context, not input data for these scenario calculations.[2][3]

## Sources

[2] https://link.springer.com/article/10.1007/s40830-024-00483-z
[3] https://www.nature.com/articles/s41467-023-43611-6

# Repairable Elastocaloric Cooling Cassette

**Author: jayis1** · **Status: TRL 2 research concept; no prototype performance, safety certification, or price has been measured.**

## Problem

Cooling access is an enormous public-health and energy-equity challenge: the IEA reports that about 3.5 billion people live in hot regions but only about 15% own an air conditioner.[1] Passive shade, ventilation, fans, and efficient conventional cooling remain first-line options. A refrigerant-free, locally serviceable small cooler could complement them where electricity exists, but it must earn its place against efficient low-GWP vapor-compression equipment, not merely against an inefficient incumbent.

## Solution

A modular **spot-cooling unit** cycles short, laterally supported nickel–titanium (NiTi) tubes under axial compression. Stress-induced martensitic transformation releases heat to a recirculating water–propylene-glycol loop; unloading reverses the transformation and absorbs heat from the indoor side. Timed valves alternately connect the tube regenerator to the indoor coil and outdoor radiator. A recuperator exchanges heat between successive fluid strokes; an electric screw actuator with a mechanical force limit drives the tubes. The liquid stays inside sealed metal/polymer plumbing; air never contacts the alloy. Hot-side heat must leave the occupied space through an outdoor radiator—this is not a room cooler if both coils remain inside one room.

The cartridge contains polished, individually supported tubes, captured fracture fragments, keyed dry-break couplings, and a mechanical cycle counter. A technician can isolate the low-pressure loop, replace the whole tube pack without opening the actuator, pressure-test it, and send the spent alloy to a metals recycler. No end user handles an energized drive or loose alloy fragments. NiTi tube compression and liquid-loop regeneration are published prior art; the **proposed integration** is a repairable, fault-accounted, standardized service boundary, not a discovery of elastocaloric cooling.[2]

## Key Innovation

The cassette makes *wear* a first-class design parameter: measured force–displacement hysteresis and outlet-temperature response are compared with a replaceable cartridge's commissioning baseline, alongside cycle count and leakage checks. A drift or fracture signal requires service rather than a silent claim of efficiency. The device is distinct from this repository's acoustic-gas **thermoacoustic heat pump** and solar-thermal **radiative-adsorption refrigerator**: it moves heat using mechanically cycled solid NiTi, an electric drive, and a contained liquid loop. Published tube regenerators have survived over 300,000 loaded cycles; that result does not establish this module's service life.[2] Published coil-bending air cooling has reported COP 3.7 measured against *rotational mechanical power*, not a comparable wall-plug COP after all auxiliaries.[3]

**Falsifiable pilot gates (not demonstrated):** at 30 °C outdoor air and 26 °C indoor return air, deliver at least 200 W total cooling (including any latent load) while producing a 10–15 K cold-to-hot *fluid-port* temperature lift; achieve wall-plug cooling COP ≥2.0 at the stated 200 W load, with actuator electronics, liquid pump, indoor blower, outdoor fan, and controls all metered. Report fluid-port and room-coil temperatures separately; a large zero-load span alone cannot pass. Cycle a representative cassette for ≥10 million loaded cycles at its declared stress and fluid temperatures with no fracture, leakage, or more than 10% loss of matched-condition cooling; this is a difficult qualification gate, not a promised lifetime. Compare energy, installed cost, noise and service intervals with a commercially available efficient low-GWP mini-split at the same indoor/outdoor conditions. Failure to beat a relevant incumbent on lifetime cost or environmental impact means redesign, not deployment.

## Target Cost

**Unquoted design ceiling:** US$400 ex-workshop per 200 W unit at 10,000 units/year by 2040, including the NiTi cassette, actuator, two air-side exchangers, pump/valves, controls, fans, enclosure and assembly. This is a target, not a supplier quote or retail price; installation of an outdoor heat-rejection route, electricity, transport, certification, repairs and alloy take-back are extra. Obtain itemized supplier quotes, replacement-cassette prices and a 10-year lifecycle comparison before making affordability claims. The small pilot capacity is for a person-sized cooled zone, not whole-home air conditioning.

## Impact

If independently validated and affordable, a repairable fluorinated-refrigerant-free device could provide localized thermal relief and reduce disposal of whole units when the working alloy wears out. **No avoided emissions or lives saved are claimed:** calculate climate impact with measured kWh per delivered cooling, local grid mix, manufacture/recycling emissions, service travel, and a like-for-like low-GWP comparator. Public health evaluation must also assess indoor heat exposure and comfort in real homes; this device cannot substitute for shade, safe ventilation, backup power, emergency heat planning or broader access to efficient cooling.

## Architecture, safety and test plan

- **Materials and cycle:** use supported, polished commercial NiTi tubes in a removable stainless frame; start with a bounded 1–3% compressive strain *screening window*, then set the allowable stress/strain by alloy-specific transformation, buckling and fatigue tests. Use inhibited water–propylene glycol in a sealed low-pressure loop with aluminum or copper heat exchangers isolated from dissimilar-metal corrosion by compatible fittings; verify seal compatibility and glycol containment. Do not copy a published tube's allowable stress onto a different batch.[2]
- **Thermal accounting:** meter delivered total cooling at the indoor coil (dry-air mass flow × moist-air enthalpy difference), electrical input at the wall and heat rejection at the outdoor coil. Check steady-state energy balance: outdoor heat should equal indoor cooling plus electrical input within instrument uncertainty. Measure at 30 °C, 35 °C and 40 °C outdoor air and multiple indoor humidity levels; declare the achievable operating envelope, derating and condensate production.
- **Fault state:** a snapped tube, stuck actuator, flow loss, pressure loss, overtemperature, or implausible sensor pair cuts actuator power and stops cooling, isolates the cartridge and displays a mechanical/service fault; never bypass the force limit on reset. Drain condensate to a cleanable tray with overflow shutoff to avoid mold and water damage. In a power outage the system stops safely, not passively cooling; retain accessible manual ventilation and heat-safety guidance. Incorrectly keyed or missing cassettes must not enable the drive.
- **Qualification:** bench-test strain and fatigue with individual tubes and production cassettes; inject blocked flow, jammed valves, sensor drift, fracture and coupling leaks; verify electrical, moving-part, chemical-contact, condensation, noise and hot-surface safeguards with qualified assessors before occupied-space trials. Take back NiTi and electronics for segregated recycling; capture glycol as regulated local waste, never discharge it to soil or drinking water. This is not a potable-water or medical cold-chain device.

## Sources

[1] https://www.iea.org/commentaries/staying-cool-without-overheating-the-energy-system
[2] https://link.springer.com/article/10.1007/s40830-024-00483-z
[3] https://www.nature.com/articles/s41467-023-43611-6

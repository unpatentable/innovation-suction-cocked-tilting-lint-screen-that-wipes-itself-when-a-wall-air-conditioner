# Suction-Cocked Tilting Lint Screen That Wipes Itself When a Wall Air Conditioner Stops

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Energy-Efficient Buildings](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=energy-efficient-buildings)

---

### Why We Invented This Technology
Many households that cool with a wall-mounted split air conditioner share a neglected chore: climb on a chair, open the cover, pull out dusty mesh filters, wash them, wait for them to dry and refit them. Nothing on most basic units shows when this is due, so people clean too early, too late or never. Those who suffer are ordinary families, renters and small shops in hot climates, plausibly around a billion people (my estimate, not a sourced count). It is hardest for older and disabled people who cannot safely reach a unit above head height. The harm per person is modest but recurring: weaker cooling, dust and musty air, and higher bills in the hottest months. A US Department of Energy estimate, seen only second-hand, credits replacing a clogged filter with 5-15% energy savings. It appears to be general AC guidance, not a measurement on split units in homes, and I found no field survey of how often households actually clean. If nothing changes, this small waste repeats every cooling season as more homes add air conditioning.

### The Innovation
## Abstract
A passive cap sits on the top intake of an existing wall-mounted air conditioner and replaces filter washing. Its smooth, perforated optical-film screen is a hinged, spring-balanced tray held up by a small magnet. When lint raises the pressure drop past about 5 Pa, the unit's own suction trips the magnet, tilts the tray and stores a few millijoules in a spring. When the fan stops and suction vanishes, the spring lifts the tray and advances a film wiper 20 mm, pushing lint into a multi-year sleeve. The clog is therefore sensor, trigger and power source. There is no motor, battery, wiring, washing or schedule, and a clean screen never moves.

## Background & Prior Work
Built-in self-cleaning filters exist, but most need dedicated motors. [EP2154441B1](https://patents.google.com/patent/EP2154441B1/zh) and its US counterpart carry a motorized sweeper. [US20170157547A1](https://patents.google.com/patent/US20170157547A1/en) describes an add-on cleaner with a powered brush. The closest motor-free idea found is [CN117968147A](https://eureka.patsnap.com/patent/CN117968147A), in which the outlet deflector's motion drives a cleaner across the filter through a rod. An earlier louver-driven version of this concept was abandoned because of that disclosure.

Pressure drop is also a known cleaning cue, for example in the systems discussed in [US4971026A](https://patents.google.com/patent/US4971026) and [US7055699B2](https://patents.google.com/patent/US7055699). In the excerpts reviewed it acts as a signal, not a power source. Here, pressure drop moves the screen itself, that movement stores the cleaning energy, and wiping is held back until suction disappears.

## Competitive Landscape & Strategic Edge
Panasonic, Daikin, Fujitsu General and others have sold premium units with automatic filter cleaning, but these features come with a new appliance. Owners of basic units are left with washable meshes, stick-on prefilter media that must be replaced, reminder lights or paid servicing. The blind spot is treating a clogged filter's pressure drop purely as a loss. Across a 0.2 m² screen, 5 Pa produces 1 N, which is enough to operate a light mechanism. The cap connects neither electrically nor mechanically to the air conditioner's moving parts, so one design can serve many brands. It also adds no load to the louver motor, unlike deflector-driven cleaning.

## Core Concept
**Architecture.** The cap has two main parts: a fixed base sealed around the top intake with closed-cell foam, and one tilting tray. The reference tray is 0.80 m × 0.25 m (A = 0.20 m²). It hinges along its rear edge on a polypropylene tape hinge, and its front edge can fall 40 mm (about 9°). A 25 µm film gusset seals the other three sides. The tray carries the screen, a wiper loop and a ratchet, with a target mass of 100 g. The base carries the balance springs, magnet and lint chute. Once the perimeter seal is checked, the original meshes are slid out and stored, so no hidden filter remains to wash. If warranty terms require them, they stay in place and catch only residual fines.

**Optical-film screen.** Woven mesh lets fibers wrap around its threads. This screen adapts the perforated films used for window graphics, but with finer holes. It is 100–125 µm flame-retardant PET with 0.6 mm holes on a 0.85 mm hexagonal pitch, giving 45% open area. The burr-free side faces up and has the antistatic hard coat used on display-protection film (target 10⁸–10¹⁰ Ω/sq). Lint therefore rests on a flat, low-adhesion surface that a light lip can clear. Ribs every 50 mm keep it flat. At 540 m³/h, face velocity is 0.75 m/s and estimated clean pressure drop is 2–3 Pa.

**Wiper.** A ladder-shaped film loop, perforated along both edges like cinema film, runs around 12.7 mm sprockets at each end of the tray. The loop is 1.80 m long and carries two cross-battens 0.90 m apart, so about one is always on the screen. Each batten holds a 125 µm PET lip with 10 mm free height, deflected about 1 mm. Beam theory gives roughly 2 N/m of contact force. With an assumed friction coefficient of 0.3, drag is 0.15 N across the 0.25 m width. Adding 0.05 N for the loop gives a 0.20 N requirement. Guide rails hold the loop edges down. The loop only ever travels one way, so no reversing mechanism is needed.

**Pressure-gated energy storage.** Uniform suction on a rear-hinged tray is equivalent to a front-edge force F = ΔP·A/2, or 0.5 N at 5 Pa. Two long, soft extension springs lie along the base (1.25 N/m each, stretched about 300 mm). They cancel the tray's weight and leave a net upward front-edge force of 0.25 N at the top, rising to 0.35 N at the bottom. A flexible magnet strip with a shim adds 0.25 N of holding force at the top only. The behavior follows directly:

1. **Clean screen (2–3 Pa, 0.2–0.3 N):** suction cannot overcome the 0.5 N gate. Nothing moves or wears.
2. **Loaded screen (≥5 Pa, ≥0.5 N):** the magnet releases. Suction exceeds the spring force throughout the stroke, so the tray falls fully and cocks the spring. A light recoil spring winds in the slack drive cord and the pawl passes one tooth.
3. **Fan stops:** suction disappears. The springs raise the tray, the cord anchored to the base turns the drum, and the lip advances 20 mm. The magnet then re-latches.
4. **Next start:** the tray cocks again only if the screen is still loaded. Otherwise it stays still.

**Drive geometry.** The cord drum has a 72 mm circumference and a two-tooth ratchet, so 36 mm of cord gives one half-turn. The sprocket has a 40 mm circumference, so the same half-turn moves the loop 20 mm. The spare 4 mm of tray travel absorbs tolerances. A second pawl prevents reverse motion. At 70% assumed efficiency, the minimum available loop force is 0.25 × (36/20) × 0.7 = 0.32 N, about 1.6 times the requirement. Each drop receives about 20 mJ from the airflow. The spring stores 12 mJ and wiping uses 4 mJ.

**Why wiping waits.** Suction pins lint into the holes. Moving the lip needs about 0.16 N at the front edge, so the tray cannot finish rising until pressure drop falls below about 1 Pa, which in practice means the fan has stopped. The force balance itself enforces this timing, without a controller.

**Cleaning rate and disposal.** Forty-five gated stops produce one full pass. At two stops per day this takes 22 days, matching the three-week washing interval. The screen is cleaned in small strips, so its load is spread out and never reaches a single "overdue" state. The lip pushes lint off one end, past a stationary nylon comb, into a clear antistatic sleeve beside the unit. The sleeve holds 1.5 L and widens downward to prevent bridging. Assuming 10 g of lint per year at 30 kg/m³, it holds about four years' worth. A clip at its lower end, set within standing reach, opens over a bin.

**Ambient-light flag.** A fluorescent light-collecting acrylic strip on the tray's front edge glows at its exposed edge under room light. Seen from the floor, a lowered flag while running means "cocked". A flag still lowered after shutdown means "jammed". No electronics are involved.

**Calibration.** No airflow rig is needed. With the tray level, a 110 g weight at the screen center (equivalent to 5.4 Pa) must trip it, and 85 g (4.2 Pa) must not. Magnet shims set this window. For other sizes, springs and shims scale with screen area. The clean pressure drop should stay at or below 60% of the gate.

**Optional embodiment.** For fans that never stop, a tray-operated bypass vent could briefly collapse the pressure drop and make the tray cycle by itself. It might hover or chatter instead of cycling, and it admits unfiltered air. It is disclosed as experimental only.

## Physics & Logical Feasibility
All cleaning energy comes from fan work already being done on the airflow: about 20 mJ per event, or 0.04 J per day at two events. This is negligible beside the fan's consumption. Forces close in both directions. Suction at the gate (0.5 N) exceeds the maximum net spring force (0.35 N), and the minimum spring force (0.25 N) exceeds the wiping demand (0.16 N). Bending 125 µm film around a 12.7 mm sprocket gives about 1% surface strain, which PET should tolerate elastically.

The clean-pressure estimate uses a perforated-plate loss coefficient near 5, plus an allowance for viscous losses. The critical assumptions are that lint raises pressure drop to 5 Pa before cooling suffers noticeably, that dry household lint clears at about 0.6 N/m of lip drag, and that the fan stops regularly. All three need bench confirmation.

## Implementation Readiness & Key Constraints
Every component uses existing processes: film perforation, die-cutting, injection molding, small springs and magnet strip. A practical route is:

- **Months 0–3:** bench-test pressure drop, gate repeatability and lint release.
- **Months 3–8:** run 10,000-cycle endurance tests and airflow comparisons on several units.
- **Months 8–14:** conduct home trials, including pet, cooking and humid environments.
- **Months 14–24:** tool two or three widths with adjustable end seals.

Estimated development cost is $2–4 million, far below the ceiling. The main constraint is headroom. The reference cap raises the screen about 45 mm, so it needs roughly 150 mm between intake and ceiling to avoid restricting air entry. A low version with 20 mm travel and 10 mm steps suits tighter spaces but needs 90 stops per pass. Units with significant front-panel intake are outside the initial scope.

## Utility & Purpose
The cap removes the recurring decisions and handling that make people postpone filter care. After one installation, which does require reaching the unit, the household simply uses the air conditioner normally. The remaining task is opening a sleeve from the floor every few years. If the assumed ten-minute chore every three weeks disappears, each household recovers about three hours per year. Steadier airflow also helps preserve cooling capacity and limits the energy penalty of neglected filters. Immediate beneficiaries include renters, older people, people with limited mobility, low-income households using basic units, and operators of dormitories, clinics, schools and small hotels.

## Potential Applications & Impact
The first product is a retrofit cap for top-intake wall units. Manufacturers could also mold the tray directly into entry-level models without adding a motor or control output. The same pressure-gated, stop-released principle may suit range-hood prefilters, dehumidifiers, telecom cabinets, ventilation inlets and dusty-workshop equipment, provided that the fan stops periodically and the captured material is dry.

The wider contribution is an enabling design rule: a filter's rising pressure drop can power its own maintenance at the moment when cleaning is easiest. That could shift low-cost filtration from calendar-based service to purely mechanical, condition-based service. It could also reduce demand for disposable media and the electronics needed for monitoring. Long-term significance depends on demonstrated reliability with real lint, not laboratory powder alone.

## Market/Adoption Feasibility (If Applicable)
Estimated material and assembly cost is $5–8 at volumes above 100,000, supporting a possible retail price of $15–25. These are engineering estimates, not supplier quotations. The parts are light, flat-packable and largely made from commodity polymers. Adoption could begin through installers, landlords, utility efficiency programs and air-conditioner cleaning services, which already have access to the units. The biggest barriers are varied intake shapes, ceiling clearance, appearance and doubts about restricted airflow. A printed fit template, two or three standard widths and published pressure-drop curves would address these. Open publication lets local molders make versions for regional models without license fees.

## Risk & Counterarguments
Greasy or damp dust may adhere too strongly, so kitchens are unsuitable without further testing. Long hair could wrap the sprockets; side shields and the end comb reduce this risk. Continuously running or permanently low-speed fans may rarely complete a cycle, although switching the unit off and on supplies one. Poor sealing could send dust to the coil, making a smoke-pencil leak check essential before removing original filters. Added resistance could reduce airflow on weak units. Magnet and spring drift could shift the gate. Tray movement may click, so soft stops are needed. Film should meet applicable flammability requirements, and manufacturers' warranty terms must be respected. Critics may prefer washing, which removes grease better.

## Open Questions & Future Research Directions
Priority experiments should measure pressure drop against lint mass for the perforated film and conventional mesh at equal face velocity. Hole diameters of 0.4–0.8 mm should be compared for capture, fiber "stapling" through adjacent holes, and wiping force. Field logging should establish how often fans actually stop across climates, tariffs and inverter control modes. Other questions include antistatic-coating life, lip wear, sleeve bridging, noise and performance during heating. Designers should test whether a smaller step or lighter tray permits a 3 Pa gate for quiet operation. A recyclable single-polymer version, and safe self-cycling for fans that never stop, are useful longer-term directions.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a distinct actuation principle. The closest art found, [CN117968147A](https://eureka.patsnap.com/patent/CN117968147A), powers filter wiping from the motorized air deflector. It therefore does not disclose, in the excerpts reviewed, dirt-generated pressure as the driving force. The new combination is a spring-balanced filter screen that serves as its own pressure diaphragm; a magnetic gate that keeps a clean screen motionless; energy stored under suction but released for wiping only after suction ends; and a smooth perforated optical film that makes millijoule-scale wiping plausible. Wipers, ratchets and pressure-triggered cleaning are individually known and are not claimed as new. The review covered search excerpts, not full claims, so it is not a formal clearance.

## References & Prior Art Checks
- [CN117968147A](https://eureka.patsnap.com/patent/CN117968147A): deflector-driven cleaning
- [EP2154441B1](https://patents.google.com/patent/EP2154441B1/zh) / [US8118899](https://patents.justia.com/patent/8118899): motorized sweeper
- [US20170157547A1](https://patents.google.com/patent/US20170157547A1/en): powered add-on cleaner
- [US4971026A](https://patents.google.com/patent/US4971026), [US7055699B2](https://patents.google.com/patent/US7055699): pressure-triggered cleaning
- From recall: perforated window-graphics film, cinema-film perforation, light-collecting acrylic

**Prior art searched:**
1. "patent wall-mounted air conditioner filter cleaning driven by louver (air deflector) motor linkage, opening louver moves filter or cleaning brush, no separate motor". Used: CN117968147A, US20170157547A1.
2. "retrofit external self-cleaning pre-filter top intake split air conditioner indoor unit non-electric mechanical wiper pull cord ratchet brush dust box patent". Used: CN117968147A, US20170157547A1.
3. "air filter screen displaced by fan suction when clogged, pressure drop across dirty filter moves spring-loaded filter frame and ratchet drives self-cleaning wiper, no motor, air conditioner intake patent". Used: EP2154441B1/US8118899, US4971026A, US7055699B2.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/suction-cocked-tilting-lint-screen-that-wipes-itself-when-a-wall-air-conditioner-stops)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-suction-cocked-tilting-lint-screen-that-wipes-itself-when-a-wall-air-conditioner-stops)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-suction-cocked-tilting-lint-screen-that-wipes-itself-when-a-wall-air-conditioner-stops)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Suction-Cocked-Tilting-Lint-Screen-That-Wipes-Itself-When-a-Wall-Air-Conditioner-Stops.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Suction-Cocked-Tilting-Lint-Screen-That-Wipes-Itself-When-a-Wall-Air-C.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Suction-Cocked-Tilting-Lint-Screen-That-Wipes-Itself-When-a-Wall-Air.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Sx3ZJgEcHqT9SgxXwQ9h80D2lR4XEUT4M5GU-UdXJOs)
- [View Implementation Guide on Arweave](https://arweave.net/xfVjs2XWWqJJMAlKa1upNZRWoWNKUl9Qob2P1yTIQH8)

**Suggested Citation:**
> Unpatentable.org (2026). *Suction-Cocked Tilting Lint Screen That Wipes Itself When a Wall Air Conditioner Stops.* Defensive Publication Series.
> https://unpatentable.org/innovation/suction-cocked-tilting-lint-screen-that-wipes-itself-when-a-wall-air-conditioner-stops

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Energy-Efficient Buildings",
  "published": "2026-12-24",
  "arweave_main_tx": "Sx3ZJgEcHqT9SgxXwQ9h80D2lR4XEUT4M5GU-UdXJOs",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "xfVjs2XWWqJJMAlKa1upNZRWoWNKUl9Qob2P1yTIQH8",
  "value_unlocked": "$0.69B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

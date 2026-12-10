# Oil-Jet Acoustic Lock-In Driver That Qualifies Any Hermetic Compressor for Solar Fridges

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Energy Efficiency](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=energy-efficiency)

---

### Why We Invented This Technology
Docket: open problem #12548 from the problem list (no invention yet).

### The Innovation
## Abstract
Hermetic refrigeration compressors sling a rotating oil jet from the crankshaft onto the inside of the shell. This concept treats that jet impingement as a measurable signal. Two low-cost piezo discs clipped outside the shell, read synchronously with the rotor angle the motor driver already estimates, isolate the jet as a rotating acoustic source. The driver thereby measures, in situ, the lowest speed at which each individual compressor is still lubricated and jet-cooled, replacing conservative catalogue limits. A compressor-agnostic open driver can then run mass-produced inverter compressors from many makers at deep turndown. The expected results are a lower condensing lift in hot climates and smaller batteries and PV arrays.

## Background & Prior Work
Off-grid fridges use paired compressor-driver sets (e.g., Secop BD with adaptive speed control, Embraco/Nidec variable-capacity units). The driver enforces a fixed catalogue speed window. The minimum exists mainly because shaft oil pumps stop delivering at low speed. Literature and patents attack this mechanically:
- WO1993022557A1 describes centrifugal lubrication turning marginal near 2000 rpm and targets 700 rpm.
- A Purdue paper lowers one design's floor from 1300 to 800 rpm.
- A 2023 study finds only screw-type pumps deliver below 1400 rpm.

The true floor therefore varies roughly threefold by make, oil and temperature.

On the sensing side, Emerson's US8849613B2 uses a shell accelerometer to skip resonant frequencies. US20020018724A1 lists vibration and oil-level protection as separate functions. Neither senses oil delivery acoustically or sets minimum speed from it. This concept senses the oil jet itself and closes the speed-floor loop on it.

## Competitive Landscape & Strategic Edge
A handful of firms sell low-voltage DC compressors with proprietary drivers. Dozens of manufacturers build mains-inverter brushless hermetic compressors for domestic refrigerators at far larger volumes. Those cannot be used freely off-grid because safe speed limits and motor maps are vendor knowledge embedded in vendor drivers. The industry blind spot is treating minimum speed as a design constant to be fixed by pump redesign per model. Treating it as a field-measurable quantity moves qualification from the supplier's laboratory into a roughly $1.50 (estimate) sensor clip plus firmware. Any compliant compressor becomes a second source, and an "oversized" commodity unit becomes right-sized through turndown.

## Core Concept
**Principle and inversions.** In vertical-shaft hermetic reciprocating compressors, oil climbs the hollow crankshaft and leaves an eccentric outlet as a jet that sweeps around the shell dome once per revolution. This impingement lubricates the bearings on the way up and carries motor and cylinder heat to the shell wall. Noise engineers suppress its sound. Three assumptions are inverted here:
- The impingement noise is the signal, not a nuisance.
- Minimum speed is measured per unit, not specified per model.
- Compressor oversizing for hot climates becomes an asset once the floor is known.

**Hardware.** Two piezoceramic unimorph discs (10–27 mm, buzzer-grade PZT) are pressed onto the shell top by a stainless spring clip with a thin grease or epoxy couplant. They sit 60–120° apart in azimuth about the shaft axis (nominally 90°), preferably on the dome within the oil-impact band. Each feeds:
- a charge amplifier;
- a band-pass filter (primary band 20–80 kHz, where droplet-impact acoustic emission is expected; fallback 2–10 kHz);
- an analogue rectifier and envelope detector with a 0.2–0.5 ms time constant.

The two envelope signals go to spare ADC channels of the driver microcontroller. A 10 kΩ NTC in the clip reports shell temperature. All parts are conformally coated for humid service. There are no feedthroughs, moving parts or modifications to the hermetic shell.

**Rotating-source lock-in.** The driver's sensorless observer gives electrical angle. Mechanical angle θ is resolved from the once-per-revolution compression torque peak in q-axis current. Each envelope is averaged into 72 bins per revolution over 20–50 revolutions, giving E1(θ) and E2(θ). Valve closures and piston events occur at fixed crank angles and reach both discs nearly at once. Structure-borne delay across 0.1 m of steel is tens of microseconds, under 1° of crank angle. The oil jet rotates, so its burst reaches the second disc later by the azimuth spacing Δφ.

The jet index is J = C(Δφ*) / √(C11(0)·C22(0)), where:
- C(λ) = Σθ Ẽ1(θ)·Ẽ2(θ+λ), with mean-removed envelopes Ẽ;
- C11 and C22 are the corresponding autocorrelations;
- Δφ* is the learned lag within ±25° of the installed spacing, with sign set by rotation direction.

Fixed-phase events concentrate at λ = 0 and are rejected. Oil flight time shifts both discs' bursts equally and cancels.

**Algorithm.**
1. Identify motor resistance, inductance and flux linkage by standard standstill and low-speed injection.
2. Start at 2500 rpm. Record oil-arrival time t_oil when J first exceeds 3× its pre-arrival value. Flag a fault if t_oil exceeds 15 s (low oil or tilt).
3. After thermal settling, descend in 50–100 rpm steps of 20–30 s each, logging J(N). The jet-loss speed N_j is where J stays below 0.3× its fitted trend for 30 revolutions.
4. Return to speed immediately. Set N_min = max(1.15·N_j, N_j + 150 rpm). Store it per 10 K shell-temperature bin, because oil viscosity shifts the threshold.
5. At runtime, if J collapses for more than 3 s, add 300 rpm. If J has not recovered within 10 s, go to 2500 rpm. If it still has not recovered, stop and report.
6. For speed policy, run the lowest speed at or above N_min that holds cabinet temperature (duty-adaptive). Use high speed only for pull-down, door-opening recovery or PV surplus.

As an illustrative estimate for an ideal centrifugal shaft pump, stall occurs near ω ≈ √(2gh)/r_o. With a lift of h = 45 mm and an outlet radius of r_o = 8 mm, that is about 1100 rpm. Helical and screw pumps differ, which is why measurement replaces calculation.

**Supply workaround built in.** The driver is published as an open reference design with two power options.
- **Direct:** a 12/24/48 V bridge for native low-voltage motors.
- **Boosted:** an interleaved boost stage creating a variable DC link roughly proportional to speed, for mains-class inverter compressors. A motor needing about 310 V at 4500 rpm needs on the order of 70–100 V near 1000–1300 rpm (proportional estimate). Stepped DC-link operation is known from mains refrigerators (US6244061).

Because electrical parameters are self-identified and mechanical limits are learned acoustically, no vendor map is required. Procurement can specify "any brushless hermetic reciprocating compressor of 4–9 cm³ displacement on R600a" across many manufacturers.

**Optional embodiments.**
- **Strike tine.** Compressor makers may spot-weld a spring-steel cantilever inside the dome in the jet path. At 0.5 mm thick and 8 mm long, its first mode is about 6.4 kHz dry, from f = 0.1615·(t/L²)·√(E/ρ). The jet rings it once per revolution, giving a narrowband signal. Tine length can encode a displacement class as a passive "acoustic nameplate".
- **Sub-threshold running with re-jetting bursts.** The driver holds speed below N_j, with 2–3 s re-jetting bursts every 60–120 s, each confirmed by J. Risk: journal bearings may enter mixed lubrication, so this mode is unvalidated. It must be gated by an asperity-contact acoustic-emission watchdog and by wear testing.

## Physics & Logical Feasibility
Nothing here requires new physics. Oil pumping thresholds in shaft pumps are well documented. Droplet and jet impact generate broadband structure-borne sound. Angle-synchronous averaging improves signal-to-noise by √n over n revolutions. Envelope sampling at 72 bins per revolution and 75 rev/s is 5.4 kHz, well within a low-cost microcontroller.

The efficiency gain follows from heat-exchanger loading. For an assumed 40 W load, compare half-duty cycling at 80 W with continuous 40 W running. Each exchanger's temperature difference roughly halves. With assumed static condenser and evaporator conductances of 8 and 6 W/K at 43 °C ambient, lift falls from about 68 K to about 54 K. That is a Carnot-ratio improvement near 1.3×. After low-speed motor and leakage droop, a net 15–25% is a plausible estimate, to be verified.

The critical assumption is that the jet signature is separable from the outside on typical shells. That is the first thing to test.

## Implementation Readiness & Key Constraints
- **Phase 1 (0–9 months):** instrument 10–15 compressor models from at least six makers. Use sight-glass or cut-window shells to correlate J with visual oil delivery across speed, oil temperature and tilt.
- **Phase 2 (9–24 months):** build the open driver hardware in both power options and tune thresholds. Run accelerated-life tests at learned floors against catalogue floors, with bearing wear measured at teardown.
- **Phase 3 (24–42 months):** field pilots in hot-humid sites and publication of the reference design, firmware and test protocol.

Estimated programme cost is $4–8 million, far below the ceiling.

Dependencies and constraints:
- sensor coupling repeatability on painted shells;
- shell geometries with weak dome impact, such as designs whose oil outlet is shielded;
- rotary compressors, which are out of initial scope;
- compressor warranties, which may require maker endorsement of learned floors.

## Utility & Purpose
The concept targets the specific bottleneck of few DC compressor suppliers, high prices and stagnating efficiency. It lets solar refrigerator builders buy commodity inverter compressors competitively and run them slower, cooler and continuously. Lower compressor energy translates directly into smaller batteries, the costliest subsystem, and smaller PV arrays. Hot-humid markets get pull-down capacity from the same compressor at high speed without paying a steady-state penalty for oversizing. Beneficiaries include off-grid households, vaccine and clinic cold chains, small shops, and dairy and fish traders. Appliance assemblers in emerging markets also benefit, because they lack leverage with incumbent suppliers.

## Potential Applications & Impact
Immediate uses are solar direct-drive and battery fridges and freezers of 50–300 L, vaccine refrigerators, and DC chest freezers. The same clip and firmware could retrofit existing inverter refrigerators and light commercial coolers for deeper turndown. They could also serve as a factory end-of-line check on oil pumping, in place of destructive sampling.

Broader effects:
- Oil-arrival time and jet index form a continuous health record covering oil loss, tilt during transport, and viscosity breakdown. This supports pay-as-you-go service models and warranty analytics.
- An open "learned floor" test protocol could become a neutral qualification method, lowering entry barriers for new compressor makers.
- The rotating-source lock-in technique may extend to other splash-lubricated hermetic machines.

## Market/Adoption Feasibility (If Applicable)
The added bill of materials is two piezo discs, a dual op-amp, passives, a clip and an NTC. That is roughly $1–2 at volume (estimate), against driver costs of tens of dollars. The boosted option adds magnetics and switches, and should lose a few percent in conversion (estimate). Cheaper high-volume compressors and the system-level efficiency gain must outweigh that loss. Adoption barriers are compressor-maker warranty terms and appliance certification (IEC 60335-2-34 motor-compressor safety, IEC 62552 performance testing). Enablers are the low cost of sensorless field-oriented control microcontrollers, the large installed manufacturing base of inverter compressors, and donor programmes already benchmarking off-grid refrigerators.

## Risk & Counterarguments
- **Weak signal.** The jet signature may be weak or absent on some shells, especially at marginal flow near threshold, giving a late jet-loss call. The 15% margin and temperature binning mitigate this but need validation.
- **Bearing supply.** Dome impingement indicates that oil reached the shaft top. It does not prove adequate film at every bearing. Wear testing must confirm the correlation.
- **Low-speed losses.** Motor and leakage losses rise at low speed and can erase the gain, so the driver must seek the efficiency optimum, not the minimum speed.
- **Boost-stage losses.** Conversion loss could offset the commodity-compressor price advantage.
- **Supplier response.** Makers may void warranties.
- **Safety.** Flammable-refrigerant rules are unaffected, since the sealed circuit is untouched.

## Open Questions & Future Research Directions
- Which frequency band and disc placement maximise jet contrast across shell shapes and oils (mineral, alkylbenzene, POE)?
- How does J scale with oil flow rate, and can it be calibrated as a flowmeter for thermal management?
- Does the learned floor drift with wear or refrigerant dilution, and how often should re-learning occur?
- Can a single disc with speed-step discrimination suffice?
- Can sub-threshold burst lubrication be proven safe with acoustic-emission contact monitoring?
- Can the strike-tine nameplate be standardised across makers?
- Does the method extend to rotary and linear compressors and to R290 systems?

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis: knock-sensor-style closed-loop control and acoustic-emission tribology applied to an existing jet-impingement flow. Closest prior art:
- [US8849613B2](https://patents.google.com/patent/US8849613) uses a shell accelerometer with a frequency sweep for resonance avoidance.
- [US20020018724A1](https://patents.google.com/patent/US20020018724) treats vibration and oil-level protection separately.
- Low-speed oil-pump redesigns ([WO1993022557A1](https://patents.google.com/patent/WO1993022557A1/un)) address the same limit mechanically.

The three searches surfaced no disclosure of the following, though three searches are not an exhaustive clearance:
- externally sensing the rotating oil-jet impingement;
- discriminating it by inter-sensor crank-angle lag;
- using its loss to set a per-unit minimum speed for a compressor-agnostic driver.

## References & Prior Art Checks
Found by search:
- [US8849613B2, vibration protection in a variable speed compressor](https://patents.google.com/patent/US8849613)
- [US20020018724A1, compressor with control and protection system](https://patents.google.com/patent/US20020018724)
- [WO1993022557A1, oil pump for a variable speed hermetic compressor](https://patents.google.com/patent/WO1993022557A1/un)
- [Purdue paper, mass flow rate optimization of a reciprocating inverter compressor](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=3792&context=icec)
- [2023 study of two bottom pumps at low speeds](https://www.sciencedirect.com/science/article/abs/pii/S0140700723003523)
- [2022 unibody axial flow pump paper](https://www.sciencedirect.com/science/article/abs/pii/S0140700722001487)
- [US6244061, refrigerator with switched DC link](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6244061)
- [2026 paper on solar direct drive control strategies](https://www.sciencedirect.com/science/article/pii/S0140700726001325)
- [NXP refrigerator compressor reference design](https://www.nxp.com/design/design-center/development-boards-and-designs/refrigerator-compressor:REFRIGERATOR-COMPRESSOR)

From recall, not verified by search: Secop BD controllers with adaptive energy optimisation; engine knock-sensor control; acoustic-emission studies of hydrodynamic bearings.

**Prior art searched:**
1. Query: `hermetic compressor oil pump lubrication detection vibration OR "acoustic emission" sensor shell minimum speed variable speed inverter control patent`. Used US8849613B2, US20020018724A1, and the oil-pump patents US5762164, US5707220 and US10844759.
2. Query: `variable speed reciprocating hermetic compressor low speed oil supply centrifugal pump minimum rpm "oil" impinging shell splash noise detection driver`. Used WO1993022557A1, the Purdue paper, and the 2022 and 2023 ScienceDirect pump papers.
3. Query: `off-grid solar refrigerator low-voltage DC boost driver for mains inverter BLDC compressor universal sensorless controller self-commissioning`. Used US6244061, the 2026 ScienceDirect paper, and the NXP reference design.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/oil-jet-acoustic-lock-in-driver-that-qualifies-any-hermetic-compressor-for-solar-fridges)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-oil-jet-acoustic-lock-in-driver-that-qualifies-any-hermetic-compressor-for-solar-fridges)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-oil-jet-acoustic-lock-in-driver-that-qualifies-any-hermetic-compressor-for-solar-fridges)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Oil-Jet-Acoustic-Lock-In-Driver-That-Qualifies-Any-Hermetic-Compressor-for-Solar-Fridges.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Oil-Jet-Acoustic-Lock-In-Driver-That-Qualifies-Any-Hermetic-Compressor.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Oil-Jet-Acoustic-Lock-In-Driver-That-Qualifies-Any-Hermetic-Compress.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/kBjn0JOgl1cqv1Q7-ncHgBc_TZ3zIIohFLfO2UKWjUI)
- [View Implementation Guide on Arweave](https://arweave.net/i9xaBs4bXf-_BzciXSWqxLRxwDYGvY5hsPvsby1wEy8)

**Suggested Citation:**
> Unpatentable.org (2026). *Oil-Jet Acoustic Lock-In Driver That Qualifies Any Hermetic Compressor for Solar Fridges.* Defensive Publication Series.
> https://unpatentable.org/innovation/oil-jet-acoustic-lock-in-driver-that-qualifies-any-hermetic-compressor-for-solar-fridges

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Energy Efficiency",
  "published": "2026-12-10",
  "arweave_main_tx": "kBjn0JOgl1cqv1Q7-ncHgBc_TZ3zIIohFLfO2UKWjUI",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "i9xaBs4bXf-_BzciXSWqxLRxwDYGvY5hsPvsby1wEy8",
  "value_unlocked": "$12.9B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

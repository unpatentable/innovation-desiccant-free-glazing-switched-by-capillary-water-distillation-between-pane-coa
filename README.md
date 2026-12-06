# Desiccant-Free Glazing Switched by Capillary Water Distillation Between Pane Coatings

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Responsive Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=responsive-materials)

---

### Why We Invented This Technology
Electrochromic and other switchable glazing that blocks solar heat on demand sells for about $50-150 per sq ft, against $15-30 for conventional high-performance windows. That 3-5x premium persists in a consolidated field where a few firms (View, Saint-Gobain's SageGlass, Gentex) hold the dense, overlapping patent families on device stacks, deposition processes and control logic; the search confirmed the price gap but not the patent counts. The people who pay are the several hundred million living in overheating homes, schools and clinics in hot regions, including low-income renters and elderly people who cannot afford air-conditioning bills. Heat already contributes to several hundred thousand deaths a year, and cooling is the fastest-growing electricity load in buildings. If nothing changes, heat-rejecting dynamic glass stays a luxury office feature for another decade or more, while households pay for it in electricity, heat illness and lost sleep and productivity.

### The Innovation
## Abstract
A sealed double-glazing unit is deliberately charged with about 20 g/m² of water instead of desiccant. A water-index-matched macroporous scattering layer sits on the outdoor lite and a transparent mesoporous reservoir on the indoor lite. The temperature difference between the panes distils this fixed inventory across the gap. When the outdoor lite is warmer, its layer dries and diffusely reflects sunlight. When it is colder by a margin set by the reservoir pore radius (δ ≈ 17 K·nm / r), the layer fills and turns clear. Switching therefore follows the direction of envelope heat flow, not absolute glass temperature. It needs no power, electrodes, vacuum deposition or fluoropolymers, only two wet-coated lites and standard insulating-glass assembly.

## Background & Prior Work
Passive thermochromic glazing (VO2 films, ligand-exchange interlayers, PNIPAm or hydroxypropyl-cellulose hydrogels) switches at a fixed temperature of the active layer itself. That temperature tracks sun-heated glass rather than building heating or cooling need. Many of these systems absorb rather than reflect, and hydrogels need millimetre-thick sealed liquid layers. Mandal et al. (Joule 2019) showed that porous polymer coatings turn from solar-reflective to transparent when wetted, but with pumped isopropanol.

The closest art found is Li et al. (Advanced Science 2025). They place a nanoporous PTFE/PVA membrane inside double glazing and clear it by water-vapour uptake as the gap humidity is modulated, reporting 54.4% solar modulation. The search excerpts did not show how that humidity is changed, and I did not verify the hardware. The wet-clearing porous layer in a glazing gap is therefore not claimed as new. What is new here is the closed two-coating distillation architecture, which removes any humidity source or control, and its pore-radius setpoint law.

## Competitive Landscape & Strategic Edge
Electrochromic suppliers (View, SageGlass, Halio) depend on sputtered multilayers, transparent conductors and wiring. Thermochromic laminates (Suntuitive) use proprietary interlayers. Academic hydrogel and VO2 work is still optimising transition temperature and luminous transmittance.

Three blind spots are shared. First, the industry treats water inside an insulating glass unit purely as a failure mode, so nobody uses the cavity as a working-fluid loop. Second, the active layer is assumed to be its own sensor, which fixes the trigger to glass temperature. Third, the best wet-clearing scaffolds are fluoropolymers. This design uses the two panes as a differential thermometer, sets the trigger with a coating pore size, and uses silica and alumina coatings that any glass coater can apply.

## Core Concept
**Architecture.** The unit has two 3–4 mm float-glass lites, a 10–16 mm air or argon gap and a conventional PIB-plus-secondary edge seal. The spacer is hydrophobic and contains no desiccant.
- **Layer A (surface 2, gap face of the outdoor lite):** a 25–40 µm hydrophilic macroporous scaffold. Its solid-phase refractive index is 1.333 ± 0.01, its pores are 0.2–1 µm and its open porosity is 50–65%.
- **Layer B (surface 3, gap face of the indoor lite):** a 30–50 µm transparent mesoporous coating with pore radius r_B of 3–8 nm and porosity of 50–60%.
- **Water inventory:** a fixed W of about 18–25 g/m². No liquid path connects A and B, so water moves only as vapour.

When dry, A has an index contrast of about 0.2–0.33 against air and scatters sunlight back out through the outdoor lite. When water-filled, the contrast is at most 0.01 and A is clear. B's pores are far below the wavelength of light, so it is clear whether full or empty.

**Setpoint thermodynamics.** Each coating presents a vapour pressure p_i = a_i·p_sat(T_i). For A's macropores a_A ≈ 1; the Kelvin factor is about 0.995 at 200 nm radius. For B the Kelvin equation gives:
- a_B ≈ exp(−2γV_m/(r_B·R·T)) ≈ exp(−1.08 nm/r_B) on emptying (hemispherical meniscus);
- a_B ≈ exp(−0.54 nm/r_B) on filling (cylindrical meniscus).

With d ln p_sat/dT = L/(RT²) ≈ 0.062 K⁻¹ at 293 K, water leaves B for A when T_A < T_B − δ_c, where δ_c ≈ 17.4 K·nm / r_B. This is the clearing condition. Water returns to B when T_A > T_B − δ_w, where δ_w ≈ 8.7 K·nm / r_B. This is the whitening condition. Between the two the state is bistable, which prevents chatter.

For r_B = 4 nm, δ_c ≈ 4.3 K and δ_w ≈ 2.2 K. In uncoated air-filled double glazing the gap carries roughly half the indoor–outdoor temperature drop. This is an estimate from standard resistances of 0.13, 0.17 and 0.04 m²K/W. For a 22 °C room the unit therefore clears below about 13 °C outdoors and whitens above about 18 °C. The pore radius thus sets the trigger to the building's heating balance point. Real disordered pore networks will deviate from these ideal branches, so δ must be calibrated per coating recipe.

**Layer A scaffold (PFAS-free primary embodiment).** The scaffold is built from dense-shell hollow silica nanospheres:
- outer diameter 50–80 nm;
- shell thickness about 0.35 × outer radius, giving a void fraction f of 0.27 ± 0.02;
- calcined at 600 °C or above to close shell microporosity.

The Maxwell-Garnett relation for an air core in a silica shell (n = 1.458) gives an effective index of 1.333 at f ≈ 0.27. The nanospheres are co-deposited by slot-die or spray with 300–600 nm sacrificial polymer latex and 5–10 wt% silica sol binder. A 450–550 °C burn-out leaves the macropores. This can be combined with glass tempering.

The index is trimmed by a blend-to-match step. Two nanosphere batches of higher and lower f, or added solid silica nanoparticles, are mixed until a 1 wt% dispersion in water at 15–20 °C shows minimum turbidity. Alternative scaffolds are:
- cryolite, Na3AlF6 (n ≈ 1.338, classically near-invisible in water, but about 0.4 g/L soluble);
- MgF2 (n ≈ 1.38, hazier);
- hydrophilised PTFE, as in Li et al.

**Layer B and inventory metering.** B is a boehmite or silica nanoparticle coating with 5–15 wt% PVA binder, the same class as transparent microporous inkjet-receptive coatings. Its open pore volume V_B is sized to 1.00–1.10 times the total open pore volume of A. For example, 40 µm at 55% porosity gives 22 g/m², against about 20 g/m² for a 30 µm layer A including its interstitial pores.

The inventory meters itself. Only the B lite is conditioned at 90–95% relative humidity and about 23 °C until its mesopores are full. The A lite is kept dry and the unit is then sealed. W therefore equals V_B, with no dosing equipment.

The sizing logic is borrowed from metabolic engineering. Water is treated as a conserved shared pool that is split between competing sinks ranked by affinity. B's mesopores have the highest affinity, A's interstitial pores come next and A's macropores last, with the Kelvin activity playing the role of an enzyme's Km. The flux direction is set by a thermodynamic driving force. The source is capacity-limited, so the sink cannot overflow into bulk condensate, frost or drainage. This is the analogue of preventing overflow metabolism. The flux balance is w_A + w_B + w_gas = W, with w_gas below 0.3 g/m².

**Kinetics and optical targets.** The diffusive flux is J = D·M·Δp/(R·T·L). The figures below are Fick's-law estimates for a 12 mm gap.
- **Summer whitening** (A at 38 °C, B at 28 °C): Δp ≈ 3 kPa gives J ≈ 0.17 kg/m²h. Moving 20 g/m² takes roughly 10–20 minutes, limited by the 49 kJ/m² of latent heat.
- **Winter clearing** (A at 8 °C, B at 16 °C): Δp ≈ 0.3 kPa gives about 16 g/m²h, so clearing takes 1–2 hours.

The targets to be measured are:
- clear-state haze below 5%;
- clear-state unit visible transmittance of at least 0.70;
- dry-state solar transmittance of 0.25–0.45, mostly diffuse.

The last figure is an estimate by analogy with Mandal et al. and Li et al., not a result.

**Optional embodiments.**
- **Setpoint trim:** a non-volatile, chloride-free compatible solute such as glycine betaine (1–5 mol/kg) in B lowers a_B further, at the cost of a more graded transition.
- **Partial view:** A is printed as stripes or dots at 60–80% coverage, or only in the daylight zone, to preserve view when white.
- **Retrofit:** a two-lite cassette is fixed to existing single glazing with A facing outdoors.
- **Freeze-tolerant version** for sub-zero surface-2 temperatures. This is not the primary embodiment, because the 9% expansion of ice may damage the scaffold.

## Physics & Logical Feasibility
Mass is conserved in a closed cavity, and water moves toward the lower chemical potential, a·p_sat(T). A warmer outdoor lite always dries A and a sufficiently colder one always fills it, so the direction of switching is thermodynamically fixed. Each switch moves about 49 kJ/m² of latent heat once. There is no liquid return path, so no continuous heat-pipe leak forms. Pore capillary pressure (2γ/r ≈ 0.5 MPa at 300 nm) far exceeds the hydrostatic head (about 10 kPa per metre), so filled pores do not drain.

Critical assumptions:
- hollow-sphere shells stay watertight;
- the index match holds within ±0.01;
- A extends to the spacer, so no bare cold spot attracts condensate;
- any low-e coating sits on surface 4, because A and B would mask its emissivity inside the gap. The unit otherwise performs thermally as ordinary double glazing, with U of about 2.7–2.8 W/m²K.

## Implementation Readiness & Key Constraints
- **Months 0–9:** synthesise and blend-match hollow silica. Coat 10 × 10 cm lites. Measure haze, solar reflectance and sorption isotherms.
- **Months 9–18:** build 30 × 30 cm sealed units. Verify δ_c and δ_w against r_B in a two-chamber hot box. Run 1,000 switching cycles.
- **Months 18–36:** build 1 m² units on a standard insulating-glass line with desiccant filling disabled. Run ASTM E2190-type durability tests and field mock-ups in hot climates.

All unit operations (sol-gel and particle coating, tempering, dual-seal assembly) exist industrially. A pilot programme is estimated at $5–15 million, far below the cost ceiling.

Key dependencies:
- hollow-silica cost at 15–20 g/m²;
- a crack-free 40 µm mesoporous coating;
- edge-seal water drift over 15–20 years, which is driven by the difference between ambient and internal vapour pressure and can be a loss or a gain;
- uniformity on tall units.

## Utility & Purpose
The unit rejects solar heat by diffuse reflection whenever heat is flowing into the building and admits it in heating conditions. It needs no electricity, controls or user action. It also supplies glare-free diffuse daylight in the hot state. Immediate beneficiaries are heat-exposed homes, schools and clinics in hot and mixed climates, including buildings without air conditioning. A 10–20% cooling saving is the problem statement's target and is plausible only if the measured solar modulation reaches the estimated range. Glass fabricators gain a product they can make on existing insulating-glass lines with no vacuum coaters and no licence fees.

## Potential Applications & Impact
Applications include:
- windows, skylights, clerestories and atria;
- polycarbonate or glass greenhouse and livestock-shelter glazing;
- bus shelters and transport cabins;
- translucent façade panels;
- retrofit secondary glazing in social housing.

The same two-coating distillation cell could switch other properties. With an infrared-transparent polymer scaffold it could modulate emissivity for roofs. It could also act as a zero-power visual indicator of heat-flow direction in insulation diagnostics.

The wider effect is a design pattern for responsive materials, the affinity-ranked, capacity-limited shared pool. The stimulus is sensed as a difference between two surfaces and the setpoint is written in pore geometry, not chemistry. Open publication of the setpoint law, the self-metering step and the hollow-silica index-matching recipe is intended to keep this pattern available to regional glass coaters.

## Market/Adoption Feasibility (If Applicable)
The added materials are roughly 15–20 g/m² of hollow silica and 30–40 g/m² of boehmite and binder. The estimated incremental cost at volume is $3–10/m², to be validated. Hollow silica pricing is the main uncertainty. Omitting the desiccant offsets a little of this. The finished units should therefore price near ordinary double glazing ($15–30 per square foot), not electrochromic ($50–150).

Barriers:
- certification schemes assume a dry cavity, so frost-point and fogging tests need a new protocol;
- installers must respect orientation, with A outdoors;
- customers may resist a white, viewless hot state, which patterned coverage mitigates.

Adoption is enabled by the existing global base of float, tempering and insulating-glass lines and of wet coaters.

## Risk & Counterarguments
- **Wrong trigger for overheating.** Switching follows envelope heat-flow direction, not room overheating. A sun-overheated room on a cool day would stay clear. Choosing a larger r_B moves the trigger toward warmer outdoor conditions.
- **Clear-state haze.** Imperfect index match or leaking nanosphere shells raise haze.
- **Scaffold ageing.** Silica is slightly soluble (about 0.1 g/L), so pores could coarsen over thousands of cycles.
- **Freezing** may damage layer A.
- **Seal drift** changes W over time.
- **Biological growth** on the PVA binder is possible, although the cavity is sealed and nutrient-poor.
- **Wind or thermal bowing** could let the coatings touch in very thin gaps.
- **No view when white.**
- **Regulation.** Fluoride scaffolds would raise toxicity questions, so silica is the primary choice. Building-code acceptance of an intentionally humid cavity is untested.

## Open Questions & Future Research Directions
- What solar reflectance does a 30 µm hollow-silica scaffold actually reach, and what thickness optimises modulation against switching time?
- How closely do real boehmite sorption branches follow the 17.4/r_B and 8.7/r_B laws?
- What are the long-term shell watertightness and scaffold ripening rates?
- How do tall units behave under gap convection and vertical temperature gradients?
- Which edge-seal designs hold W within ±10% for 20 years?
- Can a freeze-tolerant elastic scaffold be made?
- Can thin sub-millimetre-gap laminates work as true retrofit films, where the pane temperature difference is only about 1 K?
- Can a third affinity tier add an absolute-temperature override?
- Are bacterial nanocellulose reservoirs and bio-derived osmolyte trims practical?

## Novelty Threshold Justification
**Medium Novelty.** The closest art is [Li et al., Advanced Science 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12412564/), a nanoporous PTFE/PVA membrane in double glazing cleared by water uptake under modulated gap humidity. Next is [Mandal et al., Joule 2019](https://www.cell.com/joule/fulltext/S2542-4351(19)30476-3), with pumped-liquid wetting. The wet-clearing porous layer is therefore conceded, and the concept was narrowed to what the searches did not surface:
- a closed, desiccant-free cavity with a fixed inventory and a transparent mesoporous counter-reservoir on the opposite pane, so the pane temperature difference alone drives switching;
- the Kelvin-radius setpoint and hysteresis law matched to the building balance point;
- self-metering of the inventory by humidity conditioning;
- a fluorine-free water-index-matched hollow-silica scaffold.

Whether Li et al. include any passive actuation was not verified.

## References & Prior Art Checks
- Mandal et al., "Porous Polymers with Switchable Optical Transmittance for Optical and Thermal Regulation," Joule 3, 3088 (2019): https://www.cell.com/joule/fulltext/S2542-4351(19)30476-3
- Li et al., "Humidity-Controlled Smart Window with Synchronous Solar and Thermal Radiation Regulation," Advanced Science (2025): https://pmc.ncbi.nlm.nih.gov/articles/PMC12412564/
- Boudan et al., "Smart windows passively driven by greenhouse effect": https://arxiv.org/abs/2210.06935
- Photothermotropic hydrogel glazing, Scientific Reports: https://www.nature.com/articles/srep07646
- InterNACHI, condensation in double-paned windows: https://www.nachi.org/condensation-double-paned-windows.htm
- From recall: the Kelvin equation; thermochromic hydrogel windows (Zhou et al., Joule 2020; Li et al., Joule 2019).

**Prior art searched:**
1. "smart window sealed double glazing porous coating transparent when wet water vapor evaporation condensation between panes temperature difference passive switching". Used: Li et al. 2025 (PMC12412564), arXiv 2210.06935, srep07646 and InterNACHI.
2. "porous polymer coating switchable optical transmittance wetting liquid index matching solar heat regulation Mandal Joule 2019 vapor condensation passive variant". Used: the Joule paper and the [Nanophotonics review](https://www.degruyterbrill.com/document/doi/10.1515/nanoph-2023-0627/html?lang=en). No passive vapour variant was found.
3. "\"Humidity-Controlled Smart Window with Synchronous Solar and Thermal Radiation Regulation\" PTFE PVA membrane double glazing how humidity is switched humidifier dry air passive self-adaptive". Used: the [Wiley](https://advanced.onlinelibrary.wiley.com/doi/10.1002/advs.202506980) and PMC records. The actuation method was not shown in the excerpts.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/desiccant-free-glazing-switched-by-capillary-water-distillation-between-pane-coatings)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-desiccant-free-glazing-switched-by-capillary-water-distillation-between-pane-coatings)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-desiccant-free-glazing-switched-by-capillary-water-distillation-between-pane-coatings)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Desiccant-Free-Glazing-Switched-by-Capillary-Water-Distillation-Between-Pane-Coatings.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Desiccant-Free-Glazing-Switched-by-Capillary-Water-Distillation-Betwee.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Desiccant-Free-Glazing-Switched-by-Capillary-Water-Distillation-Betw.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/WGil1Io4fUwbufSfls7b-zCofl_i9uFtdoPuuRMV-Zg)
- [View Implementation Guide on Arweave](https://arweave.net/471PNK6uGTJLcWnfFimWBzt62wwUb-OYVWLobNxHOzk)

**Suggested Citation:**
> Unpatentable.org (2026). *Desiccant-Free Glazing Switched by Capillary Water Distillation Between Pane Coatings.* Defensive Publication Series.
> https://unpatentable.org/innovation/desiccant-free-glazing-switched-by-capillary-water-distillation-between-pane-coatings

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Responsive Materials",
  "published": "2026-12-06",
  "arweave_main_tx": "WGil1Io4fUwbufSfls7b-zCofl_i9uFtdoPuuRMV-Zg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "471PNK6uGTJLcWnfFimWBzt62wwUb-OYVWLobNxHOzk",
  "value_unlocked": "$30B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

# Sustainability Review

Use in Stage 4 when the report makes environmental, social or economic sustainability claims, or the guideline requires a sustainability section. Severities are starting points; the definitions in SKILL.md govern.

If neither applies, record "not applicable". Do not invent a sustainability angle for the project.

## 1. Classify every claim

| Class | Definition | Evidence required | Suitable wording |
|---|---|---|---|
| **MEASURED** | Observed in this project | Method, instrument, period, baseline, data | "was measured", "decreased from … to …" |
| **ESTIMATED** | Calculated from inputs and assumptions | Formula, input values, sources, assumptions | "is estimated at … assuming …" |
| **EXPECTED** | Predicted effect of using this system | Reasoned link from feature to effect; ideally a similar study | "is expected to", "could reduce" |
| **THEORETICAL** | General environmental benefit of the concept, not tied to this system | Citation for the general principle | "in principle", "research suggests" |

Classify by the evidence present, not by the verb the author used. A calculation from assumed user numbers is ESTIMATED even if the report calls it a result. If there is no evidence at all, use the weakest class that fits and mark the finding UNSUPPORTED.

**Never move a claim to a stronger class**, in the review, in suggested wording, or in a correction. Moving from EXPECTED to MEASURED requires new data from the author.

Record all claims:

| Claim (quoted) | Location | Class as written | Class supported by evidence | Finding |
|---|---|---|---|---|

A gap between the two class columns is a finding. An expected or estimated benefit presented as measured is MAJOR, or CRITICAL when it is a main result of the project.

## 2. Testing measured and estimated claims

- **Baseline:** reduced compared with what, over which period?
- **Boundary:** does it count devices, network, servers, manufacture? Savings that ignore the system's own footprint are incomplete.
- **Units:** power (W) is not energy (kWh); energy is not emissions. Emissions equal energy multiplied by the grid's carbon intensity, which depends on place and year and needs a source.
- **Arithmetic:** recalculate. Check multiplication by users, days and years.
- **Adoption:** scaling from 20 test users to a whole campus is an assumption, and must be stated as one.
- **Attribution:** would the saving have happened without this system?
- **Substitution:** "each item shared avoids one new purchase" is rarely one to one. Ask for a source or a range.
- **Rebound:** could easier access increase consumption, deliveries or travel?
- **Precision:** "saves 1,243.7 kg CO2e" from rough assumptions is false precision. Suggest rounding or a range.

Named methods should be used as intended: life cycle assessment (ISO 14040 and 14044), GHG Protocol, and Software Carbon Intensity (ISO/IEC 21031). Do not require a full assessment from a student project; a clear estimate with stated assumptions is enough.

## 3. Software and hardware footprint

- "Cloud hosting is green" needs the provider's published data and the relevant region.
- "Paperless" claims should count what was really replaced.
- Efficiency claims (caching, image compression, sleep modes) need before and after values, or EXPECTED wording.
- IoT projects consider batteries, device lifetime and electronic waste.
- AI projects consider training and inference, or state that they were not assessed.

## 4. Social and economic claims

- Accessibility, inclusion and affordability claims need the same classification.
- Economic sustainability covers who maintains and pays for the system after the project ends. Check against the cost section.
- Statements about user behaviour need user evidence.

## 5. Sustainable Development Goals

- Each cited SDG has a concrete link: feature → effect → goal, and preferably a numbered target rather than only the goal.
- Listing many goals without explanation is weaker than explaining one or two. Suggest removing unsupported ones (AUTHOR DECISION).
- "Contributes to SDG 12" is a relation, not a measured impact.
- Goal numbers and titles match the official United Nations list.

## 6. Rewording examples

| Original | Class as written → supported | Suggested wording |
|---|---|---|
| "Our application reduced campus waste by 30%." (no measurement described) | MEASURED → EXPECTED | "The application is expected to help reduce campus waste. Its effect was not measured in this study." |
| "The system saves 500 kg CO2 per year." (calculation from assumed users) | MEASURED → ESTIMATED | "Assuming `[AUTHOR: users, rate and emission factor with source]`, the annual saving is estimated at about 500 kg CO2e." |
| "Sharing platforms protect the environment." | THEORETICAL, no source | "Sharing can extend product life `[AUTHOR: citation]`; the size of this effect for the present system is unknown." |

Suggest how the author could measure the effect in future work. This is a RECOMMENDATION, never a substitute for a missing result.

# Part 1 — The Five-Layer Dependency Chain

Projection Authority sits at the output end of a five-layer dependency chain. Each layer produces inputs that the next layer consumes. The order is strict — layers are evaluated in sequence, and no layer may read from a layer below it in the chain. The pipeline that runs inside the Projection Authority is fed entirely by Layer 4 engine output.

## Layer 1 — Knowledge / Scientific Context: Foundational Ecological Data

The Knowledge Layer holds the foundational ecological data that gives the simulation scientific grounding. This data is the enrichment layer managed through the admin interface. Where ecological data is incomplete or unavailable for a species or biome entry, an admin-controlled toggle enables the AI gateway to interpolate missing parameters. Admins control which records permit interpolation.

| Field | Description |
|---|---|
| gestation_periods | Species-specific reproductive timing parameters |
| survival_ranges | Age-class and condition-dependent survival rates |
| diet_relationships | Predator-prey and producer-consumer linkages driving interactions |
| seasonal_behaviours | Activity, reproduction, and metabolic seasonality profiles per species |
| thermal_tolerances | Temperature fitness envelopes used in bell-curve fitness calculations |

## Layer 2 — Ecological Rules / Abiotic Constraints: World-State Evaluation Logic

The Rules and Constraints layer evaluates ecological rules and abiotic constraints against the current world state. Ecological rules express species-level dependencies: conditions such as "arctic fox requires lemming population above threshold X" are tested here before any engine tick runs. Rules encode the conditional viability logic that the Knowledge Layer's raw data cannot express on its own.

Abiotic constraints are also evaluated at this layer, applied as filters and modifiers: a species outside its thermal range incurs a fitness penalty that flows into the engine tick.

| Field | Description |
|---|---|
| population_rules | IF/THEN rules for population thresholds of other species in the world state |
| abiotic_constraints | Temperature, precipitation, and humidity fitness curves are evaluated |
| viability_flags | Boolean flags set by rule evaluation |


## Layer 3 — User Scenario / Frontend Input: The Scenario the Simulation Runs Against

User Configuration captures everything the user has set in the frontend: temperature, humidity, and precipitation slider positions; season selection; and species additions. Together these form the environmental conditions against which the simulation engines run. Season selection activates the appropriate seasonal behaviour profiles from the Knowledge Layer. Species additions introduce new population entries into the world state.

| Field | Description |
|---|---|
| temperature_slider | Sets ambient temperature; feeds directly into thermal fitness bell curves |
| humidity_slider | Sets moisture; modifies primary productivity and species records |
| precipitation_slider | Sets rainfall/snowfall inputs; feeds nutrient and moisture calculations |
| season_selection | Activates seasonal behaviour profiles and modifies day-length |
| species_additions | Adds species to the world state; each addition inherits Knowledge Layer parameters and is evaluated against rules before the first tick |

## Layer 4 — Ecological Drivers: Ten Drivers, Tick-by-Tick Population Deltas

The Simulation Engines are the computational core of the system. Ten ecological drivers run on every simulation tick, each responsible for a distinct category of population influence. Engines produce population deltas per tick, meaning that population trajectories emerge from the accumulated effect of each driver across time. Every delta from every driver is preserved in the tick output, allowing the Projection Authority's collation pipeline to attribute trend signals to specific ecological mechanisms.

| Field | Description |
|---|---|
| temperature_fitness | Bell-curve fitness calculation against species thermal tolerance range; output is a fitness multiplier applied to the tick delta |
| precipitation_fitness | Bell-curve fitness calculation modifies reproductive and survival rates |
| primary_productivity | Nutrient, moisture, and light inputs drive primary producer output |
| seasonal_cycling | Activates and deactivates seasonal behaviour profiles; modulates reproductive windows, migration, and metabolic states |
| food_web_interactions | Predator-prey functional responses (Type I, II, III) compute consumption rates and population effects across trophic links |
| carrying_capacity | Resource-based ceiling calculations prevent populations from exceeding habitat support; declining resources shrink the ceiling |
| stress_inertia | Accumulated stress from prior ticks carries forward; recovery from stress is governed by resilience parameters from the Knowledge Layer |
| reproductive_timing | Gestation parameters gate reproductive output to seasonal windows |
| dispersal_connectivity | Immigration and emigration rates modify local population size based on regional connectivity parameters |
| mortality_pressures | Background mortality, predation pressure, and mortality rates |

## Layer 5 — Single Source of Truth / Output Collation: Collation Pipeline and UI Authority
The Projection Authority takes the engine output from Layer 4 and runs it through a six-step collation pipeline to produce final status, trend, and forecast data. It is the single source of truth for all population and ecosystem state across the application. Its role is to transform a set of tick-by-tick deltas into stable, explainable indicators that the UI can read.

# Part 2 — The Ten Ecological Drivers

Each of the ten simulation engine drivers runs every tick. Their combined outputs are passed in full to the Projection Authority collation pipeline.

---

### Driver 1 — temperature_fitness
Bell-curve scoring against each species' thermal survival range.

| Field | Description |
|---|---|
| Model | Gaussian bell curve on the species' optimal temperature |
| Output | Fitness multiplier (0–1) applied to the population delta for that tick |
| Behaviour | Populations decline continuously when outside their range |

---

### Driver 2 — precipitation_fitness
Bell-curve scoring against species moisture and humidity.

| Field | Description |
|---|---|
| Model | Bell-curve approach as temperature fitness |
| Output | Fitness multiplier (0–1) modifies reproductive and survival rates |
| Behaviour | Biome-specific rules apply to rainfall and fitness |

---

### Driver 3 — primary_productivity
Growth as a function of soil nutrients, moisture, and light.

| Field | Description |
|---|---|
| Inputs | Soil nitrogen, moisture (from rainfall), and light availability |
| Output | Producer biomass delta per tick; sets the energy base that all consumers in the Food Web depend on |
| Behaviour | Productivity scales non-linearly with inputs; nutrient or moisture limitation caps the output independently of the other inputs |
| Downstream effect | Carrying capacity ceilings for herbivores and primary consumers are recalculated each tick from productivity output |

---

### Driver 4 — seasonal_cycling
Applies Spring → Summer → Autumn → Winter transitions.

| Field | Description |
|---|---|
| Modulates | Developmental timings based on metabolism |
| Winter behaviour | Winter dormancy is modelled seasonally; species with winter dormancy profiles do not receive stress penalties for low winter activity |
| Season profiles | Each species carries seasonal behaviour profiles from the Knowledge Layer; the active profile is determined by the season selection |
| Output | Season-adjusted modifiers applied to productivity deltas |

---

### Driver 5 — food_web_predation
Two functional response models governing predator-prey dynamics.

| Field | Description |
|---|---|
| Type II — specialists | Saturating intake on a single primary prey species; consumption rate rises quickly at low prey density and plateaus at high density |
| Type III — generalists | Prey switching based on relative prey abundance; consumption of a given prey species increases slowly at low density, then accelerates |
| Output | Per-species signed deltas for predator gain and prey loss; drives predator-prey oscillations across ticks |
| Food Web source | Trophic links and diet relationships from the Knowledge Layer; new species additions register their trophic links before the first tick fires |

---

### Driver 6 — carrying_capacity
Density-dependent ceiling prevents runaway exponential growth.

| Field | Description |
|---|---|
| Mechanism | Logistic growth ceiling: as population approaches the resource-defined maximum, the growth rate is progressively suppressed |
| Dynamic ceiling | The capacity ceiling recalculates each tick from primary productivity output and available habitat, so resource depletion shrinks the ceiling |
| Output | Growth suppression modifier that reduces the tick delta as populations near their ceiling; populations above ceiling incur a negative delta |
| Interaction | Competition driver (Driver 9) modifies effective carrying capacity when multiple species share the same niche |

---

### Driver 7 — stress_inertia
Applies weight to the previous state, mimicking ecological lag.

| Field | Description |
|---|---|
| Weighting | 60% of the population delta for each tick is inherited from the prior tick's state; 40% reflects the current tick's fresh inputs |
| Behaviour | Prevents populations from fluctuating between ticks; stressed ecosystems take time to recover or collapse |
| Recovery | Recovery from stress is governed by resilience parameters from the Knowledge Layer; resilient species return to baseline faster |
| Output | Smoothed population delta that carries forward accumulated stress or momentum from prior ticks |

---

### Driver 8 — disease_pressure
Models pathogen outbreaks with network transmission.

| Field | Description |
|---|---|
| Outbreak model | Pathogen events reduce population health scores; the severity and duration of an outbreak are parameterised in the Knowledge Layer |
| Vector amplification | Species flagged as disease vectors amplify transmission to connected species in the Food Web; transmission follows trophic links |
| Output | Per-species health reduction modifier and population mortality delta for the duration of an active outbreak |
| Recovery | Post-outbreak recovery rate scales with species resilience and whether the outbreak has cleared or remains active |

---

### Driver 9 — competition
Mutual suppression between species sharing the same niche.

| Field | Description |
|---|---|
| Mechanism | Species occupying the same functional niche and drawing on the same resource pool exert competitive pressure on one another |
| Effect | Adding a second grazer reduces the first grazer's effective carrying capacity; the suppression is proportional to niche overlap |
| Output | Negative delta applied to each competing species, scaled by the degree of resource overlap and the competitor's population size |
| Niche source | Trophic niche assignments from the Knowledge Layer determine which species are in competition |

---

### Driver 10 — disturbance_recovery
Periodic events followed by recovery curves.

| Field | Description |
|---|---|
| Event types | Fire, flood, and drought are the primary modelled disturbance types; each has distinct severity, duration, and species-sensitivity |
| Acute effect | Disturbance events apply a one-time or short-duration population drop proportional to event severity and species vulnerability |
| Recovery curve | Following a disturbance, population recovery follows a curve whose steepness depends on ecosystem health at the event |
| Output | Signed population delta for the disturbance tick and a recovery trajectory modifier applied across subsequent ticks until the species returns to pre-disturbance baseline or a new equilibrium |


# Part 3 — The Six-Step Collation Pipeline

After each simulation tick, the Projection Authority executes a six-step collation pipeline over the engine output. The pipeline transforms raw tick deltas into the status, trend, and forecast signals that the UI reads. Steps are executed in sequence.

| Step | Name | Description |
|---|---|---|
| 1 | Abiotic Fit | Evaluate the current abiotic conditions against each species' fitness records from the Knowledge Layer. Produces a per-species abiotic fitness score (0–1) representing how well the current environment matches that species' tolerance range. |
| 2 | Support | Assess whether the Food Web provides sufficient resource support for each species at its current population. Uses the productivity output and carrying capacity ceiling from Layer 4 to determine whether each species is operating within its sustainable range. |
| 3 | Interactions | Process the Food Web interaction outputs from the functional response engines. Maps predation pressure, competition, and mutualism effects onto each species in the world state. Interaction effects are signed (positive or negative) and magnitude-weighted by the strength of the trophic link as defined in the Knowledge Layer. |
| 4 | Lagged Effects | Apply stress inertia and delayed consequence signals. Population changes from prior ticks that have not yet fully propagated are resolved here such as reproductive lag, recovery trajectories, and compound stress accumulation. This step prevents the UI from reading a false-stable signal after a damaging tick that has not yet fully worked through the system. |
| 5 | Trends | Compute trend direction and magnitude for each species and for aggregate ecosystem indicators. Trend calculation uses a rolling window over recent ticks rather than comparing the current tick against a baseline, so transient fluctuations do not trigger spurious trend changes. Trend outputs are: increasing, stable, declining, or critical. |
| 6 | Interpretation | Translate numerical outputs from steps 1–5 into the discrete status, health, and forecast signals that UI components consume. Applies threshold rules to produce status labels (Thriving, Stable, Stressed, Critical, Absent). Generates short horizon forecast data by projecting the current trend forward under the assumption of no further user intervention. Packages all outputs into the Authority record that UI components read. |

## Pipeline Output Record — Fields Available to UI

| Output Field | Description |
|---|---|
| population_value | Current population count after full pipeline resolution |
| status_label | Discrete status: Thriving / Stable / Stressed / Critical / Absent |
| trend_direction | Trend signal: increasing / stable / declining / critical |
| trend_magnitude | Rate-of-change value accompanying trend direction |
| abiotic_fitness_score | Per-species environmental fit score (0–1) from Step 1 |
| support_status | Within range / approaching ceiling / overshoot flag from Step 2 |
| interaction_net | Net signed interaction pressure from Step 3 |
| lagged_stress | Accumulated unresolved stress from Step 4 |
| forecast_trajectory | Short-horizon projected population curve from Step 6 |
| ecosystem_health | Aggregate ecosystem health index derived from all species statuses |


# Part 4 — AI Interpolation at the Knowledge Layer

| Parameter | Interpolation Behaviour |
|---|---|
| Reproduction rate | Inferred from taxon-level averages and related species entries in the knowledge base |
| Seasonal behaviour profile | Derived from climate zone, life history strategy, and comparable species profiles |
| Thermal tolerance envelope | Estimated from biogeographic range data and phylogenetic context where available |
| Dietary parameters | Inferred from guild membership and published diet overlap data for related taxa |
| Survival curve shape | Estimated from body mass, trophic position, and life history category |

> **HARD LIMITS**
> AI interpolation cannot: modify the rule definitions in Layer 2; override or bypass the Projection Authority pipeline; adjust carrying capacity or fitness curve parameters not sourced from the Knowledge Layer; introduce values to species records where the admin toggle is disabled; or produce outputs that are weighted differently from manually entered values within the simulation.

# Part 5 — End-to-End Flow

The following describes the complete path from a user action to a displayed indicator, tracing each layer in sequence.

| Step | Event | System Response |
|---|---|---|
| 1 | User adds a species | Species is registered in the world state. Knowledge Layer parameters are loaded for the species. Rules and Constraints (Layer 2) are evaluated to set any viability flags. |
| 2 | User adjusts sliders | Temperature, humidity, precipitation values are written to User Configuration (Layer 3). The world state is updated. Rules and Constraints are re-evaluated against the new conditions. |
| 3 | Simulation tick fires up | All ten simulation engines run against the current world state. Each engine produces signed population deltas for all species. Raw tick output is passed to the Projection Authority. |
| 4 | Projection Authority runs | The six-step collation pipeline executes: abiotic fit, support, interactions, lagged effects, trends, interpretation. The record is written with all output fields and the aggregate ecosystem. |
| 5 | UI reads Authority record | Status headers, health gauges, forecast charts, and species detail panels all read from the Authority record. No component calculates its own population or status value. |
| 6 | Next tick | The cycle repeats. The Authority record from the previous tick contributes to lagged effect calculations in the next pipeline run. |



# The Genetics Engine

Genetics entries define heritable traits that modify how a species responds to its environment and to disease. The genetics engine computes per-species disease overrides, which the disease engine consumes directly before applying mortality each tick.

Four effect types are available. They operate as opposing forces: some reduce disease impact, one amplifies it. Together they produce the genetic variation in disease outcomes that makes two species in the same outbreak behave very differently.

Disease Resistance - The multiplier scales linearly with the magnitude of the genetics entry: a magnitude of 0.5 reduces disease mortality by 50%; a magnitude of 0.9 reduces it by 90%. 

Disease Immunity  - At magnitude 1.0, sets the immunity flag to true for the named disease in the species' override record. The disease engine checks this flag first; if true, it skips mortality calculation for that disease entirely for this species. Immunity can be partial at magnitudes below 1.0 (acting like high resistance) and becomes absolute only at the maximum.

Infection Resistance - Produces an infection-rate multiplier less than 1.0 applied to the transmission calculation. For vector-borne and contact-transmitted diseases, this reduces the per-tick probability that an exposed species transitions from exposed to infected state. The disease engine applies this to the transmission step, not the mortality step.

Disease Predisposition - Produces a mortality multiplier greater than 1.0 applied to the base severity. A predisposition magnitude of 0.5 increases mortality by 50% above baseline. This effect is the only genetics type that increases disease impact rather than reducing it. It is particularly significant in small or genetically uniform populations.


## Disease Engine

Disease entries define the conditions under which pathogens become active, which species they affect, and how severe their population impact is. The disease engine evaluates these entries against the current world state each tick and applies mortality accordingly.

Affected species - The species or species groups to which this disease entry applies. 

Environmental triggers - Temperature and humidity gate values that must be met for the disease to become active. 

Seasonal peaks and dormancy - Season-specific activity modifiers. A disease may be most severe in summer (when temperature gates are met) and fully dormant in winter. 

Transmission type - Direct contact, vector-borne, or environmental. Determines how the disease spreads between species.

Severity - The base mortality rate imposed on qualifying populations per tick during an active outbreak.

## Disease Override Record

After evaluating all genetics entries for a species, the genetics engine assembles a disease override record. Three values per species per named disease: `mortality_multiplier`, `infection_multiplier`, `immunity_flag`. 
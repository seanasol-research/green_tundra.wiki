# Species Interactions

A species record defines what an organism is. An interaction record defines how two organisms relate to each other. These are separate entries because the relationship between two species is itself a distinct piece of ecological knowledge — one that carries its own evidence base, its own confidence level, and its own set of governing rules.

The Species Interactions console shows existing interactions as directional statements: Arctic Fox → feeds on → Lemming. The arrow direction is meaningful — it tells the Simulation Engine which species is the actor and which is the subject, which determines how population effects are calculated and propagated.

## How Interactions Connect to Knowledge Entries

The Knowledge Reference field is what separates a structural Food Web from a living simulation. Without it, an interaction between Arctic Fox and Lemming is just a line on a graph. With a Knowledge Reference pointing to an active, high-confidence Knowledge Entry, that interaction becomes calibrated: the Simulation Engine knows the predation rate, the season in which it intensifies, the snow-cover conditions that modulate it, and how confidently the science supports the outcomes.

Every organism that can appear in a Green Tundra ecosystem begins as a Species record in the admin console. The Species Settings screen is where these records are created, reviewed, and maintained. Each entry carries a standard set of properties that the Simulation Engine uses to determine how that organism behaves, how it relates to others, and where it belongs in the Food Web.

>The platform never silently invents ecological behaviour — interactions are always cross-referenced to their Confidence Score based and if AI interpolation is allowed for the affected objects. If an interaction is uncalibrated, the Simulation Engine will simulate outcomes by contextual rules built in. Where no rule exists, the Engine may yield dynamic results, however such outcomes are still governed by strict rules within world-state parameters. 

# Modelling & Simulation Mechanisms

The Simulation Engine takes everything configured in the console and produces population projections over time. Each mechanism is discrete and documented. Nothing in the simulation is unexplained, and every output can be traced back through the data that produced it.
The table below describes each mechanism, how it works, and includes a concrete example showing the population states before and after the mechanism has acted. The example species and numbers are drawn from the Arctic Tundra biome used throughout this documentation.

## Mechanisms

**Population Growth Model** - At each simulation step, every species’ population is recalculated based on its baseline, its viable range, and how well current abiotic conditions match.

**Predator–Prey Lag** - Predator population responses to prey changes are not immediate. Each interaction record carries a `lag_years` value drawn from its Knowledge Entry.

**Trophic Cascade** - A change at one trophic level propagates through connected species. Direction travels both upward (reduced prey reduces predators) and downward.

**Abiotic Pressure Modifier** - Climate fields in the biome record are evaluated against active Knowledge Entries at each step. 

**Confidence Weighting** - Scaled by confidence value. 

**Non-Native Species Tracking**	- Species added to a biome outside their `native_to` scope are flagged as introduced.

**Seasonal Modulation**	- Knowledge Entries tagged with a season value are only applied during the corresponding period in the simulation cycle. 

These mechanisms do not operate independently. At each simulation step the Simulation Engine evaluates all active Knowledge Entries simultaneously, weights their consequences by confidence, applies interaction rates from the Food Web, modulates everything by current abiotic conditions, and propagates changes through the trophic network. 

# Conditions, season, simulation, and the initial metrics layer

## The Season Feature
Season is a user-selected pre-conditioning layer that sets a starting context for the biome environment. It is not a timer, a cycle, or an automatic progression. The dashboard does not move through seasons on its own. The user selects a season, that selection pre-loads a set of default conditions appropriate to that ecological period, and those conditions remain in place until the user changes them.

The season indicator sits in the dashboard header, positioned to the left of the temperature display, in the same line as the Landscape, Food Web, and view perspective controls. It is colour-coded to match the four seasons used throughout the platform, and the same colour coding appears in the History panel’s simulation graph as seasonal shading bands.

>When season is set to Off, Green Tundra operates without any seasonal pre-conditioning. No Knowledge Entries tagged with a season value are evaluated. No species content field values keyed to a season are applied. The biome runs purely on the manually set conditions and the non-seasonal entries in the knowledge layer. This is the appropriate setting for abiotic stress scenarios, long-range baseline simulations, or any session where the user wants to isolate specific variables without seasonal interference.

### Season and the History Panel

The History panel displays simulation output as a graph of population changes over time. The x-axis of this graph is divided into quarterly periods, each representing approximately three months of simulation time, and each quarter is shaded in the colour of its corresponding season. 

### Simulation and Projection

Green Tundra uses the word simulation throughout the platform, and it is worth being precise about what that means. A simulation in Green Tundra is not a real-time model that the user watches unfold. It is a logical projection given the user defined conditions and configuration of the biome.
 
The distinction from real-world forecasting is intentional. Green Tundra is not making predictions about what will happen in a real ecosystem. It is showing what the logic Simulation Engine concludes would happen in the configured world, based on the evidence and rules the administrator has built into it. The output is a simulation of ecological behaviour under specified conditions, not a forecast of real-world outcomes.

This means the session state on the dashboard  is a snapshot of the world as the user has configured it. Running a simulation from that state produces timeprint outputs. These timeprints show where each species would be at that point if the defined conditions remained constant throughout. 



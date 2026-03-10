# World Model & Biome Console Reference

Every environment in Green Tundra is made up of individual biomes. A biome is a discrete ecological region defined by a specific combination of climate conditions, native species, and the ecological relationships between them. Biomes are the core building blocks of the platform: everything a user sees on the dashboard, from the landscape map to the population projections, is ultimately derived from what has been configured at the biome level.

Biomes are not drawn or assembled through a graphical editor. Instead, the platform uses a structured configuration system administered through a dedicated console. This separates the content of an ecosystem — what species live there, what the climate does, how predators and prey interact — from the application code that runs the Simulation Engine. The result is a system where administrators can define, refine, and extend ecosystems without touching software, and where biome definitions can be reviewed, shared, and version-controlled like any other structured document.

The configuration system is built on JSON (JavaScript Object Notation), a widely used format for representing structured data. Administrators do not need to write raw JSON directly. The console presents each data field through a formatted input layer of plain text fields, dropdowns, and numeric sliders and is designed for clarity and ease of entry. What the user sees is a clean form. What the system receives, when that form is saved, is valid JSON that the Simulation Engine can immediately parse and act on.

## The Entry Input Console

<img width="975" height="373" alt="image" src="https://github.com/user-attachments/assets/a640a673-ab4e-4f48-991d-35bb6972ae36" />

Each table in the console represents a category of ecological knowledge, except for Citations table. Citations are first-class records, linked directly to the knowledge entries they support, so every ecological claim in the platform is traceable to its source. An entry defines the physical environment: an entry ID, its general profile, baseline conditions, and the geographic region it represents. Other fields like Description, Status, Expertise Level help in managing content. For a Species entry, it defines an organism by its trophic role, population range, native status, and the environmental tolerances within which it can survive. After a species is added, an Interaction defines the relationship between two species: whether it is predation, competition, grazing, or symbiotic, how strong it is, and in which direction it operates. In addition to objects or assets kept within the database, Knowledge Entries encode ecological enrichment rules drawn from peer-reviewed literature, helping define the conditional logic the Simulation Engine uses to decide how populations respond to environmental change. 

Across all tables, the input experience follows the same pattern. The administrator fills in clearly labelled fields. Required fields are marked. Controlled vocabulary fields such as trophic role or interaction type are presented as dropdowns to prevent inconsistency. Numeric fields include valid range guidance. Free-text fields, such as species descriptions or knowledge entry notes, accept prose directly. When the form is saved, the console validates the input, formats it as JSON, and writes it to the database.

## How JSON Structures the Ecosystem in the Background

JSON represents information as a collection of key–value pairs enclosed in curly braces. Each key is a label, written in double quotes. Each value is the data associated with that label. Values can be simple — a number, a piece of text, a true/false flag — or complex, containing their own nested structures or lists of items.

When an administrator saves a biome entry in the console, the platform assembles a JSON object that fully describes that biome. A representative example looks like this:

```
{
  "biome_id": "tundra-arctic-01",
  "name": "Arctic Tundra",
  "climate": {
    "temperature_range_c": [-35, 5],
    "annual_precipitation_mm": 250,
    "snowpack_months": 8,
    "permafrost": true
  },
  "native_species": ["lemming", "arctic-fox", "snowy-owl", "arctic-moss", "reindeer-lichen"],
  "baseline_populations": {
    "lemming": 800,
    "arctic-fox": 200,
    "snowy-owl": 120
  },
  "status": "active",
  "expertise_level": "beginner"
}
```

This single object carries everything the Simulation Engine needs to initialise a biome session: the identity of the region, its physical parameters, which species are present at baseline, and how the content is gated by expertise level. Every field corresponds directly to an input the administrator provided through the console form.

## Species and Interactions as Separate JSON Entries

Species and interactions are not embedded inside the biome object. They exist as their own database records, linked to biomes by identifier. This separation is intentional: a species such as the Arctic Fox may appear in multiple biomes, even if non-native in some, and maintaining a single authoritative record avoids unintended duplication and inconsistency.

```
// A species record formatted as JSON:
{
  "species_id": "arctic_fox",
  "common_name": "Arctic Fox",
  "latin_name": "Vulpes lagopus",
  "trophic_role": "3_predator",
  "diet_type": "carnivore",
  "native_to": ["tundra_arctic_01", "tundra_subarctic_02"],
  "environmental_tolerances": {
    "min_temp_c": -50,
    "max_temp_c": 18,
    "habitat": ["tundra", "sea-ice-edge"]
  },
  "expertise_gate": "beginner"
}
// An interaction record linking Arctic Fox to Lemming:
{
  "interaction_id": "fox_lemming_predation_01",
  "from_species": "arctic_fox",
  "to_species": "lemming",
  "type": "predation",
  "direction": "one_way",
  "strength": 4,
  "lag_years": 1,
  "notes": "Fox population peaks follow lemming peaks by approximately one year.",
  "citation_ids": ["K_TUN_03", "RULE_TUN_02"]
}
```

The `strength` field maps directly to the slider in the Interaction Builder on the dashboard — what a user sets as a value from 1 to 5 becomes a numeric field the Simulation Engine uses to weigh that relationship's influence on population change. The `lag_years` field encodes the ecological reality that predator responses to prey population changes are not immediate; the Simulation Engine applies a time offset when calculating downstream effects. The `citation_ids` array links this interaction to the Knowledge Entries that justify it, maintaining a full chain from user-facing data back to peer-reviewed source.

## Knowledge Entries: Rules Encoded as JSON

Knowledge Entries are the mechanism through which ecological theory from peer-reviewed literature becomes executable logic in the Simulation Engine. Each entry encodes a conditional rule: if certain conditions are met, certain consequences follow.

```
{
  "entry_id": "K_TUN_03",
  "biome": "tundra_arctic_01",
  "title": "Arctic Fox Predator-Prey Lag",
  "expertise_gate": "enthusiast",
  "condition": {
    "species": "lemming",
    "population_trend": "peak"
  },
  "consequence": {
    "species": "arctic_fox",
    "effect": "population_increase",
    "lag_years": 1,
    "multiplier": 1.4
  },
  "citation": {
    "authors": "Angerbjorn et al.",
    "year": 1999,
    "journal": "Journal of Animal Ecology",
    "doi": "10.1046/j.1365-2656.1999.00258.x"
  }
}
```

The Simulation Engine evaluates Knowledge Entry conditions against the current world state at each simulation step. When the condition is satisfied. Here, when lemming population is at a cyclical peak, the consequence is applied: Arctic Fox population increases by a factor of 1.4 the following year. The citation embedded directly in the entry makes this logic fully auditable: any administrator, researcher, or student can trace the rule back to its original publication.

## Why This Design Is Used

Separating ecosystem content from application code is a design decision with consequences that extend well beyond convenience. When a biome is defined in JSON rather than hardcoded, it can be changed without touching the software. An administrator can correct a population baseline, add a newly documented species interaction, or update a citation to reflect a more recent study — all without involving a developer and without the risk of introducing a software defect.

The no-code input layer means that ecologists and domain experts can administer the platform directly. The console is not a technical tool dressed up for a scientific audience; it is designed for people who understand ecosystems, not people who write code. The JSON the console generates is a consequence of expert knowledge being entered through a structured form, not a prerequisite for using the system.

Version control is a natural benefit of JSON-based configuration. Because biome definitions are structured text, they can be stored in any version control system, compared line by line, and rolled back if a change produces unexpected Simulated behaviour. Two administrators can review a proposed biome update as a readable diff rather than a screenshot comparison.

Finally, the citation system, Knowledge Entries linked to peer-reviewed sources, interactions linked to Knowledge Entries, means the scientific basis of the platform is always traceable. A student using Green Tundra to model an Arctic ecosystem is ultimately working with ecological rules that trace back to published research. The JSON structure makes that chain explicit and inspectable at every level.

# The Knowledge Enrichment Layer

## Key-value entries, confidence intervals, and the citation system

Most ecological platforms treat species interactions as fixed rules: arctic fox eats lemming, lemming eats grass. Green Tundra goes further. The Knowledge Enrichment Layer is a system for encoding real-world ecological observations directly into the Simulation Engine, as weighted, evidence-graded entries that the Simulation Engine evaluates at every simulation step.

Every Knowledge Entry captures something that has been observed, studied, or inferred about a specific ecological relationship in a specific biome. It describes a condition and its consequence: when this happens, this follows. But unlike a simple rule, each entry also carries a Confidence Score between 0 and 1 that tells the Simulation Engine how much weight to give that observation. An entry based on decades of field monitoring carries a confidence of 1.0 and is treated as ground truth. An entry based on a working hypothesis carries a confidence of 0.1 and is stored for educational visibility but excluded from active calculations until an administrator promotes it.

### The Key–Value Entry Structure

Each Knowledge Entry is built from a set of key–value pairs entered through the console form. The key is a short label that identifies what kind of information is being recorded. The value is the specific observation or measurement associated with that label.

The console presents these pairs as a simple two-column input table. The administrator adds as many rows as needed for a given entry, each one capturing a distinct dimension of the observation. The Data Dictionary button in the console provides a reference list of recognised keys and their expected value formats, which ensures consistency across entries created by different administrators.

```
// A completed knowledge entry as it appears in the console:
Type:              Feeding Relationship
Biome:             Tundra
Confidence:        0.8

Context Summary:
  Winter predation pressure rises for arctic fox in deep snow years,
  reducing lemming populations in late season.

Content Fields (key – value):
  species    =  arctic_fox
  prey       =  lemming
  season     =  winter
  rate       =  0.35
```

When this entry is saved, the console parses each content field into a structured JSON object. The key–value pairs become a nested data object within the entry record, and the top-level:

```
{
  "entry_id": "K_TUN_001",
  "type": "feeding_relationship",
  "biome": "tundra",
  "context_summary": "Winter predation pressure rises for arctic fox in deep snow years, reducing lemming populations in late season.",
  "data": {
    "species": "arctic_fox",
    "prey": "lemming",
    "season": "winter",
    "rate": 0.35,
  },
  "citation_ids": ["gauthier-2024", "angerbjorn-1999"]
}
```
Spaces in key names are automatically replaced with underscores on save, ensuring the output is always valid for the Simulation Engine to parse. The administrator never needs to think about this formatting step; it happens silently in the background when the form is submitted.

# Confidence Intervals: Grading the Evidence

The confidence field accepts any decimal value between 0 and 1. In practice, entries tend to cluster around recognisable evidence thresholds that correspond to the quality and provenance of the underlying research. The table below defines how the Simulation Engine interprets confidence values across that range.

<img width="623" height="196" alt="image" src="https://github.com/user-attachments/assets/252ea7ff-cce7-4cad-839a-c72a63b8a40d" />

### The Citation System


The References & Citations table is a first-class database record and are linked to entries by ID. This means a single citation can be shared across multiple entries, and removing or updating a citation will update all entries that reference it. Entries are also tagged by biome, so the citation library can be filtered and browsed by ecological region. Each citation in the list can be linked to a Knowledge Entry directly from the References view, or by entering the citation ID in the `citation_ids` field of the entry form.

<img width="944" height="493" alt="image" src="https://github.com/user-attachments/assets/34a125b1-4963-46b3-ae1d-a3b9c072f53f" />

>WHY CITATIONS ARE FIRST-CLASS RECORDS

Treating citations as database entries rather than free text has two important consequences. First, it makes the evidence base auditable: any simulation can be traced back through the Knowledge Entries that drove it to the specific publications those entries were built from. Second, it prevents citation drift — the gradual corruption of reference data that happens when the same source is typed differently by different administrators over time. One canonical record, linked by several entries.

The References & Citations table shown in the console displays each citation with its biome tag, full author list, year, and journal. The green circle icon indicates the citation is linked to at least one active Knowledge Entry. The pencil icon opens the citation for editing. Entries without any linked Knowledge Entry appear with a hollow circle, signalling that the reference exists in the library but is not yet contributing to the Simulation layer.

## How the Knowledge Layer Drives Species Interactions

The Knowledge Entry form, the References & Citations table, and the Species Interactions represent three distinct layers of the same underlying system. They are designed to work together, so that their relationship makes the Simulation Engine scientifically grounded and rule based.

### From observation to interaction

A Knowledge Entry encodes a real-world observation: arctic fox predation on lemmings increases in winters with deep snow cover, at a measured rate of 0.35, with a confidence of 0.8 drawn from peer-reviewed sources. That entry, once active, does not sit inert in the database. The Simulation Engine reads it at each simulation step and applies the consequence described — modifying the lemming population by the encoded rate, weighted by the confidence value.

The Species Interaction record in the console connects this behaviour to the Food Web graph. The interaction defines the structural relationship — Arctic Fox feeds on Lemming — and references the Knowledge Entry that governs the rate at which that relationship operates. The Knowledge Reference field in the interaction form (shown as `k_tun_04_meltfreeze_disruption`) is the direct link between the Food Web topology and the evidence layer beneath it.

The result is a layered architecture in which every visible species interaction on the dashboard can be traced through a chain of explicit, auditable steps: the interaction on the map links to a Species Interaction record, which links to one or more Knowledge Entries, each of which links to one or more peer-reviewed citations. Nothing in the model is unexplained.


### Biotic and abiotic factors together

Knowledge Entries are not limited to predator–prey feeding relationships. The same key–value structure and confidence grading applies to any ecological observation, including those involving abiotic factors: temperature, snowpack depth, permafrost stability, soil moisture, and seasonal light availability. An entry describing how permafrost thaw affects Arctic Moss root anchorage carries exactly the same structure as one describing fox predation on lemmings. The only difference is the keys used in the content fields.

This means the Simulation Engine can model the effects of climate variables on species populations with the same rigour it applies to species-to-species interactions. A biome configured with high-confidence Knowledge Entries for both biotic interactions and abiotic pressures produces simulations that reflect the full complexity of how those ecosystems actually work.

>WHAT HAPPENS WHEN CONFIDENCE IS LOW ACROSS THE BOARD
If a biome’s Knowledge Entries are predominantly low-confidence — inferred, speculative, or unverified — the Simulation Engine will produce wider simulation ranges and flag the output as having limited evidential support. This is the correct behaviour. A simulation that honestly reflects the limits of ecological knowledge is more useful for education than a precise-looking projection built on shaky foundations.



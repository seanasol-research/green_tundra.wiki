# Dashboard Design Rationale

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/e36aa918-280b-4f95-9024-992d23b2106f" />

Green Tundra is an ecological Simulation tool designed for students and professionals. The core task it supports is deceptively simple to state and genuinely difficult to do: given a set of species, a biome, and a set of environmental conditions, what happens to populations over time? The dashboard is the interface through which a user builds, interrogates, and refines that question.
The layout is organised around three distinct modes of working. The left panel allows users to select species to place into an ecosystem. The centre panel handles spatial and relational context showing where species exist on the map, how they connect in the Food Web, and how their interactions are defined. The right panel handles monitoring, displaying the live health of the ecosystem, active population counts, and any warnings about missing configuration.

The three-column structure is not arbitrary. It maps directly to the order in which a user thinks: first I choose what to include, then I understand how things relate spatially and ecologically, then I read the consequences of those decisions. Information flows left to right, matching the natural direction of building something and then stepping back to observe it.

Within the centre panel, three views serve distinct purposes. The Landscape view shows species as geographic distributions, elliptical zones sized to population, overlapping where territory is shared, with Food Web connections drawn between them. This grounds the data in physical space. The Interactions view is a separate drag-and-connect canvas where a user defines the ecological relationships between species — type, strength, and direction — without the spatial constraints of the map. The Data Dashboard Forecast view, when run, will occupy this same centre are and show population curves over the selected time window. The centre column is therefore the platform's primary analytical workspace, not just a map container.

The right panel shows ecosystem health as a seven-band status indicator rather than a percentage or a free-running gauge. The bands represent distinct ecological states and the active band is lit clearly against muted neighbours. This design was chosen because a precise decimal number implies a precision the model does not actually have. A band is honest about the granularity of the output.

The species detail panel sits inside the right column as a slide-in overlay rather than a modal or a new page. When a user clicks a species in the Active Populations list, the detail panel replaces the ecosystem panel temporarily. This matters because the map is the primary spatial context — compressing or hiding it at the moment when a user is investigating a specific species is exactly the wrong trade-off. The detail panel shows population stats, regional distribution, dependencies, and pressures in flat, scannable form, with a single action at the foot: distribute this species to a region

## Prototype Design (2025)
 
<img width="948" height="588" alt="image" src="https://github.com/user-attachments/assets/3782f4d4-c149-4699-b3f5-27f3cffc39d8" />

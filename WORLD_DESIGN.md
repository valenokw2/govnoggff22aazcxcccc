# PELAGIC — World Design and Data Model

**Status:** World vision and authoring constraints. No terrain, islands, or map assets have been created yet.

## 1. Geography is authored first

The archipelago is not generated as a fully random map. The major geography is designed by hand:
- Island outlines and coastlines.
- Main elevations and volcanic forms.
- Atolls, reefs, lagoons, channels, and deep-water areas.
- Rivers, waterfalls, caves, beaches, cliffs, and sheltered bays.
- Navigation routes and important landmarks.
- Historical sites and their relationship to terrain, coast access, resources, and plausible logistics.

Procedural generation is a controlled content tool, not the source of the world's geography.

## 2. Procedural work allowed

Procedural systems may:
- Distribute vegetation within authored biome/density zones.
- Place small rocks, debris, shells, and other low-level natural details.
- Create controlled variations of repeated assets.
- Produce collision, navigation, and spatial helper data.
- Build technical terrain data from authored height/material sources.

Procedural output must remain seedable, reproducible, inspectable, and editable. The same inputs and seed should produce stable results.

## 3. Biomes and regions

Candidate environment classes:
- Volcanic high island.
- Low coral atoll.
- Lagoon and reef shelf.
- Open ocean.
- Beach and tidal flat.
- Rocky coast and cliff.
- Tropical forest.
- Freshwater corridor.
- Cave and sheltered underground area.
- Shallow underwater area and deeper marine region.

Biomes are data-defined. Their boundaries constrain terrain materials, vegetation, wildlife habitats, and environmental audio.

## 4. Historical layer

The setting may contain remains of Japanese and American military infrastructure from the Second World War: bunkers, airstrips, barracks, radio rooms, depots, coastal defenses, weather stations, and utility structures.

Each major site needs a location rationale and a compact design record:
- Who built/used it, and for what purpose.
- Why the site is located there.
- Which access routes and resources support it.
- What remains and what has decayed.
- What environmental traces tell the story.
- Which facts are verified research and which are fictionalized.

Do not distribute historically themed props at random. Historical research and cultural review should happen before finalizing named locations.

## 5. World coordinate contract

Proposed convention:
- One world unit equals one meter.
- Three.js uses Y-up; X/Z represent horizontal ground coordinates.
- A documented world origin and region coordinate system are required.
- Source assets with other unit systems must be converted at import time.
- Stable IDs identify regions, islands, chunks, and authored objects.

Final archipelago dimensions and coordinate precision limits must be established through a map blockout. If a single global coordinate frame becomes inaccurate at the chosen scale, use region-local coordinates or a floating origin after measuring the issue.

## 6. World document model

The authored world document is the source of truth for geography and authored placement. It should contain versioned, stable identifiers and references to external assets.

Conceptual records:
- World manifest: schema version, world ID, coordinate convention, region index.
- Region: bounds, environment profile, streaming metadata.
- Island: stable ID, transform, terrain source, biome zones, authored landmarks.
- Water region: type, depth profile, tide/current metadata.
- World object: stable ID, type, transform, asset reference, interaction profile.
- Vegetation zone: polygon/volume, allowed species, density profile, seed.
- Historical site: placement, narrative/functional metadata, evidence notes.
- Navigation route: ordered waypoints and hazards.

The actual serialization format is an implementation decision after editor and asset-pipeline needs are tested.

## 7. Terrain and streaming model

Terrain should support heightmaps or equivalent source data, chunk decomposition, LOD, collision, material distribution, and editor tooling. Chunks need deterministic identifiers and explicit lifecycle states: unloaded, requested, loading, ready, active, evicting, failed.

Chunk boundaries must not create visible cracks or collision gaps. Terrain editing must update the authored source and its derived runtime data through a controlled rebuild.

## 8. Spatial ownership

World management owns the canonical spatial index and chunk lifecycle. Rendering consumes visible chunk data. Simulation receives only the environment samples and entity data that it needs. The editor modifies the same world document and spatial data used by runtime gameplay.

The World Editor must not use a separate demonstration map as its editable data source.

## 9. Authoring pipeline

1. Establish the archipelago blockout and navigation scale.
2. Record island/region IDs and coordinate rules.
3. Author major coastlines, elevations, and water regions.
4. Validate walkable and navigable routes.
5. Define biome and vegetation zones.
6. Place major landmarks and historically researched sites.
7. Generate permitted small-scale variation with fixed seeds.
8. Validate streaming, collision, and memory by region.
9. Re-open the saved world document and verify that the result is reproducible.

## 10. Open decisions

- Exact archipelago area, island count, and route lengths.
- Terrain source format and editor round-trip.
- Chunk size and LOD distances.
- Underwater transition and water-depth representation.
- Tide/current model fidelity.
- Historical timeline and which sites are fictional.
- Whether world edits are stored as source polygons, heightfields, scene records, or a hybrid.

These decisions are deliberately not encoded as arbitrary constants.

# PELAGIC — Game Design Document

**Status:** Vision baseline; systems are not implemented.  
**Source of truth:** The project master development directive supplied for this repository.

## 1. High concept

PELAGIC is a first-person, single-player survival simulation on a remote tropical archipelago in the Pacific. The player must understand and adapt to a living environment. Nature, exposure, distance, weather, ocean conditions, and the state of the player's body are the main pressures. Combat is not the central loop.

The game should feel like inhabiting a physical place rather than managing disconnected meters.

## 2. Design pillars

1. **Environmental causality.** Weather, water, terrain, shelter, clothing, fatigue, and health affect one another through explicit rules.
2. **Authored geography.** Major islands, coastlines, landmarks, routes, and important locations are designed by hand. Procedural placement adds local variation inside authored constraints.
3. **Persistent state.** Items, containers, structures, and relevant world entities keep meaningful state across sessions.
4. **Readable simulation.** Players can infer why a condition changed from environmental cues and consistent consequences.
5. **Atmosphere before spectacle.** Lighting, sound, weather, vegetation, and ocean behavior create tension without relying on constant combat.
6. **Systems before content volume.** A small number of coherent, testable systems is preferable to a large set of shallow mechanics.

## 3. Player experience and loop

The intended long-form loop is:

- Observe the island, weather, time, resources, and immediate risks.
- Explore a route or location while managing exposure, water, food, fatigue, and carrying capacity.
- Find, gather, salvage, or prepare resources.
- Establish or improve a safe base: shelter, storage, fire, rainwater collection, drying, and simple traps.
- Recover, maintain equipment, and plan the next expedition.
- Discover the archipelago's natural and historical traces.

This is a target experience, not a claim that these mechanics currently exist.

## 4. Camera, controls, and mode

- First-person camera.
- Single-player.
- Browser delivery.
- Keyboard and mouse are the initial control target.
- Input mapping must be configurable and isolated from simulation rules.
- Accessibility and controller support should be evaluated before content lock-in.

## 5. World and setting

The world is a handcrafted Pacific archipelago containing volcanic islands, coral atolls, lagoons, open ocean, beaches, cliffs, tropical forest, rivers, waterfalls, caves, shallow reefs, and underwater spaces.

Abandoned Second World War infrastructure may include Japanese and American military structures, airfields, barracks, radio facilities, supply depots, coastal defenses, weather stations, and technical installations. Their placement must have geographic, logistical, and historical logic. Their story should be communicated through the environment, not random decoration.

The map's exact dimensions, island count, scale, and travel times remain design decisions. They must be established with a blockout and navigation tests rather than guessed in code.

## 6. Environmental simulation

### Terrain and ocean

Terrain must support height data, chunks, level of detail, collision, surface classification, vegetation constraints, and streaming. The ocean is a major world system, not a flat blue plane. It should eventually represent waves, wind response, tides, currents, storm state, coastal foam, underwater visibility, reflections, and refraction within browser performance limits.

### Weather and atmosphere

Target conditions include clear weather, cloud cover, rain, tropical downpours, storms, strong wind, fog, humidity, heat, and changing visibility. Weather state must be shared by rendering, player physiology, ocean, vegetation, and audio through stable simulation data and events.

### Vegetation and wildlife

Vegetation includes palms, tropical trees, shrubs, ferns, grass, vines, roots, and small ground cover. Distribution is constrained by authored biome and density zones.

Wildlife candidates include wild boar, monitor lizards, rats, bats, sea turtles, crabs, birds, and sharks. Animals must have goals and environmental context: food, shelter, territory, time of day, weather, player presence, noise, and threats.

## 7. Survival model

The target player state includes hunger, thirst, fatigue, sleep, body temperature, wetness, stamina, nutrition, hydration, injuries, and illness.

The implementation must model causal relationships. Example: prolonged rain wets clothing; wet clothing changes heat transfer; exposure changes body temperature; body temperature affects stamina and health. A parameter is not useful merely because it appears as a HUD bar.

Exact rates, thresholds, and recovery curves are balancing data and must not be invented before a playable simulation test.

## 8. Items, inventory, and interaction

Items may carry mass, volume, durability, wear, condition, moisture, contamination, use state, and interaction capabilities. Inventory limits must consider both mass and volume. Containers and loot must be context-aware. State must survive save/load where it matters.

Interaction should be explicit and inspectable: the player targets a world object, receives a typed interaction option, and submits a command to the owning gameplay system. UI must not modify simulation state directly.

## 9. Building and shelter

Long-term construction targets include shelters, storage, fires, rainwater collection, drying racks, traps, and simple structures. Structures must have physical consequences. A shelter's protection depends on coverage and weather; a fire depends on fuel and environmental conditions.

## 10. Persistence

Save data should include player position and state, inventory, item and container state, player-built structures, relevant environment changes, important world objects, and wildlife state only where needed. Do not serialize every transient render value or every short-lived simulation detail.

Save formats must be versioned, validated, recoverable where possible, and migrated explicitly.

## 11. Non-goals and constraints

- Not a combat-first shooter.
- Not a randomly generated map with no authored geography.
- Not a browser wrapper around Unity, Unreal, or Bevy.
- Not an all-JavaScript simulation if profiling proves a workload belongs in Rust.
- Not an all-Rust application: rendering, DOM, input, tools, and browser integration remain in TypeScript.
- No fake systems presented as complete features.

## 12. Design questions to settle with prototypes

- Overall archipelago scale, island count, and travel-time model.
- Whether and how the player starts with a boat, raft, or limited means of travel.
- Exact historical period, faction presence, and provenance of each abandoned site.
- Survival simulation time scale and how much time passes during rest.
- Inventory interaction model and physical item handling.
- Save slots, autosave cadence, and recovery policy.
- Minimum browser and hardware support targets.

These are open design decisions, not implicit implementation defaults.

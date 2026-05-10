# Scarce Resources

A faithful re-implementation of the Steam Workshop *Scarce Resources* mod, fixing
the staleness bugs that broke the original.

## Design

Each celestial body has its own signature rare ore. Travel is required for
progression. Surface rocks add a small probabilistic ore-conversion layer per
biome on top of the underground deposits.

### Underground deposits (`Data/PlanetGeneratorDefinitions.sbc`)

Baseline on every body: Iron, Nickel, Silicon, Ice (where vanilla provided it).

| Body      | Signature ore(s)                                               | Notes |
|-----------|----------------------------------------------------------------|-------|
| EarthLike | **Cobalt** (16 slots — plentiful). **Magnesium** (2 deep thin slots, 107 m+) | The early-game Cobalt source. |
| Moon      | **Silver** (6) + **Gold** (6, half shallow / half deep)        |       |
| Europa    | **Silver** (6) + **Gold** (6)                                  | Same pattern as Moon. |
| Titan     | **Silver** (6) + **Gold** (6)                                  | Same pattern as Moon. |
| Triton    | **Magnesium ONLY** (24 slots) — no other rare ore, **no Ice**  | Bring water from elsewhere. |
| Mars      | **Platinum** (6 — former Gold slots). Surface Ice at value 50 kept. |       |
| Alien     | **Uranium** (6 — former Ice slots). Bonus Ice at former Cobalt/Magnesium slots. |       |
| Pertam    | **1 entry each** of Magnesium, Gold, Silver, deep Cobalt. Plus **canyon Cobalt** at value 250 (geographically locked to canyon biome). | Sparse, but canyons are Cobalt-rich. |

### Surface rocks (`Data/VoxelMaterialChanges.sbc`)

Vanilla planet definitions already reference biome modifier IDs in their
`EnvironmentItems`. By defining those modifiers here, we get probabilistic ore
swaps in the small rock chunks scattered across each biome, without touching
planet definitions.

| Biome             | Iron→ rare ore chance |
|-------------------|------------------------|
| EarthDesertArea   | **32% Magnesium**, 17% Cobalt, 17% Nickel, 17% Silicon, 17% none |
| EarthForestArea   | **12% Magnesium**, 22% Cobalt, 22% Nickel, 22% Silicon, 22% none |
| EarthSnowArea     | 25% Cobalt, 25% Nickel, 25% Silicon, 25% none (no Magnesium) |
| Mars              | **10% Platinum**, 30% Nickel, 30% Silicon, 30% none |
| Moon              | **25% Gold + 25% Silver**, 50% none |
| Europa            | **80% Gold** (very rich!), 20% none |
| Titan             | 10% Cobalt, 40% Nickel, 40% Silicon (no precious metals in surface rocks) |
| AlienDesert/Iceland/Forest | **10% Uraninite**, 30% Nickel, 30% Silicon, 30% none |

### Asteroids (`Data/VoxelMaterials_asteroids.sbc`)

Iron and Silver only. All other rare ores have `SpawnsInAsteroids=false` or
their `AsteroidGeneratorSpawnProbabilityMultiplier` set to 0.

### Trade stations (`Data/FactionTypes.sbc`)

Plugs the Economy 2 trade-station bypass. NPC stations would otherwise sell
rare ores and rare-material-bearing components from any planet, defeating the
travel-required progression. Per-faction `OffersList` strips:

| Faction  | Removed                                                                                |
|----------|----------------------------------------------------------------------------------------|
| Miner    | Mg/Ag/Au/Pt/U ores and ingots                                                          |
| Trader   | Superconductor (Au), Reactor (Ag), Thrust (Pt+Au+Co), GravityGenerator (Co+Ag+Au), Medical (Ag), Explosives (Mg) |
| Pirate   | Explosives (Mg)                                                                        |
| Military | Explosives (Mg)                                                                        |
| Builder  | Not overridden — vanilla offers list contains no rare materials                        |

Stations remain fully functional: contracts, repair, salvage, ship sales, gas
trading, ammo, tools, food, basic components (SteelPlate, Construction, Motor,
Computer, Display, etc.) all unaffected. `OrdersList` is preserved everywhere —
the player can still **sell** rare ingots to NPC stations for credits.

Full `FactionTypeDefinition` blocks are shipped (not partial) because the
definition type doesn't have documented merge semantics like
`PlanetGeneratorDefinition` does. Refresh from `Data_Origin/FactionTypes.sbc`
after major Keen updates that touch the economy.

## Intended progression path

1. Start on Earth → Iron/Nickel/Silicon/Cobalt easy. Magnesium via desert
   surface rocks (32% chance) or deep mining (107 m+).
2. Reach orbit → asteroid Silver.
3. Land on a moon → Silver + Gold underground; Gold also in surface rocks.
4. Jump to Mars → Platinum.
5. Jump to Alien → Uranium (reactors, late game).
6. Triton → bulk Magnesium (bring Ice).
7. Pertam → optional resource-mixed colony.

## Why the original mod was broken

Three independent failure modes:

1. **Stale full planet definitions** — the original shipped 231 KB of full
   vanilla planet copies, so every Keen update that added new properties
   silently overwrote them with stale defaults.
2. **XML parse error** — stray `.` on its own line in `VoxelMaterialChanges.sbc`
   after `Silver_01`'s `AsteroidGeneratorSpawnProbabilityMultiplier`.
3. **Voxel material redefinitions** — the original re-shipped full texture
   bindings, same staleness risk.

This re-implementation uses **partial** `PlanetGeneratorDefinition` overrides
(only `Id` + `OreMappings`) so vanilla terrain/sound/biome/vegetation continue
to flow through. Voxel materials are only redefined for spawn-control fields,
not textures.

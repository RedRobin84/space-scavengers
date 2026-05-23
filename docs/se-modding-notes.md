# Space Engineers Modding — Non-Obvious Reference

Findings from initial codebase research. Only things that required investigation
and would be painful to rediscover are recorded here.

---

## Ore Voxel Material SubtypeIds

These are the values used in `<Ore Type="...">` inside `OreMappings`.
They live in `Data_Origin/VoxelMaterials_asteroids.sbc`, not the planetary one.

| SubtypeId       | Mines       |
|-----------------|-------------|
| `Iron_02`       | Iron        |
| `Nickel_01`     | Nickel      |
| `Silicon_01`    | Silicon     |
| `Cobalt_01`     | Cobalt      |
| `Silver_01`     | Silver      |
| `Magnesium_01`  | Magnesium   |
| `Gold_01`       | Gold        |
| `Platinum_01`   | Platinum    |
| `Uraninite_01`  | Uranium     |
| `Ice_01`        | Ice         |
| `Ice`           | Ice (Mars surface shallow variant, value 50) |

`Uraninite_01` is defined only in `VoxelMaterials_asteroids.sbc`, not in
`VoxelMaterials_planetary.sbc`. **It does work in planetary `OreMappings`** —
the original *Scarce Resources* mod uses it on Alien for Uranium deposits, and
that part shipped successfully. The asteroid-defined material is loaded
globally and can be referenced from planet OreMappings.

---

## Planet Ore Texture — Value Slots

Each planet's ore-map texture PNG assigns byte values (0–255) to geographic
areas. `OreMappings` then maps each value to an ore type and depth. You cannot
change the geographic distribution without editing the binary texture.

**Key per-planet quirks discovered:**

- **EarthLike** — has surface quick-start slots: values 200 (Iron), 220 (Nickel),
  240 (Silicon) at 3 m depth.
- **Alien** — does **not** have surface quick-start slots (200/220/240 are absent
  from its ore texture). Adding entries for those values has no effect.
- **Moon** — vanilla had Platinum (values 192–222). Replaced with Gold/Silver in
  our override.
- **Triton** — vanilla had **no Ice** ore. Values 144–164 were extra Iron/Silicon/
  Nickel. Our override converts them to `Ice_01`.
- **Pertam** — vanilla had **no Ice** ore. Values 144–164 were extra Iron/Silicon/
  Nickel. Our override converts them to `Ice_01`.
- **Pertam value 250** — this value maps to the canyon biome in Pertam's ore
  texture. Vanilla assigns it surface Cobalt (3 m deep). Keeping it as Cobalt
  naturally restricts canyon Cobalt to the canyon geographic region without any
  XML biome filtering. Do not reassign this value.
- **Mars** — has a special `Value="50" Type="Ice"` entry at 2 m depth (surface
  ice patches). This is separate from the deeper `Ice_01` entries and uses the
  plain `Ice` subtype, not `Ice_01`.

---

## Planet Definition Overrides — must be FULL, not partial

**`PlanetGeneratorDefinition` overrides do NOT merge with vanilla.** A definition
that reuses a vanilla `SubtypeId` *fully replaces* the vanilla one. Any section
absent from the mod definition becomes null/empty, **not** the vanilla value.

This was the cause of the mod-loading crash: shipping `Id + OreMappings` only
left `DefaultSurfaceMaterial`, `SurfaceMaterialTable`, and `ComplexMaterials`
null. On world load, `MyPlanetMaterialProvider` then passed a null material def
into the `PlanetMaterial(...)` constructor → `NullReferenceException` for every
planet → "Error during loading session".

`InheritFrom` does **not** rescue a same-subtype override: by the time it
resolves, the mod's own definition has already replaced vanilla in the
definition manager, so `InheritFrom("EarthLike")` from a mod `EarthLike` just
points at itself.

**Therefore each overridden planet must ship the FULL vanilla definition with
only `<OreMappings>` swapped in** (this is what `Data/PlanetGeneratorDefinitions.sbc`
now does, regenerated from `Data_Origin/`). This reintroduces the staleness risk
the original *Scarce Resources* hit (full defs go stale when Keen adds planet
properties), so after each major game update, re-merge: copy the current vanilla
defs from `Data_Origin/` and re-apply the custom `<OreMappings>` blocks. The only
mod-specific content per planet lives inside `<OreMappings>`.

The staleness-free alternative is a runtime mod script that rewrites ore mappings
in code (e.g. how *AQD - Vanilla Ore Distribution* works), avoiding XML planet
overrides entirely.

---

## Surface Rocks — Two Layers

Vanilla surface rocks come from two sources:

1. **Voxel storage chunks** (`.vx2` binary voxel files) — the rock geometry and
   default ore content. These are scattered via `EnvironmentItems` entries with
   `TypeId="MyObjectBuilder_VoxelMapStorageDefinition"`. The default rock cores
   are mostly Iron-cored (`StoneCoverageIronCore`).
2. **Biome material modifiers** — the `ModifierId` attribute on each
   `EnvironmentItems` entry points to a `VoxelMaterialModifierDefinition` that
   probabilistically swaps materials inside the chunk at spawn time
   (e.g. `Iron_01` → `Magnesium_01`).

The original *Scarce Resources* spec ("32% Desert Magnesium, 12% Forest, 0% Snow")
maps to the modifier `<Option Chance="...">` percentages — see
`Data/VoxelMaterialChanges.sbc`. Adding *new rock geometries* (e.g. a
`MediumStoneMagnesiumCoreStoneCoverage.vx2`) would require the SE voxel editor;
adding ore *content* via modifiers is XML-only.

---

## Biome Material Modifiers (`MyObjectBuilder_VoxelMaterialModifierDefinition`)

Vanilla `PlanetGeneratorDefinition` files reference biome modifier IDs from
inside `<EnvironmentItems>`:

```xml
<Item TypeId="MyObjectBuilder_VoxelMapStorageDefinition"
      GroupId="StoneCoverageIronCore"
      ModifierId="EarthForestArea" Density="0.002" />
```

The `ModifierId` looks up a `MyObjectBuilder_VoxelMaterialModifierDefinition`
which contains a list of `<Option Chance="...">` entries. Each option may have
zero or more `<Change From="X" To="Y" />` substitutions. When the game spawns
that surface rock chunk, it rolls the chances and applies the swaps.

**Effect**: this lets a mod alter the *content* of the small rock chunks
scattered across each biome (e.g. swap Iron_01/Iron_02 for Magnesium_01) without
touching the planet definition itself. Vanilla rock chunks are mostly Iron-cored
(`StoneCoverageIronCore`), so converting Iron→ rare ore is the primary lever.

**Vanilla planet → modifier ID map** (from `Data_Origin/PlanetGeneratorDefinitions.sbc`):
- EarthLike: `EarthForestArea`, `EarthDesertArea`, `EarthSnowArea`
- Alien: `AlienForestArea`, `AlienDesertArea`, `AlienIcelandArea`
- Mars: `Mars`
- Moon: `Moon`
- Europa, Titan, Triton, Pertam: similar (vary by biome layout)

Because the IDs are already wired up in vanilla, shipping the modifier
definitions alone is enough — no planet-def overrides needed. See
`Data/VoxelMaterialChanges.sbc`.

This mechanism is layered ON TOP of `OreMappings` (which controls the big
underground deposits). Surface rocks are the convenience source; OreMappings
deposits are the bulk supply.

---

## File Locations in `Data_Origin/`

For quick reference when reading vanilla definitions:

| Planet     | Definition start line | OreMappings lines |
|------------|-----------------------|-------------------|
| EarthLike  | 3                     | 65–133            |
| Alien      | 1865                  | 1927–1991         |
| Mars       | 3679                  | 3727–3797         |
| Moon       | 4248                  | 4302–4378         |
| Europa     | 4596                  | 4667–4739         |
| Titan      | 4899                  | 4947–5019         |
| Triton     | 5512                  | 5561–5613         |
| Pertam     | 6105                  | 6154–6207         |

Lines are approximate and will drift with game updates.

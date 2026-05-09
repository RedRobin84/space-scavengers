# Space Engineers Modding — Non-Obvious Reference

Findings from initial codebase research. Only things that required investigation
and would be painful to rediscover are recorded here.

---

## Ore Voxel Material SubtypeIds

These are the values used in `<Ore Type="...">` inside `OreMappings`.
They live in `Data/VoxelMaterials_asteroids.sbc`, not the planetary one.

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

`Uraninite_01` is defined in `VoxelMaterials_asteroids.sbc` but **not** in
`VoxelMaterials_planetary.sbc`. Whether the game accepts it in planetary
`OreMappings` needs in-game verification.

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

## Partial Planet Definition Overrides

`PlanetGeneratorDefinition` in SE mods can be **partial** — you only need to
include the sections you want to change. Sections absent from the mod definition
fall back to the vanilla values, not engine defaults. This means:

- Overriding only `<OreMappings>` leaves terrain, sounds, biomes, and vegetation
  fully intact from vanilla.
- This is why the original *Scarce Resources* mod broke: it shipped full
  definitions that became stale when Keen added new properties to planet defs
  in later updates.
- Our implementation uses partial definitions (Id + OreMappings only) to avoid
  this fragility.

---

## Surface Rocks — Magnesium (Not Implemented)

The original *Scarce Resources* spec calls for Magnesium in surface rocks on
EarthLike (32% Desert, 12% Forest, 0% Snow). This is **not achievable in XML
alone**.

Surface rocks are `MyObjectBuilder_VoxelMapStorageDefinition` items referenced
in `<EnvironmentItems>`. The ore content of a rock is baked into its binary
`.vx2` voxel file (e.g. `MediumStoneIronCoreStoneCoverage.vx2`). To add
Magnesium rocks you would need a `MediumStoneMagnesiumCoreStoneCoverage.vx2`
file created with the SE voxel editor or equivalent tooling.

The underground Magnesium veins (shallow rare + deep thin veins >100 m) in our
`EarthLike` `OreMappings` are the implemented substitute.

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

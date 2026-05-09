# Scarce resources (by Claude)

Those changes are inspired by Scarce Resources mod. All changes are made by AI.

## Former vanilla settings for ores

  Every body had: Iron, Nickel, Silicon, Ice (same as now)

  ---
  EarthLike — Iron, Nickel, Silicon, Ice, Cobalt, Silver, Magnesium, Gold

  Moon — Iron, Nickel, Silicon, Ice, Cobalt, Silver, Magnesium, Gold, Platinum

  Europa — Iron, Nickel, Silicon, Ice, Cobalt, Silver, Magnesium, Gold, Platinum

  Titan — Iron, Nickel, Silicon, Ice, Cobalt, Silver, Magnesium, Gold, Platinum

  Triton — Iron, Nickel, Silicon, Cobalt, Silver, Magnesium, Gold (no Ice, no Platinum)

  Mars — Iron, Nickel, Silicon, Ice, Cobalt, Silver, Magnesium, Gold (surface Ice patch at 2 m too)

  Alien — Iron, Nickel, Silicon, Ice, Cobalt, Silver, Magnesium, Gold (no Uranium at all)

  Pertam — Iron, Nickel, Silicon, Cobalt, Silver, Magnesium, Gold (no Ice, no Platinum, no Uranium)

  ---
  The core problem with vanilla is that nearly every planet had the full set of rarer ores — Cobalt,
  Silver, Magnesium, Gold everywhere — with no reason to travel. Uranium didn't exist on any planet.
  Platinum was only on the moons (Moon, Europa, Titan) but everything else was identical, so there was
   no progression path.

## New Scarce Resources system

Every body has as a baseline: Iron, Nickel, Silicon, Ice

  ---
  EarthLike
  - Cobalt — plentiful, available from ~20 m down. The former Silver ore slots were repurposed as more
   Cobalt, making Earth a strong early-game Cobalt source.
  - Magnesium — rare. A few shallow veins at 23–29 m, plus thin deep veins starting at 105–130 m
  (needs drilling or a good detector to find the deep ones).
  - No Silver, Gold, Platinum, or Uranium.

  Moon / Europa / Titan / Triton (all moons, same logic)
  - Silver — available from ~21 m, findable with a hand drill.
  - Gold — deep only, starting at 100–125 m. You need a large ore detector at max range to locate it.
  This is intentional and matches the original mod's "No Gold on the Moon" note.
  - Vanilla Cobalt, Magnesium, and Platinum slots were converted to more Iron, Nickel, Silicon, or
  additional Silver/Gold.
  - Triton specifically: Ice was added (vanilla had none — those texture slots held extra
  Iron/Silicon/Nickel).

  Mars
  - Platinum only as the rarer ore. It occupies all the slots that were previously Silver, Magnesium,
  and Gold — so it's fairly widespread across the planet. Starts at moderate depths (~21 m) up to ~112
   m deep.
  - No Cobalt, Silver, Gold.

  Alien
  - Uranium (Uraninite_01) only. It fills 18 value slots — all the former Cobalt, Silver, Magnesium,
  and Gold slots. It spans shallow (~20 m) to deep (~112 m), making it accessible but unique to this
  planet.
  - No other rarer ores at all.

  Pertam
  - Cobalt — in canyon terrain (value 250 in the ore texture is geographically locked to canyons by
  the planet's texture map, preserved from vanilla). Also present deeper generally.
  - Magnesium — tied to cracked-soil terrain areas via the ore texture.
  - Silver — rare, at vanilla depths.
  - Gold — rare, pushed deeper than vanilla (starts at 80–130 m instead of 40 m), so it requires a
  proper ore detector.
  - Ice — added (vanilla Pertam had none).

  ---
  Progression path as intended:

  1. Start on Earth → get Iron, Nickel, Silicon, Cobalt, some Magnesium
  2. Reach orbit → find Silver in asteroids (or fly to any moon)
  3. Land on Moon → get Silver easily, hunt deep for Gold (jump drive)
  4. Jump to Mars → get Platinum (hydrogen engines, thrusters)
  5. Jump to Alien → get Uranium (reactors, no more relying on batteries/solar)

  
  Two things to note for testing:
  1. SE needs to load this file from the mod root — confirm your mod loading setup handles files at
  the root level (not inside Data/).
  2. Uranium won't appear until you verify Uraninite_01 is recognised as a planetary ore type; it
  exists in the asteroid voxel materials. If it doesn't spawn, the fallback would be creating a
  planetary voxel material entry for it.

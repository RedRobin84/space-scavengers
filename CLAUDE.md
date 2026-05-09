# scavengers_redone — Space Engineers Mod

## Overview
This is a Space Engineers mod that reworks scavenger/encounter content.

## Repository Structure
- `Data/` — **Mod override files.** Files here are loaded by Space Engineers and override vanilla definitions. This is what gets committed and shipped.
- `Data_Origin/` — **Read-only vanilla reference.** Full copy of the vanilla game data. Never edit these. Gitignored.
- `docs/` — Modding notes and design documentation.

## Mod File Format
Space Engineers mods use `.sbc` (XML-based) definition files. Common file types:
- `SpawnGroups_*.sbc` — NPC/encounter spawn group definitions
- `Prefabs/*.sbc` — Ship/station prefab definitions
- `Components.sbc`, `PhysicalItems.sbc` — Item/component definitions
- `Ammos.sbc`, `Weapons.sbc` — Weapon and ammo definitions
- `PlanetGeneratorDefinitions.sbc` — Planet generation settings

## Workflow
- To override a vanilla definition, create a `.sbc` file in `Data/` with the **same filename** as the target in `Data_Origin/` (e.g. `Data/PlanetGeneratorDefinitions.sbc` overrides the vanilla planet definitions).
- Look up the vanilla original in `Data_Origin/` to understand the structure and values before writing the override.
- Only the sections you include in the override are changed; omitted sections fall back to vanilla.
- `Data_Origin/` is gitignored — only `Data/` is tracked and committed.

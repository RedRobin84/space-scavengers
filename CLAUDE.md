# scavengers_redone — Space Engineers Mod

## Overview
This is a Space Engineers mod that reworks scavenger/encounter content.

## Repository Structure
- `Data/` — **Read-only reference.** Contains vanilla game data files copied from the base game. Do not edit these files. They exist for reference only and are gitignored.
- Root (this directory) — All mod overrides and additions go here, mirroring the `Data/` folder structure where needed (e.g. a root-level `Data/SpawnGroups_RandomEncounters.sbc` would override the vanilla file of the same name).

## Mod File Format
Space Engineers mods use `.sbc` (XML-based) definition files. Common file types in `Data/`:
- `SpawnGroups_*.sbc` — NPC/encounter spawn group definitions
- `Prefabs/*.sbc` — Ship/station prefab definitions
- `Components.sbc`, `PhysicalItems.sbc` — Item/component definitions
- `Ammos.sbc`, `Weapons.sbc` — Weapon and ammo definitions
- `PlanetGeneratorDefinitions.sbc` — Planet generation settings

## Workflow
- To override a vanilla definition, create the corresponding `.sbc` file in the **root** of this repo (not inside `Data/`), using the same relative path and filename.
- Reference the vanilla originals in `Data/` to understand the existing definitions before overriding.
- The `.gitignore` excludes `data/` so vanilla reference files are never committed.

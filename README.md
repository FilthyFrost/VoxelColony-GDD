# Voxel Colony — Game Design Document & Implementation Guide

## For TapTap Maker AI Agent

This repository contains the complete Game Design Document (GDD) and step-by-step implementation instructions for adding new gameplay features to **Voxel Colony** — a voxel colony simulation game.

The game's base code (world rendering, NPC AI, pathfinding, building system, 40+ building templates) is already implemented and ported to TapTap Maker's UrhoX engine. The source code is at: https://github.com/FilthyFrost/VoxelColony-LOVR

This GDD defines the **new gameplay layer** to be built on top of the existing systems.

---

## How to Use This Repository

### Step 1: Read the game concept

Read `TAPTAP/README.md` for a brief overview of what the game is about and the key parameters.

**Core concept**: NPCs are demanding bosses. The player is a servant who must click to drop blocks. NPCs yell orders in Chinese. If the player is too slow, NPCs die. All NPCs dead = game over. A demon periodically forces the player to gamble.

### Step 2: Execute the implementation steps in order

Go to the `TAPTAP/` folder. Execute each STEP file **in numerical order** (01 through 10). Each file is a self-contained instruction with:

- **Task**: What to build
- **Code**: Complete Lua code to create or modify
- **Verification**: How to test that it works

After each step, the game should compile and run. Test before moving to the next step.

| Step | Feature | Creates |
|------|---------|---------|
| [STEP_01](TAPTAP/STEP_01_DEMAND_SYSTEM.md) | NPC demand system | `demand.lua` |
| [STEP_02](TAPTAP/STEP_02_DIALOGUE_SYSTEM.md) | Chinese dialogue + personality | `dialogue.lua` |
| [STEP_03](TAPTAP/STEP_03_INTEGRATE_DEMAND.md) | Wire demands into game loop | modify main |
| [STEP_04](TAPTAP/STEP_04_NPC_SURVIVAL.md) | Hunger/cold death, tutorial protection | modify npc.lua |
| [STEP_05](TAPTAP/STEP_05_HUD_DEMANDS.md) | HUD demand list + death banner | modify HUD |
| [STEP_06](TAPTAP/STEP_06_UPGRADE_SYSTEM.md) | Drop multiplier 1→3→6→12→24 | `upgrade.lua` |
| [STEP_07](TAPTAP/STEP_07_CLICK_JUICE.md) | Click feedback effects | modify main |
| [STEP_08](TAPTAP/STEP_08_SPEECH_BUBBLES.md) | Chinese speech bubbles + progress bars | modify rendering |
| [STEP_09](TAPTAP/STEP_09_GAMBLING_SYSTEM.md) | Demon + gambling + disasters | `gambling.lua` |
| [STEP_10](TAPTAP/STEP_10_GAMEOVER.md) | Game over screen + scoring + restart | `gameover.lua` |

### Step 3: Reference the design docs if needed

The root-level `00_` through `11_` files contain the full game design rationale in Chinese. Use these if you need deeper context on any feature:

| File | Content |
|------|---------|
| `00_OVERVIEW.md` | Game vision, core fantasy, target experience |
| `01_CORE_LOOP.md` | Demand→supply→build cycle, 4 game phases |
| `02_NPC_DEMAND_SYSTEM.md` | Demand data structures, generation rules, personality weights |
| `03_NPC_DIALOGUE_CN.md` | All Chinese dialogue pools (100+ lines), tone guide |
| `04_PLAYER_DROPPING.md` | Drop mechanics, upgrade system, click juice, spatial strategy |
| `05_PROGRESSION.md` | Phase timeline, difficulty curve, template unlock schedule |
| `06_DEMON_GAMBLING.md` | 4 mini-games with presentation timelines, rewards, disasters |
| `07_SURVIVAL_PRESSURE.md` | Hunger/temperature/stamina parameters, death flow |
| `08_UI_HUD.md` | Screen layout, urgency hierarchy, multi-material display |
| `09_GAME_OVER_AND_REPLAY.md` | Scoring formula, NPC rating, achievements, difficulty modifiers |
| `10_FTUE_TUTORIAL.md` | 5-step natural tutorial, protection period |
| `11_IMPLEMENTATION_DELTA.md` | V1/V2 milestones, file change list, test checklist |

---

## Quick Reference

```
Game type:        Arcade colony-service (10-15 min sessions)
Language:         Chinese (NPC dialogue, UI, ratings)
Engine:           UrhoX (TapTap Maker)
NPC logic:        Pure Lua (engine-independent)
Max NPCs:         10
Grid:             96x96 voxels
Day/night cycle:  300 seconds
Hunger death:     ~90 seconds without food
Freeze death:     ~45 seconds at night without shelter
First demon:      3 minutes
Drop upgrade:     1 → 3 → 6 → 12 → 24 blocks per click
```

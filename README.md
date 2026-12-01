<div align="center">

<img src="docs/assets/Catnap_logo.png" alt="Catnap Logo" width="320" />

**A 2D roguelite dungeon-crawler about a foster cat battling dream-world enemies to find their furr-ever home.**

![Engine: Godot 4](https://img.shields.io/badge/Engine-Godot%204-478CBF?logo=godotengine&logoColor=white)
![Language: GDScript](https://img.shields.io/badge/Language-GDScript-478CBF)
![Testing: GUT](https://img.shields.io/badge/Testing-GUT%20Automated-2EA44F)
![Status: Blueprint Complete](https://img.shields.io/badge/Status-Spring%202027%20Implementation-E56B1F)

*Computer Science Senior Capstone — Wichita State University (School of Computing)*  
[View Semester 2 Task Board](https://github.com/TraceKes/Catnap/projects) · [Browse Backlog Issues](https://github.com/TraceKes/Catnap/issues)

</div>

---

## What is Catnap?

Traditional roguelite/dungeon-crawlers often deter younger and casual players with grim, punishing themes and daunting stat screens, while cozier titles frequently strip away mechanical depth that traditional fans adore. **Catnap** bridges that gap by pairing a lighter themed feline premise with responsive action combat and a data-driven item synergy engine.

<p align="center">
  <img src="docs/assets/CatnapMCConcept.png" alt="Catnap Main Character Concept Art" width="220" />
</p>

- **Dual-Phase Roguelite Loop:** Clear dream-world dungeon branches to collect items and alter your abilities, then wake up to defend your foster home from enemy waves.
- **Distinct Feline Combat Kit:** Normalized 8-way movement paired with **Swipe**, **Hairball**, **Grooming** (accelerate Hairball charge and trigger grooming modifiers), **Pounce**, and passive **Purr Traits**.
- **5-Slot Sequential Item Stacking:** Pick up, inspect, and swap items in a pauseable `TAB` inventory with plain-English tooltips and live post-modifier stats.
- **Family-Safe:** Offline single-player with zero microtransactions, zero unmoderated chat, and zero personal data collection.

## Gameplay Systems

### Combat Kit

| Ability | Input | Mechanics |
| :--- | :---: | :--- |
| **Swipe** | `LMB` | Quick, frontal melee attack. |
| **Hairball** | `RMB` | Ranged projectile, tied to a slowly charging resource meter. |
| **Grooming** | `Shift` *(Hold)* | Channeling ability that accelerates Hairball's charge rate and triggers equipped grooming-modifier items. |
| **Pounce** | `E` | Targeted leap toward the cursor that deals splash damage and knockback on landing. |

All abilities can be affected by equipped items to strengthen their stats or change how they're used.

### Purr Traits *(Starting Passives)*

At the start of each run, players choose a **Purr Trait** that rewards a distinct playstyle. Meeting the trait's combat condition activates the passive **Purr** state, applying baseline stat modifiers through `StatResolver.gd`:

| Example Trait | Purr Trigger | Purr Effect |
| :--- | :--- | :--- |
| **Frisky**<br>*(Mobility)* | **Purr** while `> 3` enemies are nearby. | `+20%` movement speed and `+15%` Swipe attack speed while **purring**. |
| **Scrappy**<br>*(Resilience)* | **Purr** while below `50%` max HP. | `+25%` Swipe & Pounce damage and `+15%` damage reduction. |
| **Plotting**<br>*(Setup)* | Purr while **Grooming** (`Shift`). | Purring for `1.5 s` empowers **Hairball**, dealing `+35%` bonus damage. |

### Example Items & Synergy Stacking

Players carry up to **5 items** at once (inspectable anytime via the pauseable `TAB` inventory). `StatResolver.gd` resolves modifiers so that combinations compound into distinct builds:

- **Catnip Sprig** *(Grooming Modifier):* While Grooming, pulses a small knockback ring around the cat and boosts Hairball charge speed by `+25%`.
- **Sardine Oil** *(Hairball Modifier):* Increases Hairball projectile size and damage by `+30%`.
- **Scratching Post Shard** *(Swipe Modifier):* Widens the Swipe arc and adds `+15%` melee damage per hit.
- **Tin Foil Ball** *(Mobility Modifier):* Grants a brief burst of movement speed after landing an ability.

> **Example Synergy:** Equipping **Catnip Sprig** + **Sardine Oil** + **Plotting** turns Grooming from a vulnerable downtime channel into a defensive tool that empowers sniping with rapidly charging, oversized Hairballs.
> 
---

## Engineering & Architecture

<p align="center">
  <img src="docs/assets/SysArchitecture.png" alt="Catnap System Architecture Diagram" width="750" />
</p>

- **Event-Driven 3-Layer Architecture:** Simulation logic, UI overlays (`PlayerHud.tscn`, `InventoryUI.tscn`), and scene management communicate through `EventBus.gd`, preventing tight coupling.
- **Data-Driven JSON Pipeline:** All items, enemies, traits, and abilities are externalized into read-only JSON schemas (`items.json`, `enemies.json`, `traits.json`, `abilities.json`) parsed by `DataManager.gd` into O(1) RAM dictionaries at launch.
- **Sequential Modifier Engine:** `StatResolver.gd` resolves float-precision item multipliers sequentially without overwriting prior effects.
- **3-File Local Save Isolation:** Run state (`active_run.json`), meta-progression (`meta_save.json`), and user preferences (`settings.cfg`) are stored separately in `user://` with optional Steam Cloud sync—ensuring permadeath resets never corrupt long-term unlocks or settings.

### Verification, Benchmarks & Validation

| Target | Specification | Verification Method |
| :--- | :--- | :--- |
| **Data Boot Load (`NFR-DATA-01`)** | Parse all JSON schemas into RAM in `< 1.0 s` | Automated 10-launch benchmark on reference hardware |
| **State Transition (`NFR-PERF-01`)** | Serialize run and swap scenes in `< 1.5 s` | 20 timed transitions on lowest-spec reference laptop |
| **Combat Stacking (`NFR-PERF-02`)** | Resolve full 5-slot modifier math in `< 1 ms`/event | Godot profiler across 1,000 combat events |
| **Automated Regression Suite** | Unit & integration coverage across core mechanics | **GUT (Godot Unit Test)** gates on PRs into `dev` |
| **Human Playtesting** | Usability, build depth, and WCAG $\ge 3:1$ contrast | Structured cohorts: `VAL-01` (newcomers), `VAL-02` (veterans), `VAL-03` (accessibility/colorblind) |

---

## Project Status & Semester 2 Roadmap

**Current Phase:** Semester 1 Design, SRS, Architecture & Production Backlog Complete (Fall 2026).  
Full-scale feature implementation begins **January 2027** across **8 two-week sprints (54 tickets / 490 estimated hours)**:

| Milestone | Sprints | Target Window | Key Deliverables |
| :--- | :---: | :--- | :--- |
| **M2: Foundation & Core Combat** | S1–S2 | Jan–Feb 2027 | Autoloads, `DataManager.gd`, GUT harness, 8-way movement, Swipe, Hairball, `EnemyBase.gd`, HUD health bar |
| **M3: Data, Inventory & HUD** | S3–S4 | Feb–Mar 2027 | `StatResolver.gd`, 5-slot `InventoryComponent.gd`, Grooming, Purr Traits, file save I/O, `InventoryUI.tscn` |
| **M4: Game Loop & MVP Freeze** | S5–S6 | Mar–Apr 2027 | Permadeath shelter reset, Pirate Fish floor & Captain miniboss, Waking arena, Week 12 asset freeze, `VAL-01` |
| **M5: Polish, Accessibility & Release** | S7–S8 | Apr–May 2027 | Keybind remapping, High Contrast mode, local co-op, Steam Cloud export, `VAL-02`/`VAL-03`, Final EOH Demo |

---

## Team

Developed for **Senior Design Project 1 & 2** (Advisor: **Cody Farlow**, Wichita State University):

| Member | Role | Primary Ownership |
| :--- | :--- | :--- |
| **Trace Kesinger** | **Team Lead & Gameplay Engineer** | Core architecture (`EventBus.gd`, `GamePhaseManager.gd`), `StatResolver.gd`, enemy & miniboss AI, level flow, profiling, desktop/Steam export |
| **Muazar Mohammed** | **Data Systems & QA Lead** | `DataManager.gd`, JSON schemas & balancing, file save I/O, `InventoryComponent.gd`, GUT automated test suite, `VAL-01`–`VAL-03` validation |
| **Ricardo Hernandez-Herrer** | **Combat & UI/UX Engineer** | `PlayerFSM.gd`, movement & combat abilities, all HUD & menu scenes, asset integration, accessibility UI, co-op camera |

---

## Licensing & Attribution

- **Engine:** Built with the MIT-licensed [Godot Engine](https://godotengine.org/license/).
- **Assets:** Uses original contributor artwork and pre-vetted CC0 assets (full attribution maintained in-game and in the repository credits).

Thank you to Team Trains for valuable feedback :)

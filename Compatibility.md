# Mod Compatibility & Benchmarks

## 1. Performance Benchmarks

**Rim Smart Framework** uses zero tick polling (`Tick()`, `TickRare()`, `CompTick()`, and `IsHashIntervalTick()` are never used). State updates happen only on game events, and heavy evaluations (such as cover search) are capped at **3 per tick** (`Arbiter.MaxHeavyEvaluationsPerTick = 3`).

### Measured In-Game Overhead
Tested in RimWorld 1.6 with **110 colonists** on a single map followed by a **90-raider raid**:

| Scenario | Measured Mod Self-Time | Notes |
| :--- | :--- | :--- |
| **Normal Working Colony (110 Colonists)** | **~0.16 ms / tick** | Primarily `WorkGateFilter` predicates (`~0.65 µs` per call) using once-per-tick colony snapshots. |
| **Large Raid Combat (110 Colonists + 90 Raiders)** | **~0.30 – 0.50 ms / tick** | Bounded by `MaxHeavyEvaluationsPerTick = 3` and `ThreatMap` O(1) region cache updates. |
| **Disabled Module** | **0.00 ms / tick** | Modules turned off in Mod Settings do not apply their Harmony patch category on startup. |

---

## 2. How It Differs From Other Mods

**Rim Smart Framework** is not a combat overhaul or a hauling overhaul. Instead, it acts as a **central decision arbiter** for player-faction colonists:
* Most of the time, vanilla RimWorld chooses jobs normally.
* The framework steps in only when there is concrete physical danger (active firing lines, nearby shooters, superheated fires, severe bleeding, imminent explosions) or lightweight common-sense filtering (FIFO food, doorway clearance, proximity delegation).
* Because every decision passes through a strict **6-Tier Hierarchy** (`PlayerOrder > VanillaEmergency > Survival > VanillaNeed > Tactical > Routine`) with commitment hysteresis, subsystems do not fight each other or cause pawns to oscillate between jobs.

---

## 3. Mod Compatibility Matrix

Compatibility was verified against a 102-mod reference load order. Built-in adapters live in `Source/SmartAIFramework/Compat/` and activate automatically via one-time reflection at startup:

| Mod | Status | Integration Details |
| :--- | :--- | :--- |
| **Combat Extended (CE)** | ✅ **Built-in Adapter** (`Compat_CombatExtended`) | Hooks `Verb_LaunchProjectileCE.TryCastShot` and CE's line-of-sight check to enforce friendly-fire safety and trigger blocked-shot sidesteps using CE's projectile mechanics. |
| **Common Sense** | ✅ **Built-in Adapter** (`CommonSenseCompat`) | Detects Common Sense's clean-before-work setting and automatically disables our sanitation toil to prevent duplicate cleaning. FIFO meal scoring composes additively. |
| **Perspective Shift** | ✅ **Built-in Adapter** (`PerspectiveShiftCompat`) | Recognizes the player-controlled avatar pawn (`PerspectiveShift.State.IsAvatar`) as `DecisionTier.PlayerOrder` (`0`) and never overrides or interrupts it. |
| **Search and Destroy** | ✅ **Compatible** | Search and Destroy operates on drafted pawns; our `DetermineNextJob` postfix strictly restricts autonomous proposals to undrafted pawns. |
| **Pick Up And Haul** | ✅ **Compatible** | Tested together without errors. Carrying pawns are protected under `VanillaEmergency` rules so hauled inventory is not dropped by mid-haul interruptions. |
| **Run and Gun** | ✅ **Compatible** | Burst-shot postfixes are side-effect-only and idempotent. |
| **Vanilla Expanded Framework (VFE Core)** | ✅ **Compatible** | `TryCastShot` prefix runs at `Priority.High` and only intervenes when a shot is unsafe. |

---

## 4. Untested Mods & Known Limitations

In the interest of full transparency, the following scenarios have **not yet been directly tested** or have known design boundaries in `v1.2.0-beta`:

* **Fog of War Mods (e.g., *Real Fog of War*, *CAI 5000* Fog of War):**  
  Colonists currently evaluate nearby hostile shooters from the game's spawned pawn data (`ThreatMap`) and do not yet filter awareness through third-party Fog of War visibility masks. Support for Fog of War visibility checks may be added in a future update.
* **Save Our Ship 2 (SOS2) & Odyssey Gravship Maps:**  
  All tactical grids and threat maps are stored per-map (`MapComponent`), so multi-map and space maps should work in principle, but SOS2 space combat and Odyssey gravship travel have not been directly soak-tested yet.
* **Cell-Based Work Givers (e.g., Sowing):**  
  Work filters currently hook `WorkGiver_Scanner.HasJobOnThing` (thing-targeted jobs). Cell-targeted jobs like crop sowing are not filtered ahead of time, though a colonist walking into an active shooter's reach will still trigger `FleeAndCower` upon arrival.
* **Long-Range Shooter Flee Distance:**  
  An enemy sniper can reach up to ~40 cells while vanilla's single `FleeAndCower` job moves ~23 cells, so fleeing from extreme-range shooters may take more than one flee step.

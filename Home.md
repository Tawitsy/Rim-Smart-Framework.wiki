[![Version](https://img.shields.io/badge/version-v1.2.0--beta-orange.svg)](https://github.com/Tawitsy/Rim-Smart-Framework/releases)
[![RimWorld 1.6 & 1.7](https://img.shields.io/badge/RimWorld-1.6%20%7C%201.7-brightgreen.svg)](https://rimworldgame.com/)
[![Harmony](https://img.shields.io/badge/Dependency-Harmony-blue.svg)](https://github.com/pardeike/HarmonyRimWorld)
[![Combat Extended](https://img.shields.io/badge/Compatibility-Combat%20Extended-orange.svg)](https://github.com/CombatExtended-Continued/CombatExtended)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b.svg?logo=kofi&logoColor=white)](https://ko-fi.com/tawitsy)

![Rim Smart Framework Preview](https://raw.githubusercontent.com/Tawitsy/Rim-Smart-Framework/07dfd00cc30a64c912b595cdac9033c84b58d7eb/About/Preview.png)

<p align="center">
  🇬🇧 <a href="Home"><b>English</b></a> &nbsp;|&nbsp;
  🇹🇭 <a href="Home-TH"><b>ภาษาไทย</b></a> &nbsp;|&nbsp;
  🇨🇳 <a href="Home-ZH"><b>简体中文</b></a> &nbsp;|&nbsp;
  🇯🇵 <a href="Home-JA"><b>日本語</b></a> &nbsp;|&nbsp;
  🇰🇷 <a href="Home-KO"><b>한국어</b></a> &nbsp;|&nbsp;
  🇷🇺 <a href="Home-RU"><b>Русский</b></a>
</p>

> [!NOTE]
> **Translation & Community Contribution Notice**  
> Documentation in Chinese (`简体中文`), Japanese (`日本語`), Korean (`한국어`), and Russian (`Русский`) is translated with **AI assistance**.  
> If you find unnatural phrasing or would like to **contribute translations for other languages** (e.g., Spanish, German, French, Portuguese, Polish), please open an issue on [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues)!

---

## 📖 Documentation Navigation

| Guide | Description |
| :--- | :--- |
| ⚙️ **[Modules & Behaviors](Features)** | Detailed breakdown of the `Combat`, `Survival`, `Work`, and `Structure` modules, exact Harmony hooks, and in-game settings. |
| 🤝 **[Mod Compatibility & Benchmarks](Compatibility)** | Measured `ms/tick` benchmarks (110 colonists + 90-raider raid), built-in mod adapters (`CE`, `Common Sense`, `Perspective Shift`), and known limitations. |
| 🛠️ **[Modder API & Diagnostics](Modder-API)** | How to use the Dev-mode **`Explain pawn decisions`** inspector, declare XML hazards (`AIThreatExtension`), and call `SmartAIApi` in C#. |

---

## ⚡ Architecture Overview

**Rim Smart Framework** does not poll `Tick()`, `TickRare()`, or scan the map on timers. Instead, it acts as a **central decision arbiter (`Arbiter` & `JobDirector`)** triggered strictly by game events and natural job selection points:

```mermaid
flowchart LR
    subgraph Sensors["1. Sensors (Event Hooks)"]
        S1["SetStance / Downed / Kill"]
        S2["PostApplyDamage / DoClamor"]
        S3["StartJob / DetermineNextJob"]
    end

    subgraph Blackboard["2. Shared Blackboard (O(1))"]
        B1["TacticalGrid (short[])"]
        B2["ThreatMap & ColonyAlert"]
        B3["PawnStateTracker"]
    end

    subgraph Brain["3. Decision Pipeline"]
        M["Modules<br/>(Combat, Survival, Work, Structure)"]
        A["Arbiter<br/>• 6-Tier Priority<br/>• Hysteresis (1.25x + 10)<br/>• ≤ 3 Heavy Evals/Tick"]
        J["JobDirector<br/>(Single Job Writer)"]
    end

    Sensors -->|"Record Facts"| Blackboard
    Blackboard --> M
    M -->|"Proposal"| A
    A -->|"Approved"| J
```

---

## 🧠 6-Tier Decision Hierarchy (`DecisionTier`)

Every proposed action is ranked against a fixed 6-tier priority order. Lower tiers can never override higher tiers, preventing infinite job-swapping loops (job oscillation):

| Tier | Enum Name | Scope & Protected Actions |
| :---: | :--- | :--- |
| **`0`** | **`PlayerOrder`** | Drafted pawns, `playerForced` jobs, and `Perspective Shift` player-controlled avatars. Never overridden. |
| **`1`** | **`VanillaEmergency`** | `ExtinguishSelf`, `Flee`, `FleeAndCower`, `GotoSafeTemperature`, burning pawns, or pawns carrying an item/person. |
| **`2`** | **`Survival`** | Severe bleed-out self-triage (`SelfTriageBehavior`), escaping superheated rooms (`> 60°C`), evacuating imminent explosions. |
| **`3`** | **`VanillaNeed`** | Eating, sleeping, medical tending, rescuing downed allies, and standard firefighting. |
| **`4`** | **`Tactical`** | Blocked-shot sidestep (`1–3` cells), firing-lane yield, melee kiting (`2–4` cells), cover positioning, predator retreat. |
| **`5`** | **`Routine`** | Standard chores filtered by `WorkGateFilter` (hazard refusal, proximity delegation, room focus, FIFO meals, doorway clearance). |

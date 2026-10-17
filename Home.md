# Rim Smart Framework Wiki

Welcome to the official documentation for **Rim Smart Framework** (`v1.2.0-beta`), an event-driven decision framework for **RimWorld 1.6 & 1.7**.

---

## 🌐 Select Language / เลือกภาษา

* 🇬🇧 **[English (Default)](Home)**
* 🇹🇭 **[ภาษาไทย (Thai)](Home-TH)**
* 🇨🇳 **[简体中文 (Simplified Chinese)](Home-ZH)**
* 🇯🇵 **[日本語 (Japanese)](Home-JA)**
* 🇰🇷 **[한국어 (Korean)](Home-KO)**
* 🇷🇺 **[Русский (Russian)](Home-RU)**

> 💬 **Translation & Community Contribution Notice:**  
> Documentation in Chinese (`简体中文`), Japanese (`日本語`), Korean (`한국어`), and Russian (`Русский`) is currently translated with **AI assistance**.  
> If you spot unnatural phrasing, mistranslations, or would like to **contribute translations for other languages** (e.g., Spanish, German, French, Portuguese, Polish), please open an issue or pull request on [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues)! Your help is warmly welcomed.

---

## 📚 Documentation Index

1. **[Modules & Behaviors (`Features`)](Features)**  
   Detailed breakdown of the 4 modular categories (`Combat`, `Survival`, `Work`, `Structure`), how each behavior triggers, and what settings control them.
2. **[Mod Compatibility & Benchmarks (`Compatibility`)](Compatibility)**  
   Measured performance numbers (`ms/tick`), how the mod interacts with `Combat Extended`, `Common Sense`, `Pick Up And Haul`, `Perspective Shift`, and `Search and Destroy`, plus current known limitations.
3. **[Modder API & Diagnostics (`Modder-API`)](Modder-API)**  
   How to inspect pawn decisions in-game using Development Mode (`Explain pawn decisions`), declare hazards in XML (`AIThreatExtension`), and use `SmartAIApi` in C#.

---

## ⚡ Quick Summary: How It Works

Instead of scanning pawns or map cells every tick, **Rim Smart Framework** acts as a central arbiter for player-faction colonists:
* **Event-Driven:** Reacts only when game events occur (aiming, gunfire, damage, clamor, or job selection).
* **Single Decision Center (`Arbiter` & `JobDirector`):** Every action follows a fixed 6-tier priority order so features never conflict or cause job-swapping loops:
  1. `0. PlayerOrder` (Drafted pawns, player-forced jobs, direct control avatars)
  2. `1. VanillaEmergency` (Extinguishing self, fleeing, escaping unsafe temperatures, carrying pawns/items)
  3. `2. Survival` (Severe bleed self-triage, escaping superheated rooms, evacuating imminent explosions)
  4. `3. VanillaNeed` (Eating, sleeping, medical tending, rescuing allies, firefighting)
  5. `4. Tactical` (Friendly-fire sidestep, firing-lane yield, melee kiting, taking cover, predator retreat)
  6. `5. Routine` (Work filtered by hazard refusal, proximity delegation, room focus, FIFO meals, doorway discipline)
* **Modular & Safe:** Every module can be toggled in Mod Settings (disabling a module unpatches its Harmony category on restart). Safe to add or remove mid-save.

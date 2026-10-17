# Modules & Behaviors

**Rim Smart Framework** is organized into 4 independent modules (`Combat`, `Survival`, `Work`, `Structure`). Disabling a module in **Mod Settings** completely unpatches its `HarmonyPatchCategory` on game restart. Individual features within an enabled module can also be toggled at runtime.

---

## 1. Combat Module (`[HarmonyPatchCategory("Combat")]`)

Controls firing safety, threat awareness, and tactical movement for player colonists.

### Friendly Fire & Explosive Safety
* **Hook:** `Verb_LaunchProjectile.TryCastShot` (and `Combat Extended` projectile launch hook when CE is active).
* **Behavior:** Checks the projectile line and explosion/forced-miss radius before firing.
  * Blocks shots that would hit an allied pawn along the firing corridor.
  * Blocks explosive shots (`explosionRadius > 0`) if an ally, the shooter itself, or high-value home explosive storage (such as chemfuel tanks or mortar shells) would be caught in the blast radius.
* **Blocked-Shot Sidestep (`Sidestep`):** When a shot is blocked by an obstacle or ally, an undrafted shooter (or drafted shooter if drafted assist is enabled) searches for a clear 1–3 cell sidestep position with line of sight to the target (`75` tick cooldown).

### Muzzle Discipline (Firing-Lane Yield)
* **Hook:** `Pawn_PathFollower.TryEnterNextPathCell`.
* **Behavior:** When an undrafted colonist is about to step into an active friendly firing lane registered on `TacticalGrid`, it yields/reroutes around the shooter instead of walking directly across the barrel.

### Ranged Kiting from Melee (`Kite` / `KiteAssist`)
* **Hooks:** `Pawn_HealthTracker.PostApplyDamage` and `Pawn_PathFollower.TryEnterNextPathCell`.
* **Behavior:** When a hostile pawn closes into melee range of a ranged-equipped colonist, the colonist steps back 2–4 cells toward safer ground (`35` tick cooldown).

### Shared Threat State (`ThreatMap`), Smart Flee & Cover
* **Hooks:** `Region.DangerFor`, `SelfDefenseUtility.ShouldStartFleeing`, `Pawn_StanceTracker.SetStance`, `GenClamor.DoClamor`.
* **Behavior:**
  * Hostile shooters aiming at or firing near the colony are recorded in `ThreatMap` with their weapon range and expiration timestamp.
  * **Colonists set to *Flee* (vanilla default):** Perceive active shooters up to their weapon range via `ShouldStartFleeing` and trigger vanilla's `FleeAndCower` behavior, waiting in safety until the threat expires.
  * **Colonists set to *Attack*:** Evaluate nearby directional cover (`CoverFinder`) when targeted or under fire.
  * **Colonists set to *Ignore*:** Take no automatic flee or cover action.
  * **Danger Integration:** `Region.DangerFor` marks regions inside an active shooter's reach as `Danger.Deadly` (unless the colonist is urgently hungry or exhausted), preventing routine work, food trips, or idle wandering from walking back into active gunfire.

### Predator Alert (`PredatorRetreat`)
* **Hooks:** `Pawn_JobTracker.StartJob` and `Pawn_PathFollower.TryEnterNextPathCell` when a wild predator runs `JobDefOf.PredatorHunt` targeting an undrafted colonist.
* **Behavior:** Alerts the player and routes the targeted colonist toward safety (`600` tick cooldown).

---

## 2. Survival Module (`[HarmonyPatchCategory("Survival")]`)

Protects colonists from fatal bleeding, explosions, and superheated indoor fires.

### Bleed-Out Self-Triage (`SelfTriageBehavior`)
* **Hooks:** Pull behavior at `DetermineNextJob` and push reaction on `PostApplyDamage`.
* **Behavior:** When an undrafted colonist's estimated time to bleed out (`SurvivalUtility.TicksUntilBleedOut`) drops below a critical threshold, `DecisionTier.Survival` overrides routine work so the pawn seeks a medical rest spot or performs self-tending (if capable and enabled).

### Early Ally Rescue
* **Hook:** `WorkGiver_RescueDowned` / medical care checks (`SurvivalPatches`).
* **Behavior:** Allows capable colonists to rescue severely bleeding allies before they fully collapse on the ground.

### Blast & Turret Evacuation (`BlastEvac`)
* **Hook:** Triggered when an explosive wick starts (`CompExplosive`) or a turret/object with `AIThreatExtension` enters a pre-explosion state.
* **Behavior:** Registers the blast radius on `TacticalGrid` and immediately evacuates nearby colonists out of the blast zone.

### Superheated Room Fire Refusal (`EscapeHeat`)
* **Hook:** `Pawn_JobTracker.StartJob` for `JobDefOf.BeatFire`.
* **Behavior:** Prevents colonists from walking into enclosed superheated rooms (`> 60°C`) to beat fire when doing so would cause rapid heatstroke. If the colonist is already inside the superheated room, submits a `Survival`-tier proposal to step into the nearest safe room.

---

## 3. Work Module (`[HarmonyPatchCategory("Work")]`)

Filters routine work selection (`WorkGateFilter` on `WorkGiver_Scanner.HasJobOnThing` and routine overrides) in `< 1 µs` using cached colony snapshots.

### Hazardous Work Refusal
* **Behavior:** During active combat alerts or real environmental hazards (active firing lanes, fire, explosions, or temperatures outside the pawn's **safe** temperature range — comfortable range `±10°C`), routine non-emergency work on exposed targets is refused at the `HasJobOnThing` stage.

### Proximity Work Delegation
* **Behavior:** If another idle or nearby capable colonist is significantly closer to a routine task (`CleanFilth`, `Repair`, `Deconstruct`, `DeliverResources`), the distant colonist yields the task so the closer colonist handles it. Never delegates medical/person-targeted tasks to the patient itself.

### Room-Centric Cleaning Priority
* **Behavior:** When cleaning filth in a dirty room, colonists finish cleaning filth inside their current room before picking filth targets outside.

### Sanitation Before Cooking & Surgery
* **Behavior:** Inserts a quick local cleanup toil before starting cooking or medical bills so kitchens and hospital areas stay clean. *(Automatically disabled when `Common Sense` mod's clean-before-work setting is active to avoid duplicate work).*

### FIFO Food Consumption & Smart Seating
* **Food Optimality (`FoodUtility.FoodOptimality`):** Adds a small optimality bonus to meals closer to rotting (`CompRottable.RotProgressPct`) so colonists eat older meals first.
* **Table Search:** Penalizes overly distant tables so colonists prefer nearby dining spots.
* **Pre-Trip Preparation & Opportunistic Hauling:** Colonists check critical hunger/rest before distant jobs and can haul convenient items heading toward the same destination.

---

## 4. Structure Module (`[HarmonyPatchCategory("Structure")]`)

Prevents base layout hazards and respects colonist rest.

### Doorway Discipline
* **Behavior:** Prevents items from being placed or dropped onto door cells (`StoreUtility` / drop cell checks), keeping security doors and freezer airlocks from being held open by dropped chunks or gear.

### Builder & Deconstruction Safety
* **Behavior:** Biases wall construction standing positions toward open/accessible sides so builders avoid walling themselves into sealed 1x1 pockets, and biases deconstruction positions away from unsupported roof collapse tiles.

### Bedroom Sleeping Courtesy
* **Behavior:** During `Peace` alert state, `WorkGateFilter` skips non-urgent routine chores inside a private bedroom while its owner is asleep.

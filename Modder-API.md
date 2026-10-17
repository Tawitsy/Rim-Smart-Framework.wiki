# Modder API & In-Game Diagnostics

**Rim Smart Framework** provides built-in diagnostic tools for debugging pawn behavior and a clean API (`SmartAIFramework.API`) for external mods.

---

## 1. In-Game Diagnostics (`Explain pawn decisions`)

When testing or reporting an issue, you can inspect the exact reasoning history of any pawn without reading raw log files:

1. Enable **Development Mode** in RimWorld Options.
2. Open the **Debug Actions** menu on the top toolbar.
3. Under the **`Rim Smart Framework`** category, click **`Explain pawn decisions`**.
4. Click any pawn on the map.

A dialog window will display:
* Current job, stance, and `DecisionTier` classification.
* Active commitment window (`commitTicks` remaining and committed score).
* Active per-behavior cooldowns (`Sidestep`, `Kite`, `PredatorRetreat`, etc.).
* Current map `ColonyAlert` level (`Peace`, `Alert`, or `Combat`) and active `ThreatMap` shooter count.
* The last **16 proposals** recorded in `DecisionLog` for that pawn, including the tick, behavior ID, tier, score, outcome (`Accepted`, `Executed`, `RejectedTier`, `RejectedCommitment`, `RejectedCooldown`, `BlockedProtected`, `Vetoed`), and exact reason string.

---

## 2. XML Hazard Extension (`AIThreatExtension`)

External mods can mark custom buildings or things (such as unstable power cores, ticking bombs, or hazardous anomalies) so colonists automatically treat their radius as a tactical hazard when spawned or triggered—without writing any C# code:

```xml
<ThingDef ParentName="BuildingBase">
  <defName>CustomUnstableReactor</defName>
  <modExtensions>
    <li Class="SmartAIFramework.API.AIThreatExtension">
      <!-- Radius in cells registered on the TacticalGrid (0 = none) -->
      <hazardRadius>6.5</hazardRadius>
      <!-- 0..100 intensity; mapped to grid weight clamp(round(dangerScore / 30), 1, 4) -->
      <dangerScore>80</dangerScore>
      <avoidWhenDrafted>true</avoidWhenDrafted>
    </li>
  </modExtensions>
</ThingDef>
```

---

## 3. C# Static API (`SmartAIApi`)

Reference `SmartAIFramework.dll` in your C# project to interact with the tactical grid, danger evaluator, or utility scoring pipeline:

```csharp
using SmartAIFramework.API;
using SmartAIFramework.Data;
using SmartAIFramework.Evaluation;
using Verse;

public static class MyModIntegration
{
    public static void Example(Map map, Thing hazardThing, Pawn pawn, IntVec3 cell)
    {
        // 1. Register or clear a dynamic area hazard on the map's TacticalGrid
        SmartAIApi.RegisterHazard(hazardThing, radius: 5.0f);
        SmartAIApi.ClearHazard(hazardThing);

        // 2. Query combined tactical danger at a cell (0..100)
        float danger = SmartAIApi.GetDanger(map, cell, observer: pawn);

        // 3. Query estimated ticks until a bleeding pawn bleeds out
        int bleedTicks = SmartAIApi.TicksUntilBleedOut(pawn);

        // 4. Suppress a specific Thing from routine colonist work selection for N ticks
        SmartAIApi.SuppressTarget(hazardThing, durationTicks: 600);

        // 5. Inspect cached weapon/verb or thing profiles
        if (pawn.equipment?.PrimaryEq?.PrimaryVerb != null)
        {
            VerbProfile verbProfile = SmartAIApi.GetVerbProfile(pawn.equipment.PrimaryEq.PrimaryVerb);
        }
        ThingProfile thingProfile = SmartAIApi.GetThingProfile(hazardThing.def);

        // 6. Register a global utility score modifier
        SmartAIApi.RegisterScoreOverride(ModifyScore);
    }

    private static float ModifyScore(float utility, ActionEvalInput input)
    {
        // Customize or scale the evaluated action utility score
        return utility;
    }
}
```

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

> [!IMPORTANT]
> **🤖 AI 翻译与社区贡献说明 (AI Translation & Community Contribution)**  
> 本页面由 **AI 辅助翻译**生成。如果您发现术语不够准确、表达不够自然，或者愿意帮助改进翻译 / 贡献其他语言的翻译，非常欢迎在 [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues) 中提出建议或提交贡献！

---

## ⚡ 架构与工作原理 (Architecture Overview)

**Rim Smart Framework** (`v1.2.0-beta`) 是专为 **RimWorld 1.6 & 1.7** 设计的事件驱动型（Event-Driven）殖民者决策框架。它平时让原版游戏正常选择工作，仅在殖民者面临真实身体危险时通过**中央决策仲裁器 (`Arbiter` & `JobDirector`)** 介入：

```mermaid
flowchart LR
    subgraph Sensors["1. 事件感知 (Sensors)"]
        S1["瞄准 / 倒地 / 死亡"]
        S2["受伤 / 枪声 / 爆炸"]
        S3["开始工作 / 选择下一工作"]
    end

    subgraph Blackboard["2. 共享黑板 (O(1) 状态)"]
        B1["TacticalGrid (short[])"]
        B2["ThreatMap & 警报等级"]
        B3["PawnStateTracker"]
    end

    subgraph Brain["3. 中央决策引擎"]
        M["四大功能模块<br/>(Combat, Survival, Work, Structure)"]
        A["Arbiter 仲裁器<br/>• 6 级固定优先级<br/>• 防震荡承诺机制<br/>• 每 Tick ≤ 3 次重度计算"]
        J["JobDirector<br/>(唯一工作写入器)"]
    end

    Sensors -->|"记录事实"| Blackboard
    Blackboard --> M
    M -->|"提交提议"| A
    A -->|"批准执行"| J
```

---

## 🧠 固定 6 级优先级 (`DecisionTier`)

为了彻底防止殖民者在不同工作之间反复横跳（Job Oscillation），所有决策严格遵循以下固定优先级：

| 级别 | 枚举名称 (`DecisionTier`) | 保护范围与行为说明 |
| :---: | :--- | :--- |
| **`0`** | **`PlayerOrder`** | **玩家指令：** 征召状态、玩家强制指定的工作（`playerForced`）、或 `Perspective Shift` 控制的化身永远优先，绝不覆盖。 |
| **`1`** | **`VanillaEmergency`** | **原版紧急状态：** 扑灭自身火焰、恐慌逃跑、寻找安全温度、或正在搬运伤员/物品时绝不打断。 |
| **`2`** | **`Survival`** | **生存自救：** 严重失血时优先前往医疗床或自我包扎、撤离超高温起火房间（`> 60°C`）、躲避即将引爆的炸药或炮塔。 |
| **`3`** | **`VanillaNeed`** | **基础需求：** 进食、睡眠、医疗救治、救援倒地盟友及常规灭火。 |
| **`4`** | **`Tactical`** | **战术行动：** 友军阻挡射界时自动横移（`Sidestep`）、绕开友军枪口、远程被近战逼近时后撤（`Kite`）、寻找掩体、被野生捕食者猎杀时撤退。 |
| **`5`** | **`Routine`** | **日常工作：** 拒绝进入交火线或危险温度做常规杂务、就近委派工作、优先打扫当前房间、优先食用临期食物（FIFO）、禁止在门格丢弃物品。 |

---

## 📊 实测性能与兼容性 (Performance & Compatibility)

| 测试场景 / 兼容模组 | 结果与说明 |
| :--- | :--- |
| **110 名殖民者日常工作** | 约 **`0.16 ms / tick`**（零 Tick 轮询，仅在事件触发时运行） |
| **110 名殖民者 + 90 人袭击** | 约 **`0.30 – 0.50 ms / tick`**（重度评估每 Tick 全图上限 3 次） |
| **内置兼容适配器** | ✅ **Combat Extended (CE)**、**Common Sense**、**Perspective Shift** |
| **已测试兼容** | ✅ **Pick Up And Haul**、**Search and Destroy**、**Run and Gun**、**VFE Core** |
| **尚未直接测试 / 限制** | ⚠️ `CAI 5000`、`Save Our Ship 2`、`Odyssey` 飞船移动及 **战争迷雾 (Fog of War)** 模组（目前殖民者直接从游戏数据感知附近敌人，尚未过滤迷雾视野） |

---

* 📖 完整英文技术文档：**[English Home](Home)** | **[Modules & Behaviors](Features)** | **[Compatibility](Compatibility)** | **[Modder API](Modder-API)**

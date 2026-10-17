# Rim Smart Framework — 简体中文指南 (Chinese Guide)

> 🤖 **AI 翻译与社区贡献说明 (AI Translation & Contribution Notice):**  
> 本页面由 **AI 辅助翻译**生成。如果您发现术语不够准确、表达不够自然，或者愿意帮助改进翻译 / 贡献其他语言的翻译，非常欢迎在 [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues) 中提出建议或提交贡献！

---

## 1. 模组简介 (Overview)

**Rim Smart Framework** (`v1.2.0-beta`) 是专为 **RimWorld 1.6 & 1.7** 设计的事件驱动型（Event-Driven）殖民者决策框架。

它不会替代原版的工作分配系统，而是作为玩家派系殖民者的**中央决策仲裁器 (`Arbiter` & `JobDirector`)**：平时让原版游戏正常选择工作，仅在殖民者面临真实身体危险时介入，并提供轻量级的日常常识优化。

### 固定 6 级优先级 (`DecisionTier`)
为了彻底防止殖民者在不同行为之间反复横跳（工作震荡 / Job Oscillation），所有决策严格遵循以下固定优先级：
1. **`0. PlayerOrder`（玩家指令）：** 征召状态、玩家强制指定的工作、或 `Perspective Shift` 模组控制的化身永远优先，本模组绝不覆盖。
2. **`1. VanillaEmergency`（原版紧急状态）：** 扑灭自身火焰、逃跑、寻找安全温度、或正在搬运伤员/物品时绝不打断。
3. **`2. Survival`（生存自救）：** 严重失血时优先前往医疗床或自我包扎、撤离超高温起火房间（`> 60°C`）、躲避即将引爆的炸药或嘶嘶作响的炮塔。
4. **`3. VanillaNeed`（基础需求）：** 进食、睡眠、医疗救治、救援倒地盟友及常规灭火。
5. **`4. Tactical`（战术行动）：** 友军阻挡射界时自动横移（`Sidestep`）、绕过正在瞄准的友军枪口、远程射手被近战逼近时后撤风筝（`Kite`）、寻找掩体、以及被野生捕食者猎杀时发出警报并撤退。
6. **`5. Routine`（日常工作）：** 拒绝进入交火线或危险环境做常规杂务、将远处杂务让给更近的空闲殖民者、优先打扫当前所在房间、优先食用临期食物（FIFO）、禁止在门格上丢弃物品。

---

## 2. 性能表现与架构 (Performance)

* **零 Tick 轮询 (100% 事件驱动)：** 不使用 `Tick()` 或全图扫描，仅在实际事件（瞄准、受击、枪声、选择工作）发生时触发。重度计算（如寻找掩体）每 Tick 全图最多执行 **3 次**。
* **实测性能数据：**
  * **110 名殖民者日常工作：** 约 **`0.16 ms / tick`**
  * **110 名殖民者 + 90 人大型袭击：** 约 **`0.30 – 0.50 ms / tick`**
* **模块化开关：** 四大模块（`Combat`、`Survival`、`Work`、`Structure`）可在模组设置中独立关闭（重启游戏后生效，关闭的模块不会打任何 Harmony 补丁）。支持中途加入或移除存档。

---

## 3. 模组兼容性 (Compatibility)

* **原生内置兼容适配器：**
  * **Combat Extended (CE)：** 使用 CE 自身的弹道与视线检测来判断友军误伤并触发横移。
  * **Common Sense：** 自动检测并避免重复的工作前清扫工序。
  * **Perspective Shift：** 完全尊重玩家直接控制的角色。
* **已测试兼容：** `Pick Up And Haul`、`Search and Destroy`、`Run and Gun`、`Vanilla Expanded Framework`。
* **尚未直接测试 / 已知限制：** `CAI 5000`、`Save Our Ship 2 (SOS2)`、`Odyssey` 飞船移动以及战争迷雾（Fog of War）模组（目前殖民者仍直接读取游戏数据感知附近敌人，尚未适配战争迷雾视野遮挡）。

---

* 📖 完整英文技术文档请参见：**[English Home](Home)** | **[Modules & Behaviors](Features)** | **[Compatibility](Compatibility)** | **[Modder API](Modder-API)**

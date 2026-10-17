# Rim Smart Framework — 日本語ガイド (Japanese Guide)

> 🤖 **AI翻訳およびコミュニティ協力のお知らせ (AI Translation & Contribution Notice):**  
> このページは **AIによる自動翻訳** をベースに作成されています。不自然な表現や誤訳を見つけた場合、または他言語への翻訳にご協力いただける場合は、ぜひ [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues) までお知らせください！

---

## 1. 概要 (Overview)

**Rim Smart Framework** (`v1.2.0-beta`) は、**RimWorld 1.6 & 1.7** 向けのイベント駆動型（Event-Driven）意思決定フレームワークです。

バニラの仕事割り当てを無理に置き換えるのではなく、プレイヤー派閥の入植者のための**中央意思決定アービター (`Arbiter` & `JobDirector`)** として機能します。通常時はバニラに仕事選択を任せ、身体への実際の危険がある場合や日常の常識的なフィルタリングが必要な場面でのみ介入します。

### 6段階の固定優先度 (`DecisionTier`)
入植者が仕事と移動を繰り返してフリーズする現象（ジョブ振動 / Job Oscillation）を防ぐため、すべての判断は以下の優先順位に従います：
1. **`0. PlayerOrder`（プレイヤー命令）：** 徴兵（Draft）中のポーン、プレイヤーの強制命令（`playerForced`）、および `Perspective Shift` で操作中のポーンが常に最優先されます。
2. **`1. VanillaEmergency`（バニラ緊急行動）：** 自身の消火、逃走、安全温度への避難、人・物の運搬中は中断されません。
3. **`2. Survival`（生存行動）：** 重度の出血時の自己応急処置や医療ベッドへの移動、超高温（`> 60°C`）の火災室からの退避、爆発寸前の爆薬・タレットからの退避。
4. **`3. VanillaNeed`（基本欲求）：** 食事、睡眠、治療、味方の救助、通常の消火活動。
5. **`4. Tactical`（戦術行動）：** 味方が射線を塞いでいる際のサイドステップ（`Sidestep`）、射撃中の味方の銃口を避ける移動、近接敵からの引き撃ち（`Kite`）、遮蔽物の利用、野生の捕食者に狙われた際の警告と退避。
6. **`5. Routine`（通常作業）：** 射線や危険温度下での通常作業の拒否、近くの入植者への作業委譲、現在の部屋の清掃優先、腐敗に近い食事の優先消費（FIFO）、ドアタイルへのアイテム放置防止。

---

## 2. パフォーマンスと設計 (Performance)

* **ゼロTickポーリング（100%イベント駆動）：** 毎Tickのスキャンを行わず、ゲーム内イベント（照準、被弾、銃声、ジョブ選択）発生時のみ動作します。重い計算（遮蔽物探索など）は全マップで **1 Tickあたり最大3回** に制限されています。
* **実測ベンチマーク（RimWorld 1.6）：**
  * **入植者110人の通常作業時：** 約 **`0.16 ms / tick`**
  * **入植者110人 + 襲撃者90人の大規模戦闘時：** 約 **`0.30 – 0.50 ms / tick`**
* **モジュール設計：** `Combat`、`Survival`、`Work`、`Structure` の4モジュールはMod設定から個別に無効化可能です（再起動でHarmonyパッチ自体が未適用になります）。既存セーブへの途中導入・削除も安全です。

---

## 3. 互換性 (Compatibility)

* **専用アダプター内蔵：**
  * **Combat Extended (CE)：** CE独自の弾道・射線判定を使用して誤射防止とサイドステップを行います。
  * **Common Sense：** 作業前の重複清掃を自動で回避します。
  * **Perspective Shift：** プレイヤー操作中のアバターに干渉しません。
* **動作確認済み：** `Pick Up And Haul`、`Search and Destroy`、`Run and Gun`、`Vanilla Expanded Framework`。
* **未検証・既知の制限：** `CAI 5000`、`Save Our Ship 2 (SOS2)`、`Odyssey`、および **Fog of War（戦場の霧）系Mod**（現在、入植者はゲームデータから周囲の敵を検知するため、Fog of Warの視界制限はまだ反映されません）。

---

* 📖 詳細な英語ドキュメント：**[English Home](Home)** | **[Modules & Behaviors](Features)** | **[Compatibility](Compatibility)** | **[Modder API](Modder-API)**

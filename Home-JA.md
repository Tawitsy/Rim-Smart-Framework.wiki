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
> **🤖 AI翻訳およびコミュニティ協力のお知らせ (AI Translation & Community Contribution)**  
> このページは **AIによる自動翻訳** をベースに作成されています。不自然な表現や誤訳を見つけた場合、または他言語への翻訳にご協力いただける場合は、ぜひ [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues) までお知らせください！

---

## ⚡ アーキテクチャ概要 (Architecture Overview)

**Rim Smart Framework** (`v1.2.0-beta`) は、**RimWorld 1.6 & 1.7** 向けのイベント駆動型（Event-Driven）意思決定フレームワークです。通常時はバニラに仕事選択を任せ、身体への実際の危険がある場合や日常の常識的なフィルタリングが必要な場面でのみ **中央アービター (`Arbiter` & `JobDirector`)** が介入します：

```mermaid
flowchart LR
    subgraph Sensors["1. イベント検知 (Sensors)"]
        S1["照準 / ダウン / 死亡"]
        S2["被弾 / 銃声 / 爆発"]
        S3["ジョブ開始 / 次ジョブ決定"]
    end

    subgraph Blackboard["2. 共有ブラックボード (O(1))"]
        B1["TacticalGrid (short[])"]
        B2["ThreatMap & 警戒レベル"]
        B3["PawnStateTracker"]
    end

    subgraph Brain["3. 意思決定パイプライン"]
        M["4つのモジュール<br/>(Combat, Survival, Work, Structure)"]
        A["Arbiter<br/>• 6段階の固定優先度<br/>• 反復防止ヒステリシス<br/>• 1 Tick最大3回の重い評価"]
        J["JobDirector<br/>(唯一のジョブ書込器)"]
    end

    Sensors -->|"事実を記録"| Blackboard
    Blackboard --> M
    M -->|"提案 (Proposal)"| A
    A -->|"承認"| J
```

---

## 🧠 6段階の固定優先度 (`DecisionTier`)

入植者が仕事と移動を繰り返してフリーズする現象（Job Oscillation）を防ぐため、すべての判断は以下の優先順位に従います：

| 優先度 | 列挙名 (`DecisionTier`) | 対象と保護される行動 |
| :---: | :--- | :--- |
| **`0`** | **`PlayerOrder`** | **プレイヤー命令：** 徴兵（Draft）中、強制命令（`playerForced`）、および `Perspective Shift` で操作中のポーン。絶対に上書きされません。 |
| **`1`** | **`VanillaEmergency`** | **バニラ緊急行動：** 自身の消火、逃走、安全温度への避難、人・物の運搬中は中断されません。 |
| **`2`** | **`Survival`** | **生存行動：** 重度出血時の自己応急処置・医療ベッドへの移動、超高温（`> 60°C`）火災室からの退避、爆発寸前の爆薬・タレットからの退避。 |
| **`3`** | **`VanillaNeed`** | **基本欲求：** 食事、睡眠、治療、味方の救助、通常の消火活動。 |
| **`4`** | **`Tactical`** | **戦術行動：** 射線確保のサイドステップ（`Sidestep`）、味方の銃口回避、近接敵からの引き撃ち（`Kite`）、遮蔽物の利用、捕食者からの退避。 |
| **`5`** | **`Routine`** | **通常作業：** 危険区域での作業拒否、近くの入植者への作業委譲、現在の部屋の清掃優先、期限切れ間近の食事優先（FIFO）、ドア上の放置防止。 |

---

## 📊 パフォーマンスと互換性 (Performance & Compatibility)

| 項目 / Mod | 結果と詳細 |
| :--- | :--- |
| **入植者110人（通常作業時）** | 約 **`0.16 ms / tick`**（毎Tickのポーリングなし、イベント発生時のみ動作） |
| **入植者110人 + 襲撃者90人** | 約 **`0.30 – 0.50 ms / tick`**（重い評価は1 Tickあたり最大3回に制限） |
| **専用アダプター内蔵** | ✅ **Combat Extended (CE)**、**Common Sense**、**Perspective Shift** |
| **動作確認済み** | ✅ **Pick Up And Haul**、**Search and Destroy**、**Run and Gun**、**VFE Core** |
| **未検証・既知の制限** | ⚠️ `CAI 5000`、`Save Our Ship 2`、`Odyssey`、および **Fog of War（戦場の霧）系Mod**（現在、入植者はゲームデータから周囲の敵を検知するため、戦場の霧の視界制限はまだ反映されません） |

---

* 📖 詳細な英語ドキュメント：**[English Home](Home)** | **[Modules & Behaviors](Features)** | **[Compatibility](Compatibility)** | **[Modder API](Modder-API)**

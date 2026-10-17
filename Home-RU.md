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
> **🤖 Примечание об ИИ-переводе и участии сообщества (AI Translation & Community Contribution)**  
> Эта страница переведена с помощью **ИИ (AI)**. Если вы заметили неточности, неестественные формулировки или хотите помочь с переводом на русский или другие языки, пожалуйста, напишите об этом в [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues)!

---

## ⚡ Обзор архитектуры (Architecture Overview)

**Rim Smart Framework** (`v1.2.0-beta`) — это событийно-ориентированный (Event-Driven) фреймворк принятия решений для поселенцев игрока в **RimWorld 1.6 и 1.7**. В обычное время игра сама назначает задачи, а **центральный арбитр (`Arbiter` и `JobDirector`)** вмешивается только при реальной физической угрозе или для фильтрации рутинных задач:

```mermaid
flowchart LR
    subgraph Sensors["1. Сенсоры событий (Sensors)"]
        S1["Прицеливание / Падение / Смерть"]
        S2["Урон / Выстрелы / Взрывы"]
        S3["Старт задачи / Выбор задачи"]
    end

    subgraph Blackboard["2. Общая доска (O(1) Blackboard)"]
        B1["TacticalGrid (short[])"]
        B2["ThreatMap и уровень тревоги"]
        B3["PawnStateTracker"]
    end

    subgraph Brain["3. Конвейер решений"]
        M["4 модуля<br/>(Combat, Survival, Work, Structure)"]
        A["Arbiter (Арбитр)<br/>• 6 уровней приоритета<br/>• Защита от зацикливания<br/>• ≤ 3 тяжелых проверок/тик"]
        J["JobDirector<br/>(Единая запись задач)"]
    end

    Sensors -->|"Запись фактов"| Blackboard
    Blackboard --> M
    M -->|"Предложение (Proposal)"| A
    A -->|"Одобрено"| J
```

---

## 🧠 6 уровней приоритета (`DecisionTier`)

Чтобы поселенцы никогда не застревали в бесконечном переключении между задачами (Job Oscillation), все решения подчиняются строгой иерархии:

| Уровень | Имя (`DecisionTier`) | Описание и защищенные действия |
| :---: | :--- | :--- |
| **`0`** | **`PlayerOrder`** | **Приказы игрока:** Призванные (Drafted) пешки, принудительные задачи (`playerForced`) и персонажи под управлением `Perspective Shift`. |
| **`1`** | **`VanillaEmergency`** | **Экстренные состояния игры:** Тушение огня на себе, бегство, уход от опасной температуры или переноска раненых/предметов не прерываются. |
| **`2`** | **`Survival`** | **Выживание:** Самопомощь или поиск больничной койки при сильном кровотечении, выход из раскаленных комнат (`> 60°C`), эвакуация от взрывов. |
| **`3`** | **`VanillaNeed`** | **Базовые потребности:** Еда, сон, лечение, спасение раненых союзников и обычное тушение пожаров. |
| **`4`** | **`Tactical`** | **Тактика боя:** Шаг в сторону при перекрытии линии огня (`Sidestep`), обход стрелков со спины, отступление от ближнего боя (`Kite`), поиск укрытий, уход от хищников. |
| **`5`** | **`Routine`** | **Рутинная работа:** Отказ от работ под обстрелом и при опасной температуре, передача задач ближайшим пешкам, уборка текущей комнаты, выбор еды по сроку годности (FIFO), чистые двери. |

---

## 📊 Производительность и совместимость (Performance & Compatibility)

| Сценарий / Мод | Результат и детали |
| :--- | :--- |
| **110 поселенцев (обычная работа)** | ~**`0.16 мс / тик`** (без опроса каждый тик, работа только по событиям) |
| **110 поселенцев + рейд из 90 врагов** | ~**`0.30 – 0.50 мс / тик`** (лимит до 3 тяжелых проверок за тик) |
| **Встроенные адаптеры** | ✅ **Combat Extended (CE)**, **Common Sense**, **Perspective Shift** |
| **Проверено на совместимость** | ✅ **Pick Up And Haul**, **Search and Destroy**, **Run and Gun**, **VFE Core** |
| **Не тестировалось / Ограничения** | ⚠️ `CAI 5000`, `Save Our Ship 2`, перелеты `Odyssey` и моды на **туман войны (Fog of War)** (пешки определяют стрелков по данным игры без учета маски тумана войны) |

---

* 📖 Полная документация на английском: **[English Home](Home)** | **[Modules & Behaviors](Features)** | **[Compatibility](Compatibility)** | **[Modder API](Modder-API)**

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
> **🤖 AI 번역 및 커뮤니티 기여 안내 (AI Translation & Community Contribution)**  
> 이 문서는 **AI 번역**을 기반으로 작성되었습니다. 어색한 표현이나 오역을 발견하시거나, 번역 개선 및 다른 언어 번역에 참여하고 싶으신 분은 언제든 [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues)에 제보해 주세요!

---

## ⚡ 아키텍처 개요 (Architecture Overview)

**Rim Smart Framework** (`v1.2.0-beta`)는 **RimWorld 1.6 & 1.7**을 위한 이벤트 기반(Event-Driven) 의사결정 프레임워크입니다. 평소에는 바닐라 게임이 작업을 선택하게 두며, 실제 신체적 위험이나 상식적인 작업 필터링이 필요한 순간에만 **중앙 중재자 (`Arbiter` & `JobDirector`)**가 개입합니다:

```mermaid
flowchart LR
    subgraph Sensors["1. 이벤트 감지 (Sensors)"]
        S1["조준 / 쓰러짐 / 사망"]
        S2["피격 / 총성 / 폭발"]
        S3["작업 시작 / 다음 작업 결정"]
    end

    subgraph Blackboard["2. 공유 블랙보드 (O(1))"]
        B1["TacticalGrid (short[])"]
        B2["ThreatMap & 경보 단계"]
        B3["PawnStateTracker"]
    end

    subgraph Brain["3. 의사결정 파이프라인"]
        M["4개 모듈<br/>(Combat, Survival, Work, Structure)"]
        A["Arbiter 중재자<br/>• 6단계 고정 우선순위<br/>• 작업 진동 방지 히스테리시스<br/>• 틱당 최대 3회 무거운 연산"]
        J["JobDirector<br/>(단일 작업 기록기)"]
    end

    Sensors -->|"사실 기록"| Blackboard
    Blackboard --> M
    M -->|"제안 (Proposal)"| A
    A -->|"승인"| J
```

---

## 🧠 고정 6단계 우선순위 (`DecisionTier`)

정착민이 두 작업 사이에서 무한히 왔다 갔다 하는 현상(Job Oscillation)을 방지하기 위해 모든 결정은 고정된 6단계 우선순위를 따릅니다:

| 단계 | 열거형 이름 (`DecisionTier`) | 보호 대상 및 행동 설명 |
| :---: | :--- | :--- |
| **`0`** | **`PlayerOrder`** | **플레이어 명령:** 소집(Draft)된 정착민, 강제 지정 작업(`playerForced`), `Perspective Shift`로 조종 중인 캐릭터는 절대 개입하지 않습니다. |
| **`1`** | **`VanillaEmergency`** | **바닐라 긴급 상황:** 몸에 붙은 불 끄기, 도주, 안전 온도로 대피, 환자나 물건 운반 중인 상태는 중단시키지 않습니다. |
| **`2`** | **`Survival`** | **생존 우선:** 과다출혈 시 자가 치료 또는 의료 침대 이동, 초고온(`> 60°C`) 화재 실내 탈출, 폭발 직전의 폭탄 및 포탑 반경 회피. |
| **`3`** | **`VanillaNeed`** | **기본 욕구:** 식사, 수면, 치료, 쓰러진 동료 구조, 일반 화재 진압. |
| **`4`** | **`Tactical`** | **전술 행동:** 아군이 사선을 가릴 때 옆으로 이동(`Sidestep`), 아군 총구 앞 피하기, 근접 적 카이팅(`Kite`), 엄폐물 이동, 야생 포식자 회피. |
| **`5`** | **`Routine`** | **일상 작업:** 교전 사선 및 위험 온도 구역 작업 거부, 가까운 정착민에게 양보, 현재 방 청소 우선, 유통기한 임박 식사 우선(FIFO), 문 타일 방치 금지. |

---

## 📊 성능 및 호환성 (Performance & Compatibility)

| 측정 환경 / 호환 모드 | 결과 및 세부 내용 |
| :--- | :--- |
| **정착민 110명 일상 작업 시** | 약 **`0.16 ms / tick`** (제로 틱 폴링, 이벤트 발생 시에만 작동) |
| **정착민 110명 + 습격자 90명 전투** | 약 **`0.30 – 0.50 ms / tick`** (무거운 연산은 틱당 최대 3회로 제한) |
| **내장 호환 어댑터** | ✅ **Combat Extended (CE)**, **Common Sense**, **Perspective Shift** |
| **호환 확인 완료** | ✅ **Pick Up And Haul**, **Search and Destroy**, **Run and Gun**, **VFE Core** |
| **미검증 및 제한 사항** | ⚠️ `CAI 5000`, `Save Our Ship 2`, `Odyssey` 함선 이동 및 **전장의 안개(Fog of War) 모드** (현재 정착민은 게임 데이터를 통해 근처 적을 감지하며, 전장의 안개 시야 제한은 아직 반영되지 않습니다) |

---

* 📖 자세한 영문 문서: **[English Home](Home)** | **[Modules & Behaviors](Features)** | **[Compatibility](Compatibility)** | **[Modder API](Modder-API)**

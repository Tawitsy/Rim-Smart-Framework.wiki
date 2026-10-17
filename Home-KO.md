# Rim Smart Framework — 한국어 가이드 (Korean Guide)

> 🤖 **AI 번역 및 커뮤니티 기여 안내 (AI Translation & Contribution Notice):**  
> 이 문서는 **AI 번역**을 기반으로 작성되었습니다. 어색한 표현이나 오역을 발견하시거나, 번역 개선 및 다른 언어 번역에 참여하고 싶으신 분은 언제든 [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues)에 제보해 주세요!

---

## 1. 개요 (Overview)

**Rim Smart Framework** (`v1.2.0-beta`)는 **RimWorld 1.6 & 1.7**을 위한 이벤트 기반(Event-Driven) 정착민 의사결정 프레임워크입니다.

바닐라의 작업 시스템을 대체하는 대신 플레이어 정착민을 위한 **중앙 의사결정 중재자 (`Arbiter` & `JobDirector`)** 역할을 수행합니다. 평소에는 게임이 원래대로 작업을 선택하게 두며, 실제 신체적 위험이 발생하거나 일상적인 상식 판단이 필요한 순간에만 개입합니다.

### 고정 6단계 우선순위 (`DecisionTier`)
정착민이 두 작업 사이에서 무한히 왔다 갔다 하는 현상(작업 진동 / Job Oscillation)을 방지하기 위해 모든 결정은 고정된 6단계 우선순위를 따릅니다:
1. **`0. PlayerOrder` (플레이어 명령):** 소집(Draft)된 정착민, 플레이어가 직접 강제한 작업(`playerForced`), `Perspective Shift` 모드로 직접 조종 중인 캐릭터는 절대 간섭하지 않습니다.
2. **`1. VanillaEmergency` (바닐라 긴급 상황):** 몸에 붙은 불 끄기, 도주, 안전 온도로 대피, 환자나 물건을 운반 중인 상태는 중단시키지 않습니다.
3. **`2. Survival` (생존 우선):** 과다출혈 시 자가 치료 또는 의료 침대 이동, 초고온(`> 60°C`) 화재 실내 탈출, 폭발 직전의 폭탄 및 포탑 반경 회피.
4. **`3. VanillaNeed` (기본 욕구):** 식사, 수면, 치료, 쓰러진 동료 구조, 일반 화재 진압.
5. **`4. Tactical` (전술 행동):** 아군이 사선을 가릴 때 옆으로 이동(`Sidestep`), 사격 중인 아군 총구 앞 피하기, 근접 적 접근 시 카이팅(`Kite`), 엄폐물 이동, 야생 포식자 사냥 감지 시 경고 및 대피.
6. **`5. Routine` (일상 작업):** 교전 사선이나 위험 온도 구역의 일반 작업 거부, 더 가까운 정착민에게 작업 양보, 현재 방 청소 우선 완료, 유통기한이 임박한 식사 우선 섭취(FIFO), 문 타일에 아이템 방치 금지.

---

## 2. 성능 및 설계 (Performance)

* **제로 틱 폴링 (100% 이벤트 기반):** 매 틱마다 맵이나 폰을 스캔하지 않고 실제 이벤트(조준, 피격, 총성, 작업 선택)가 발생할 때만 작동합니다. 무거운 연산(엄폐물 탐색 등)은 틱당 최대 **3회**로 제한됩니다.
* **인게임 벤치마크 측정치:**
  * **정착민 110명 일상 작업 시:** 약 **`0.16 ms / tick`**
  * **정착민 110명 + 습격자 90명 대규모 전투 시:** 약 **`0.30 – 0.50 ms / tick`**
* **모듈형 구조:** `Combat`, `Survival`, `Work`, `Structure` 각 모듈은 모드 설정에서 개별적으로 끌 수 있으며(재시작 필요), 꺼진 모듈은 Harmony 패치를 전혀 적용하지 않습니다. 세이브 도중 추가 및 제거가 안전합니다.

---

## 3. 모드 호환성 (Compatibility)

* **내장 호환 어댑터:**
  * **Combat Extended (CE):** CE 자체 탄도 및 사선 계산을 사용하여 아군 오사를 방지하고 사선 확보 이동을 수행합니다.
  * **Common Sense:** 작업 전 청소 기능이 중복 실행되지 않도록 자동 연동됩니다.
  * **Perspective Shift:** 플레이어가 직접 조종하는 아바타를 건드리지 않습니다.
* **호환 확인 완료:** `Pick Up And Haul`, `Search and Destroy`, `Run and Gun`, `Vanilla Expanded Framework`.
* **미검증 및 알려진 제한 사항:** `CAI 5000`, `Save Our Ship 2 (SOS2)`, `Odyssey` 함선 비행 및 **전장의 안개(Fog of War) 모드**(현재 정착민은 게임 데이터를 통해 근처 적을 감지하며, 전장의 안개 모드의 시야 제한은 아직 반영되지 않습니다).

---

* 📖 자세한 영문 문서: **[English Home](Home)** | **[Modules & Behaviors](Features)** | **[Compatibility](Compatibility)** | **[Modder API](Modder-API)**

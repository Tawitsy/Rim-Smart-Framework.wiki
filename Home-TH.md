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

> [!NOTE]
> **สถานะเวอร์ชัน (`v1.2.0-beta`):** ผ่านการทดสอบในเกมแล้ว แต่ยังอยู่ในช่วงรวบรวม Feedback หากพบปัญหาหรือบัค สามารถแจ้งได้ที่หน้า [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues) ครับ

---

## ⚡ ภาพรวมการทำงาน (System Overview)

**Rim Smart Framework** ทำหน้าที่เป็น **"ตัวตัดสินใจกลาง (`Arbiter` & `JobDirector`)"** ให้กับ Pawn ฝั่งผู้เล่น โดยไม่ใช้การสแกนทุก Tick (Zero Tick Polling) ปกติจะปล่อยให้ตัวเกมเลือกงานตามเดิม และจะเข้าไปแทรกเฉพาะเมื่อมีอันตรายต่อร่างกายจริง หรือช่วยคัดกรองงานพื้นฐานให้มีเหตุผลขึ้น:

```mermaid
flowchart LR
    subgraph Sensors["1. Sensors (ดักจับเหตุการณ์จริง)"]
        S1["เล็งยิง / ล้ม / ตาย"]
        S2["โดนโจมตี / เสียงปืน / ระเบิด"]
        S3["เริ่มงาน / เลือกงานถัดไป"]
    end

    subgraph Blackboard["2. Blackboard (ข้อมูลกลาง O(1))"]
        B1["TacticalGrid (short[])"]
        B2["ThreatMap & ColonyAlert"]
        B3["PawnStateTracker"]
    end

    subgraph Brain["3. สมองตัดสินใจกลาง"]
        M["4 โมดูลหลัก<br/>(Combat, Survival, Work, Structure)"]
        A["Arbiter<br/>• จัดลำดับ 6 ขั้น<br/>• Hysteresis กันสลับงาน<br/>• จำกัด ≤ 3 ครั้ง/Tick"]
        J["JobDirector<br/>(ผู้เขียนงานเพียงจุดเดียว)"]
    end

    Sensors -->|"บันทึกสถานะ"| Blackboard
    Blackboard --> M
    M -->|"ส่งข้อเสนอ (Proposal)"| A
    A -->|"อนุมัติ"| J
```

---

## 🧠 ลำดับความสำคัญตายตัว 6 ระดับ (`DecisionTier`)

เพื่อป้องกันไม่ให้ระบบสั่งงานสวนกันเองจน Pawn ยืนงงหรือสลับงานไปมา (Job Oscillation) ทุกการตัดสินใจจะเรียงลำดับความสำคัญตายตัวดังนี้:

| ลำดับ | ชื่อระดับ (`DecisionTier`) | รายละเอียดและการคุ้มครอง |
| :---: | :--- | :--- |
| **`0`** | **`PlayerOrder`** | **คำสั่งผู้เล่น:** Pawn ที่ถูก Draft, งานที่ผู้เล่นบังคับเอง (`playerForced`), หรือตัวละครที่บังคับผ่านม็อด `Perspective Shift` จะชนะเสมอ |
| **`1`** | **`VanillaEmergency`** | **เหตุฉุกเฉินของเกม:** การดับไฟบนตัวเอง, วิ่งหนีตาย, หนีอุณหภูมิอันตราย, หรือกำลังแบกคน/ของอยู่ จะไม่ถูกขัดจังหวะ |
| **`2`** | **`Survival`** | **การเอาชีวิตรอด:** ห้ามเลือดตัวเองเมื่อเลือดไหลใกล้หมดตัว, ออกจากห้องไฟไหม้ที่ร้อนจัด (`> 60°C`), และหนีรัศมีระเบิด/ป้อมปืนที่กำลังจะระเบิด |
| **`3`** | **`VanillaNeed`** | **ความต้องการพื้นฐาน:** กินข้าว, นอนพัก, รักษาพยาบาล, ช่วยชีวิตเพื่อนที่ล้ม, และดับไฟปกติ |
| **`4`** | **`Tactical`** | **ยุทธวิธีการรบ:** ขยับหลบเมื่อเพื่อนบังแนวยิง (`Sidestep`), เดินอ้อมหลังเพื่อนที่เล็งปืน, ถอยยิงเมื่อศัตรูประชิด (`Kite`), หาที่กำบัง, หนีสัตว์นักล่า |
| **`5`** | **`Routine`** | **งานทั่วไป:** ปฏิเสธงานในจุดอันตรายจริง, แบ่งงานให้คนใกล้ทำ, ทำความสะอาดห้องตัวเองก่อน, กินอาหารใกล้หมดอายุก่อน (FIFO), ไม่วางของขวางประตู |

---

## ⚙️ รายละเอียดทั้ง 4 โมดูล (เปิด-ปิดแยกได้ใน Settings)

> [!TIP]
> โมดูลไหนไม่ต้องการใช้งาน สามารถกดปิดใน **Mod Settings** ได้เลย (เมื่อรีสตาร์ทเกม โมดูลที่ปิดจะไม่ทำการ Patch โค้ดใดๆ เข้าสู่เกม)

| โมดูล | ฟีเจอร์หลัก |
| :--- | :--- |
| **1. Combat** | • **Friendly Fire & Explosive Safety:** หยุดยิงหรือขยับหลบ 1–3 ช่องเมื่อเพื่อนขวางแนวยิง และระงับการยิงระเบิดหากจะโดนเพื่อนหรือถังเชื้อเพลิงในบ้าน<br/>• **Smart Flee & Cover (`ThreatMap`):** จดจำศัตรูที่เล็งหรือยิงเข้ามา Pawn ที่ตั้งเป็น *Flee* จะหนีเข้าที่ปลอดภัยและไม่เดินกลับเข้าไปทำงานในระยะยิง ส่วน Pawn ที่ตั้งเป็น *Attack* จะหาที่กำบังและถอยยิง<br/>• **Muzzle Discipline & Melee Kiting:** เดินอ้อมหลังเพื่อนที่เล็งปืน และถอยร่น 2–4 ช่องเมื่อศัตรูประชิดตัว |
| **2. Survival** | • **Bleed-Out Self-Triage:** หยุดงานทั่วไปเพื่อไปเตียงพยาบาลหรือพันแผลตัวเองเมื่อเลือดไหลหนักใกล้หมดสติ<br/>• **Early Rescue:** ช่วยแบกเพื่อนที่เสียเลือดหนักเข้าเตียงก่อนที่จะสลบคาพื้น<br/>• **Superheated Room & Blast Safety:** ปฏิเสธการเข้าไปตบไฟมือเปล่าในห้องปิดที่ร้อนเกิน `60°C` และวิ่งหนีรัศมีระเบิด |
| **3. Work** | • **Hazardous Work Refusal:** ปฏิเสธงานทั่วไปเฉพาะเมื่อมีอันตรายจริง (แนวยิงปืน, ไฟ, ระเบิด, หรืออุณหภูมิอยู่นอกช่วงปลอดภัย `±10°C` จากช่วงสบาย)<br/>• **Proximity Delegation & Room Focus:** ให้คนที่อยู่ใกล้ทำแทน และทำความสะอาดห้องปัจจุบันให้เสร็จก่อน<br/>• **FIFO Food & Sanitation:** เลือกกินอาหารที่ใกล้เน่าเสียก่อน และทำความสะอาดคราบสกปรกก่อนทำอาหารหรือผ่าตัด |
| **4. Structure** | • **Doorway Discipline:** ป้องกันไม่ให้ไอเทมหรือหินที่ขุดตกลงบนช่องประตู<br/>• **Builder Safety & Sleeping Courtesy:** ยืนสร้างกำแพงฝั่งที่เปิดโล่งไม่ขังตัวเอง และหลีกเลี่ยงการทำงานไม่ด่วนในห้องนอนเพื่อนที่หลับอยู่ |

---

## 📊 ประสิทธิภาพและความเข้ากันได้ (Performance & Compatibility)

* **ผลทดสอบในเกมจริง (110 Colonists + Raid 90 ตัว บนแมพเดียว):**
  * ช่วงทำงานปกติ: ใช้เวลาประมาณ **`~0.16 ms / tick`**
  * ช่วง Raid ใหญ่: ใช้เวลาประมาณ **`~0.30 – 0.50 ms / tick`** (จำกัดการคำนวณหนักไม่เกิน 3 ครั้งต่อ Tick)
* **ความเข้ากันได้ (Compatibility):**
  * ✅ มี Adapter รองรับโดยตรง: **Combat Extended (CE)**, **Common Sense**, **Perspective Shift**
  * ✅ ทดสอบร่วมกันแล้วไม่มีปัญหา: **Pick Up And Haul**, **Search and Destroy**, **Run and Gun**, **VFE Core**
  * ⚠️ **ยังไม่ได้ทดสอบโดยตรง / ข้อจำกัดปัจจุบัน:** `CAI 5000`, `Save Our Ship 2 (SOS2)`, การบินยาน `Odyssey`, และม็อด `Fog of War` (ปัจจุบัน Pawn ยังรับรู้ศัตรูจากข้อมูลเกมโดยยังไม่ผ่านม่านหมอกของม็อด Fog of War)

---

## 🤝 ร่วมแปลภาษาและพัฒนา (Community Translations)
เอกสารภาษาอื่นๆ (`简体中文`, `日本語`, `한국어`, `Русский`) แปลเบื้องต้นด้วย AI หากต้องการช่วยปรับปรุงคำแปล หรือช่วยแปลเป็นภาษาอื่นๆ เพิ่มเติม สามารถแจ้งได้ที่ [GitHub Issues](https://github.com/Tawitsy/Rim-Smart-Framework/issues) ได้เลยครับ!

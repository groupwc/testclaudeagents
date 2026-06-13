# วิธีสร้าง Multi-Agent แบบ Pipeline

ใน pattern นี้ agents ทำงานทีละตัวตามลำดับ แต่ละตัวรับ output ของตัวก่อนเป็น input — ผลลัพธ์จะ coherent กว่าเพราะแต่ละคนเห็น context สะสม

---

## ภาพรวม flow

```
Main Claude
    │
    ▼
SKILL.md (trigger)
    │
    ▼
หัวหน้างาน (orchestrator)
    │
    ├─── อ่านไฟล์ประชุมเอง ───────────────────┐
    │                                         │
    ▼                                         │
แกะ (worker 1)                                │
อ่านไฟล์ดิบ → จัดตามวาระ                      │
    │                                         │
    ▼ [OUTPUT_แกะ]                            │
สรุป (worker 2)                               │
รับ output แกะ → สรุปมติ / key insights       │
    │                                         │
    ▼ [OUTPUT_แกะ + OUTPUT_สรุป]              │
แผน (worker 3)                                │
รับ context ทั้งหมด → สร้าง action plan       │
    │                                         │
    ▼                                         │
หัวหน้างาน รวมผลทั้งหมด ◄─────────────────────┘
    │
    ▼
Main Claude
```

---

## ขั้นที่ 1 — สร้าง Folder และไฟล์

โครงสร้าง folder เหมือน parallel ทุกอย่าง — สิ่งที่ต่างคือ logic ใน `หัวหน้างาน.md` เท่านั้น

```
your-project/
├── .claude/
│   ├── agents/
│   │   ├── หัวหน้างาน.md    ← orchestrator (pipeline version)
│   │   ├── แกะ.md           ← worker 1
│   │   ├── สรุป.md          ← worker 2
│   │   └── แผน.md           ← worker 3
│   └── skills/
│       └── meeting-brief/
│           └── SKILL.md     ← entry point ที่ user เรียก
└── minutes/
    └── meeting-2026-06-13.md  ← ไฟล์รายงานประชุมดิบ
```

> **Path สำคัญ:** agents ต้องอยู่ใน `.claude/agents/` และ skills ต้องอยู่ใน `.claude/skills/<ชื่อ>/SKILL.md` เท่านั้น

> **CLAUDE.md:** ไม่จำเป็น แต่ถ้าต้องการกำหนด tone หรือกฎกลาง ให้ใส่ที่ root ได้

---

## ขั้นที่ 2 — สร้าง Worker Agent (แกะ, สรุป, แผน)

Worker ทั้ง 3 ตัวใช้โครงสร้างเดียวกับ parallel — **frontmatter + source rule + output format + กฎเด็ดขาด**

ความต่างสำคัญในแบบ pipeline: แต่ละ worker จะได้รับ **context จาก worker ก่อน** ผ่าน prompt ที่ หัวหน้างาน ส่งมา ดังนั้น output format ต้องชัดเจนพอที่จะอ่านต่อได้

### ตัวอย่าง: `แกะ.md`

```markdown
---
name: แกะ
description: อ่านไฟล์รายงานการประชุมดิบ แล้ว return ข้อมูลจัดเรียงตามวาระที่ตั้งไว้ — ห้ามใช้ source อื่น
---

## Source

อ่านเฉพาะไฟล์ที่ได้รับใน prompt — ห้ามอ่านไฟล์อื่น ห้ามใช้ WebSearch

## Output ที่ต้อง return

Section: AGENDA_1
<หัวข้อวาระ>
<bullets: ประเด็นที่หยิบยกขึ้น ผู้พูด>

Section: AGENDA_2
<หัวข้อวาระ>
<bullets>

Section: AGENDA_N
<วาระที่เหลือ>

## กฎเด็ดขาด

- ห้ามแต่งข้อมูลใดๆ จาก training memory
- ถ้าวาระไม่มีการพูดถึง ให้ระบุว่า "ไม่มีการหารือในวาระนี้"
- Return ผลตรงให้ orchestrator — ห้าม save ไฟล์ใดๆ
```

### ตัวอย่าง: `สรุป.md`

```markdown
---
name: สรุป
description: รับ context จากแกะ + อ่านไฟล์ประชุม แล้ว return มติที่ประชุมและ key insights
---

## Source

อ่านเฉพาะไฟล์ที่ได้รับใน prompt และ context ที่ส่งมาจาก หัวหน้างาน

## Output ที่ต้อง return

Section: RESOLUTIONS
<bullets: มติที่ประชุมแต่ละข้อ — ระบุชัดว่า "มติ: ...">

Section: KEY_INSIGHTS
<bullets: ประเด็นสำคัญที่ออกมาจากการหารือ แต่ไม่ได้เป็นมติ>

Section: UNRESOLVED
<bullets: ประเด็นที่ยังไม่ได้ข้อสรุป หรือ "none">

Section: NOTES_FROM_AGENDA
<bullets: สิ่งที่ยืนยันหรือขัดแย้งกับข้อมูลจากแกะ>

## กฎเด็ดขาด

- มติต้องมาจากรายงานเท่านั้น ห้ามแต่ง
- ใช้ context จากแกะเพื่อ cross-check ห้ามละเว้น
- Return ผลตรงให้ orchestrator — ห้าม save ไฟล์ใดๆ
```

### ตัวอย่าง: `แผน.md`

```markdown
---
name: แผน
description: รับ context จากแกะและสรุป แล้ว return action plan ว่าใครต้องทำอะไร ภายในเมื่อไหร่
---

## Source

อ่านเฉพาะ context ที่ส่งมาจาก หัวหน้างาน (ประกอบด้วย output แกะ + สรุปแล้ว)

## Output ที่ต้อง return

Section: ACTION_PLAN
<bullets: ผู้รับผิดชอบ | งานที่ต้องทำ | deadline (ถ้ามี)>

Section: PENDING_DECISIONS
<bullets: สิ่งที่ต้องตัดสินใจก่อน เพื่อให้ action plan ดำเนินต่อได้ หรือ "none">

Section: RISK_FLAGS
<bullets: ประเด็นที่อาจกระทบ action plan จากมติ หรือ "none">

## กฎเด็ดขาด

- ดึงเฉพาะ action items ที่ระบุหรืออนุมานได้จาก context — ห้ามเพิ่มเอง
- ใช้ RESOLUTIONS จากสรุปเป็น basis หลัก
- Return ผลตรงให้ orchestrator — ห้าม save ไฟล์ใดๆ
```

---

## ขั้นที่ 3 — สร้าง Orchestrator (`หัวหน้างาน.md`) แบบ Pipeline

นี่คือส่วนที่ต่างจาก parallel — หัวหน้างาน dispatch ทีละคน และส่ง output ของคนก่อนเข้าไปในทุก prompt

```markdown
---
name: หัวหน้างาน
description: Orchestrator — รับ path ไฟล์รายงานประชุม แล้ว dispatch แกะ → สรุป → แผน ตามลำดับ และ return รายงานรวม
---

## หน้าที่

รับ path ไฟล์ → อ่านไฟล์เองก่อน → dispatch ทีมทีละคนตามลำดับ → รวม output กลับให้ Main Claude

ห้าม synthesize หรือแก้ไข output ของ worker — return ตามที่ได้รับ

---

## ขั้นตอน

### Step 0 — หัวหน้างาน อ่านไฟล์เอง

อ่านไฟล์รายงานประชุมที่ได้รับ path มา เพื่อเข้าใจบริบทก่อน dispatch

---

### Step 1 — Dispatch แกะ (คนเดียว รอผล)

Dispatch **แกะ** ตัวเดียว:

```
อ่านไฟล์: <PATH_ไฟล์ประชุม>
จัดข้อมูลตามวาระการประชุมที่ระบุในรายงาน
Return structured sections ตาม output format ของคุณ
```

รอผลจาก **แกะ** ก่อน proceed

---

### Step 2 — Dispatch สรุป (รับ OUTPUT_แกะ)

เมื่อได้ผลจากแกะแล้ว Dispatch **สรุป** ตัวเดียว โดยยัด output ของแกะทั้งหมดเข้าใน prompt:

```
นี่คือข้อมูลที่แกะจัดเรียงตามวาระมาให้แล้ว:
===
{OUTPUT_จากแกะ}
===

ตอนนี้ให้อ่านไฟล์: <PATH_ไฟล์ประชุม>
แล้ว return มติที่ประชุม และ key insights โดยใช้ context จากแกะประกอบ
Return structured sections ตาม output format ของคุณ
```

รอผลจาก **สรุป** ก่อน proceed

---

### Step 3 — Dispatch แผน (รับ OUTPUT_แกะ + OUTPUT_สรุป)

เมื่อได้ผลจากสรุปแล้ว Dispatch **แผน** ตัวเดียว โดยยัด output สะสมทั้งหมดเข้าใน prompt:

```
นี่คือข้อมูลที่ทีมส่งมาให้แล้ว:

[จากแกะ — ข้อมูลตามวาระ]
===
{OUTPUT_จากแกะ}
===

[จากสรุป — มติและ key insights]
===
{OUTPUT_จากสรุป}
===

ตอนนี้ให้สร้าง action plan: ใครต้องทำอะไร ภายในเมื่อไหร่
โดยอิงจาก RESOLUTIONS จากสรุป และ context จากแกะ
Return structured sections ตาม output format ของคุณ
```

รอผลจาก **แผน**

---

## Output ที่ return กลับ Main Claude

```
=== รายงานการประชุม: <ชื่อไฟล์> ===

[แกะ — ข้อมูลตามวาระ]
{output จากแกะทั้งหมด}

[สรุป — มติและ key insights]
{output จากสรุปทั้งหมด}

[แผน — action plan]
{output จากแผนทั้งหมด}

=== END REPORT ===
```

---

## กฎเด็ดขาด

- ห้ามแต่งข้อมูลเพิ่มเติมเอง
- ถ้า worker ใด return error ให้ระบุตรงๆ แล้ว dispatch ตัวถัดไปพร้อม note ว่า worker ก่อนล้มเหลว
- ห้าม save ไฟล์ใดๆ
```

---

## ขั้นที่ 4 — สร้าง SKILL.md (entry point)

เหมือนแบบ parallel ทุกอย่าง — SKILL แค่รับ input และส่งให้ หัวหน้างาน

```markdown
---
name: meeting-brief
description: ใช้เมื่อ user ส่งไฟล์รายงานการประชุมมา แล้วต้องการ summary, มติ, และ action plan
---

## Steps

1. ถามหา path ไฟล์รายงานถ้าไม่ได้รับมา
2. Dispatch **หัวหน้างาน** ตัวเดียว โดยส่ง path ไฟล์เข้าไป
3. รอผลจากหัวหน้างาน
4. แสดง report ที่ได้รับกลับมาใน chat

## หมายเหตุ

การ dispatch worker ทีละคนเป็น pipeline เป็นหน้าที่ของ หัวหน้างาน ทั้งหมด — SKILL ไม่ต้องจัดการเอง
```

---

## สรุป: ไฟล์ที่ต้องสร้างทั้งหมด

| ไฟล์ | Path | บทบาท |
|------|------|--------|
| `SKILL.md` | `.claude/skills/meeting-brief/SKILL.md` | Entry point |
| `หัวหน้างาน.md` | `.claude/agents/หัวหน้างาน.md` | Orchestrator (pipeline logic) |
| `แกะ.md` | `.claude/agents/แกะ.md` | Worker 1 |
| `สรุป.md` | `.claude/agents/สรุป.md` | Worker 2 |
| `แผน.md` | `.claude/agents/แผน.md` | Worker 3 |

**จำนวนไฟล์ที่ต้องสร้าง: 5 ไฟล์** (เท่ากับ parallel — ต่างกันแค่ logic ใน `หัวหน้างาน.md`)

---

## เปรียบเทียบ Parallel vs Pipeline

| | Parallel | Pipeline |
|---|---|---|
| **ความเร็ว** | เร็วกว่า (1 รอบ) | ช้ากว่า (3 รอบ) |
| **Context sharing** | ไม่มี แต่ละ worker ทำงานอิสระ | มี แต่ละ worker เห็น output ก่อน |
| **เหมาะกับ** | งานที่ทำอิสระจากกันได้ | งานที่ต้องพึ่งผลกัน |
| **ไฟล์ที่ต่างกัน** | `หัวหน้างาน.md` dispatch พร้อมกัน | `หัวหน้างาน.md` dispatch ทีละคน ส่ง output ต่อ |

---

## Bonus — Hybrid Pattern

ถ้างานบางส่วนทำอิสระได้ แต่บางส่วนต้องรอ สามารถผสมได้:

```
Round 1 (Parallel): dispatch แกะ + สรุป พร้อมกัน
                    ← ทั้งสองอ่านไฟล์ต้นฉบับเดิม ไม่พึ่งกัน

Round 2 (Pipeline): รอผลครบ → dispatch แผน
                    ← แผนต้องเห็น output แกะ + สรุป จึงรอก่อน
```

ใน `หัวหน้างาน.md` ให้เขียว:
```
Step 1: Dispatch แกะ และ สรุป พร้อมกันใน tool call รอบเดียว
        รอผลครบทั้ง 2

Step 2: Dispatch แผน ตัวเดียว โดยยัด {OUTPUT_แกะ} + {OUTPUT_สรุป} เข้าไป
        รอผล
```

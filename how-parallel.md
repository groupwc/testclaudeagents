# วิธีสร้าง Multi-Agent แบบ Parallel

ใน pattern นี้ agents ทุกตัวทำงานพร้อมกัน (ส่ง tool call ในรอบเดียว) แล้วรอผลครบก่อน synthesize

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
    ├──── dispatch พร้อมกัน ────────────────┐
    │                                       │
    ▼                    ▼                  ▼
แกะ (worker)        สรุป (worker)      แผน (worker)
อ่านไฟล์ดิบ         สรุปมติ            ทำ action plan
    │                    │                  │
    └────────────────────┴──────────────────┘
                         │
                    รอครบทั้ง 3
                         │
                         ▼
                  หัวหน้างาน รวมผล
                         │
                         ▼
                   Main Claude
```

---

## ขั้นที่ 1 — สร้าง Folder และไฟล์

ไฟล์ทั้งหมดต้องอยู่ใน `.claude/` — Claude Code จะ discover อัตโนมัติ ย้ายไปที่อื่นไม่ได้

```
your-project/
├── .claude/
│   ├── agents/
│   │   ├── หัวหน้างาน.md    ← orchestrator
│   │   ├── แกะ.md           ← worker 1
│   │   ├── สรุป.md          ← worker 2
│   │   └── แผน.md           ← worker 3
│   └── skills/
│       └── meeting-brief/
│           └── SKILL.md     ← entry point ที่ user เรียก
└── minutes/
    └── meeting-2026-06-13.md  ← ไฟล์รายงานประชุมดิบ
```

> **หมายเหตุ:** ไม่ต้องมี `CLAUDE.md` ก็ทำงานได้ แต่ถ้าต้องการกำหนด tone หรือกฎกลาง ให้ใส่ใน `CLAUDE.md` ที่ root ได้

---

## ขั้นที่ 2 — สร้าง Worker Agent (แกะ, สรุป, แผน)

แต่ละ worker ต้องมี 4 ส่วน: **frontmatter + source rule + output format + กฎเด็ดขาด**

### ตัวอย่าง: `แกะ.md`

```markdown
---
name: แกะ
description: อ่านไฟล์รายงานการประชุมดิบ แล้ว return ข้อมูลจัดเรียงตามวาระที่ตั้งไว้ — ห้ามใช้ source อื่น
---

## Source

อ่านเฉพาะไฟล์ที่ได้รับใน prompt — ห้ามอ่านไฟล์อื่น ห้ามใช้ WebSearch ห้ามดึงจาก training memory

## Output ที่ต้อง return

จัดข้อมูลตามวาระที่ตั้งไว้ในรายงาน โดย return ในรูปแบบ structured sections:

Section: AGENDA_1
<หัวข้อวาระ>
<bullets: ประเด็นที่หยิบยกขึ้น ผู้พูด>

Section: AGENDA_2
<หัวข้อวาระ>
<bullets>

Section: AGENDA_N
<หัวข้อวาระที่เหลือ>

## กฎเด็ดขาด

- ห้ามแต่งข้อมูลใดๆ จาก training memory
- ถ้าวาระที่ตั้งไว้ไม่มีการพูดถึงในรายงาน ให้ระบุว่า "ไม่มีการหารือในวาระนี้"
- Return ผลตรงให้ orchestrator — ห้าม save ไฟล์ใดๆ
```

### ตัวอย่าง: `สรุป.md`

```markdown
---
name: สรุป
description: อ่านไฟล์รายงานการประชุม แล้ว return มติที่ประชุม และ key insights ที่สำคัญ — ห้ามใช้ source อื่น
---

## Source

อ่านเฉพาะไฟล์ที่ได้รับใน prompt — ห้ามอ่านไฟล์อื่น ห้ามใช้ WebSearch

## Output ที่ต้อง return

Section: RESOLUTIONS
<bullets: มติที่ประชุมแต่ละข้อ — ระบุชัดว่า "มติ: ..." >

Section: KEY_INSIGHTS
<bullets: ประเด็นสำคัญที่ออกมาจากการหารือ แต่ไม่ได้เป็นมติ>

Section: UNRESOLVED
<bullets: ประเด็นที่ยังไม่ได้ข้อสรุป หรือ "none">

## กฎเด็ดขาด

- มติต้องมาจากรายงานเท่านั้น ห้ามแต่ง
- ถ้าหาไม่ได้ให้ระบุว่า "ไม่มีมติในการประชุมครั้งนี้"
- Return ผลตรงให้ orchestrator — ห้าม save ไฟล์ใดๆ
```

### ตัวอย่าง: `แผน.md`

```markdown
---
name: แผน
description: อ่านไฟล์รายงานการประชุม แล้ว return action plan ว่าใครต้องทำอะไร ภายในเมื่อไหร่
---

## Source

อ่านเฉพาะไฟล์ที่ได้รับใน prompt — ห้ามอ่านไฟล์อื่น ห้ามใช้ WebSearch

## Output ที่ต้อง return

Section: ACTION_PLAN
<bullets: ผู้รับผิดชอบ | งานที่ต้องทำ | deadline (ถ้ามี)>

Section: PENDING_DECISIONS
<bullets: สิ่งที่ต้องตัดสินใจก่อน หรือ "none">

## กฎเด็ดขาด

- ดึงเฉพาะ action items ที่ระบุไว้ในรายงาน ห้ามเพิ่มเอง
- ถ้ารายงานไม่ระบุ deadline ให้ใส่ "ไม่ระบุ"
- Return ผลตรงให้ orchestrator — ห้าม save ไฟล์ใดๆ
```

---

## ขั้นที่ 3 — สร้าง Orchestrator (`หัวหน้างาน.md`)

Orchestrator รับงาน → dispatch workers ทั้ง 3 พร้อมกัน → รอครบ → รวมผล

```markdown
---
name: หัวหน้างาน
description: Orchestrator — รับ path ไฟล์รายงานประชุม แล้ว dispatch แกะ/สรุป/แผน พร้อมกัน และ return รายงานรวม
---

## หน้าที่

รับ path ไฟล์รายงานประชุม → dispatch ทีม 3 คนพร้อมกัน → รวม output กลับให้ Main Claude

ห้าม synthesize หรือแก้ไข output ของ worker — return ตามที่ได้รับ

---

## ขั้นตอน

### Round 1 — Parallel dispatch (ส่งใน message รอบเดียว)

Dispatch **แกะ**, **สรุป**, **แผน** พร้อมกันทั้ง 3 ตัวใน tool call รอบเดียว

Prompt สำหรับ **แกะ**:
```
อ่านไฟล์: <PATH_ไฟล์ประชุม>
จัดข้อมูลตามวาระการประชุมที่ระบุในรายงาน
Return structured sections ตาม output format ของคุณ
```

Prompt สำหรับ **สรุป**:
```
อ่านไฟล์: <PATH_ไฟล์ประชุม>
สรุปมติที่ประชุม และ key insights ที่สำคัญ
Return structured sections ตาม output format ของคุณ
```

Prompt สำหรับ **แผน**:
```
อ่านไฟล์: <PATH_ไฟล์ประชุม>
สร้าง action plan: ใครต้องทำอะไร ภายในเมื่อไหร่
Return structured sections ตาม output format ของคุณ
```

รอผลครบทั้ง 3 ก่อน proceed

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
- ถ้า worker ใด return error ให้ระบุตรงๆ ใน section นั้น
- ห้าม save ไฟล์ใดๆ
```

---

## ขั้นที่ 4 — สร้าง SKILL.md (entry point)

SKILL คือ trigger ที่ user เรียก — มีหน้าที่แค่รับ input และเรียก หัวหน้างาน ตัวเดียว

```markdown
---
name: meeting-brief
description: ใช้เมื่อ user ส่งไฟล์รายงานการประชุมมา แล้วต้องการ summary, มติ, และ action plan
---

## When to use

- User ส่งไฟล์ .md หรือ .txt ของรายงานประชุม
- User พูดว่า "สรุปการประชุม", "ทำรายงาน", "/meeting-brief"

## Steps

1. ถามหา path ไฟล์รายงานถ้าไม่ได้รับมา
2. Dispatch **หัวหน้างาน** ตัวเดียว โดยส่ง path ไฟล์เข้าไป
3. รอผลจากหัวหน้างาน
4. แสดง report ที่ได้รับกลับมาใน chat

## หมายเหตุ

การ dispatch worker ทั้ง 3 เป็นหน้าที่ของ หัวหน้างาน — SKILL ไม่ต้อง dispatch เอง
```

---

## สรุป: ไฟล์ที่ต้องสร้างทั้งหมด

| ไฟล์ | Path | บทบาท |
|------|------|--------|
| `SKILL.md` | `.claude/skills/meeting-brief/SKILL.md` | Entry point |
| `หัวหน้างาน.md` | `.claude/agents/หัวหน้างาน.md` | Orchestrator |
| `แกะ.md` | `.claude/agents/แกะ.md` | Worker 1 |
| `สรุป.md` | `.claude/agents/สรุป.md` | Worker 2 |
| `แผน.md` | `.claude/agents/แผน.md` | Worker 3 |

**จำนวนไฟล์ที่ต้องสร้าง: 5 ไฟล์**

---

## เมื่อไหร่ควรใช้ Parallel

- งานแต่ละส่วนทำได้อิสระ ไม่ต้องรู้ผลของกันและกัน
- ต้องการความเร็ว (ทำ 3 งานใน 1 รอบ แทนที่จะ 3 รอบ)
- ในตัวอย่างนี้: แกะ, สรุป, แผน ล้วนอ่านไฟล์ต้นฉบับเดิม ไม่พึ่งกัน

**ถ้างานต้องส่งต่อ output → ดู `how-pipeline.md`**

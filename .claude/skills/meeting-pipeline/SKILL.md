---
name: meeting-pipeline
description: สรุปรายงานการประชุมแบบ pipeline — แกะ → สรุป → แผน ทีละคน ส่ง output ต่อกัน coherent กว่า parallel
---

## When to use

- User ส่ง path ไฟล์รายงานประชุม และต้องการ summary, มติ, และ action plan แบบที่แต่ละส่วน cross-reference กัน
- `/meeting-pipeline <path>`

## Steps

1. ถามหา path ไฟล์รายงานถ้าไม่ได้รับมา

2. **แปลงไฟล์ input ถ้าเป็น .doc หรือ .docx** — รัน PowerShell เพื่อดึงข้อความออกมา:
   ```powershell
   $inputPath = "<PATH_ไฟล์ประชุม>"
   $w = New-Object -ComObject Word.Application; $w.Visible = $false
   $d = $w.Documents.Open($inputPath)
   $text = $d.Content.Text
   $d.Close($false); $w.Quit()
   $text | Out-File "C:\Users\groupwc\Desktop\testagent\temp_input.txt" -Encoding utf8
   ```
   แล้วใช้ path `C:\Users\groupwc\Desktop\testagent\temp_input.txt` แทน path เดิมในขั้นตอนถัดไป

   ถ้าไฟล์เป็น .md หรือ .txt ข้ามขั้นตอนนี้ได้เลย

3. Dispatch **หัวหน้างาน-pipeline** ตัวเดียว โดยส่ง path ไฟล์เข้าไปใน prompt

4. รอผลจากหัวหน้างาน-pipeline

5. แสดง report ที่ได้รับกลับมาใน chat

6. **อัปโหลด HTML ไปยัง Google Drive** — แปลง output ของ orchestrator เป็น HTML ตาม template ด้านล่าง แล้วเรียก `mcp__claude_ai_Google_Drive__create_file` ด้วย:
   - `title`: `<ชื่อไฟล์ input ไม่มี extension>_สรุป`
   - `textContent`: HTML ที่สร้างจาก template
   - `contentMimeType`: `text/html`

   **หมายเหตุ:** ไฟล์ที่ได้จะเป็น HTML file ใน Google Drive ไม่ใช่ Google Doc โดยตรง

7. แจ้ง URL ของไฟล์ใน Google Drive รูปแบบ `https://drive.google.com/file/d/<id>/view` พร้อมแนะนำให้ user คลิก **"Open with Google Docs"** เพื่อแปลงเป็น Google Doc ที่แก้ไขได้ (formatting ทั้งหมดจะถูก preserve) จากนั้นลบ temp file:
   ```powershell
   Remove-Item "C:\Users\groupwc\Desktop\testagent\temp_input.txt" -ErrorAction SilentlyContinue
   ```

---

## HTML Template

สร้าง HTML จาก output ของ orchestrator โดยใส่ข้อมูลจริงในทุก placeholder `{...}`:

```html
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"></head>
<body>

<h1>รายงานสรุปการประชุม</h1>
<p><strong>ชื่อการประชุม:</strong> {ชื่อการประชุม}</p>
<p><strong>วันที่:</strong> {วันที่ประชุม}</p>
<p><strong>สถานที่:</strong> {สถานที่ (ถ้าระบุ)}</p>

<hr>
<h2>ส่วนที่ 1 — ข้อมูลตามวาระ</h2>

<h3>{หัวข้อวาระที่ 1}</h3>
<ul>
  <li>{ประเด็น / ผู้พูด}</li>
  <li>...</li>
</ul>
<p><strong>มติ:</strong> {มติของวาระนี้ ถ้ามี}</p>

{วาระอื่นๆ ทำซ้ำในรูปแบบเดียวกัน}

<hr>
<h2>ส่วนที่ 2 — มติและ Key Insights</h2>

<h3>มติที่ประชุม</h3>
<ul>
  <li><strong>มติ {ลำดับ}:</strong> {เนื้อหามติ}</li>
  <li>...</li>
</ul>

<h3>Key Insights</h3>
<ul>
  <li>{insight แต่ละข้อ}</li>
  <li>...</li>
</ul>

<h3>ประเด็นที่ยังไม่ได้ข้อสรุป</h3>
<ul>
  <li>{ประเด็น หรือ "none"}</li>
</ul>

<hr>
<h2>ส่วนที่ 3 — Action Plan</h2>

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse;width:100%">
  <thead>
    <tr style="background-color:#f0f0f0">
      <th>ผู้รับผิดชอบ</th>
      <th>งาน</th>
      <th>กำหนด</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>{ผู้รับผิดชอบ}</td>
      <td>{งานที่ต้องทำ}</td>
      <td>{deadline}</td>
    </tr>
    {แถวอื่นๆ ทำซ้ำ}
  </tbody>
</table>

<h3>Pending Decisions</h3>
<ul>
  <li>{ประเด็นที่ต้องตัดสินใจก่อนดำเนินการต่อ หรือ "none"}</li>
</ul>

<h3>Risk Flags</h3>
<ul>
  <li><strong>{ความเสี่ยง}</strong></li>
  <li>...</li>
</ul>

</body>
</html>
```

---

## หมายเหตุ

การ dispatch worker ทีละคนเป็น pipeline เป็นหน้าที่ของ หัวหน้างาน-pipeline ทั้งหมด — skill ไม่ต้องจัดการเอง

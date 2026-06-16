# rules.md — LaTeX Thai กฎและ Pattern สำหรับโปรเจกต์นี้

## Preamble บังคับทุกไฟล์

```latex
%!TEX program = xelatex
\documentclass[12pt, a4paper]{article}

\usepackage{fontspec}
\usepackage{polyglossia}
\setmainlanguage{thai}
\setotherlanguage{english}
\setmainfont{Sarabun}[
  BoldFont       = Sarabun SemiBold,
  ItalicFont     = Sarabun Italic,
  BoldItalicFont = Sarabun SemiBold Italic
]

% บังคับมี — ป้องกัน overflow
\emergencystretch=2em

% Geometry
\usepackage[top=2cm, bottom=2cm, left=2.5cm, right=2.5cm, headheight=18.1pt]{geometry}
```

---

## กฎป้องกัน Overflow (สำคัญมาก)

### 1. ห้าม `\textbf{}` ครอบข้อความไทยยาว
Thai line-breaking ไม่ทำงานข้ามขอบเขต `\textbf{}`

```latex
% ❌ ผิด — ตัดบรรทัดไม่ได้
\textbf{การเคลื่อนที่ของวัตถุโดยไม่สนใจสาเหตุที่ทำให้เกิดการเคลื่อนที่}

% ✅ ถูก — bold เฉพาะคำสำคัญ
\textbf{จลนศาสตร์} คือการศึกษาการเคลื่อนที่ของวัตถุโดยไม่สนใจสาเหตุ
```

### 2. ห้าม `\dfrac` ใน inline text
```latex
% ❌ ผิด — บรรทัดสูงเกิน + กว้างเกิน
ความชันคือ $\dfrac{52-30}{10-0} = 2.2$ m/s

% ✅ ถูก — ใช้ display math แทน
ความชันคือ:
\[ \frac{52-30}{10-0} = 2.2\ \text{m/s} \]
```

### 3. ห้ามใช้ `\hfill` กับ formula ยาว 2 ตัวในบรรทัดเดียว
```latex
% ❌ ผิด — overflow ออกหน้า
ความเร็วเฉลี่ย $= \dfrac{\Delta x}{\Delta t}$ \hfill อัตราเร็วเฉลี่ย $= \dfrac{d}{\Delta t}$

% ✅ ถูก — ใช้ tabular
\begin{tabular}{@{}lll}
  ความเร็วเฉลี่ย  & $= \dfrac{\Delta x}{\Delta t}$ & (เวกเตอร์) \\[16pt]
  อัตราเร็วเฉลี่ย & $= \dfrac{d}{\Delta t}$        & (สเกลาร์)  \\
\end{tabular}
```

### 4. ทุก tcolorbox ต้องมี `breakable`
```latex
% ❌ กล่องตัดเนื้อหาถ้าเนื้อหายาว
\begin{tcolorbox}[enhanced] ... \end{tcolorbox}

% ✅ ถูก
\begin{tcolorbox}[enhanced, breakable] ... \end{tcolorbox}
```

### 5. สูตรในกล่อง definebox — title คือชื่อสูตร
อย่าใช้ margin label แยกต่างหาก ให้ใส่สูตรไว้ใน `definebox` ที่มี title เป็นชื่อสูตรเลย

```latex
% ✅ Pattern ที่ถูกต้อง
\begin{definebox}[ความเร็วเฉลี่ย (Average Velocity)]
คำอธิบาย...
\begin{equation}
  \bar{v}_x \equiv \frac{\Delta x}{\Delta t}
\end{equation}
หน่วย SI: m/s
\end{definebox}
```

---

## Pattern การจัดวางเนื้อหา

### เรียงลำดับใน 1 subsection
```
1. ย่อหน้าอธิบาย (ภาษาธรรมดา)
2. definebox [ชื่อ] (นิยาม + สูตร + หน่วย)
3. คำอธิบายเพิ่มเติม / ความหมายทางกราฟ / ข้อสังเกต
4. pitfallbox (ถ้ามีข้อควรระวัง)
5. keybox (สรุปถ้าจำเป็น)
6. examplebox (ตัวอย่างพร้อม solutionbox)
```

### ตาราง — ใช้ `booktabs` เสมอ
```latex
\begin{tabular}{lcc}
  \toprule
  หัวคอลัมน์ & ... \\
  \midrule
  ข้อมูล & ... \\
  \bottomrule
\end{tabular}
```

### กราฟ — อิงจาก Serway เสมอ ⚠️

**กฎหลัก (บังคับ):**
- ถ้า Serway มีกราฟ → ทำกราฟตาม Serway (จำนวน panel, รูปร่าง, annotation)
- ถ้า Serway ไม่มีกราฟ → **ไม่ต้องใส่** อย่าสร้างกราฟจากจินตนาการ

**ขั้นตอน:** ก่อนสร้างกราฟใดๆ ให้เปิด `ch#_serway.pdf` ดู Figure ที่ตรงกับส่วนนั้นก่อน แล้วค่อยสร้าง:
- จำนวน panel ตรงกับ Serway (1, 2, หรือ 3 แผง)
- รูปร่างเส้นกราฟ (พาราโบลา / เส้นตรง / โค้งซับซ้อน)
- annotation ที่ Serway ใช้ (ลูกศร, label, จุดพิเศษ)

### กราฟ — ใช้ `pgfplots`
- `width=9cm` หรือ `11cm` ภายใน `center` environment
- Label แกนเป็นภาษาไทยได้
- ใส่ annotation เช่น $\Delta x$, $\Delta t$ ด้วย `\draw[<->]`

### 6. ห้ามใช้ `coordinates{...}` กับจุดน้อยกว่า 5 จุดสำหรับกราฟโค้ง
`smooth` + จุดน้อย → เส้นดูเหลี่ยมหรือโค้งผิดธรรมชาติ

```latex
% ❌ ผิด — เส้นโค้งดูแปลก
\addplot[thick, smooth] coordinates {(0,30)(10,52)(12,49)};

% ✅ ถูก — ใช้สูตรพร้อม samples
\addplot[thick, domain=0:12, samples=60] {30 + 4.4*x - 0.22*x^2};
```

**วิธีหาสูตรพาราโบลาจากข้อมูล:** ถ้า x(t_A)=x_A, x(t_B)=x_B, และ v=0 ที่ t_B (จุดสูงสุด):
- ใช้ x(t) = x_A + v_A·t − (v_A / 2t_B)·t²  โดย v_A = 2(x_B−x_A)/t_B
- ตรวจสอบด้วย: x(t_B) = x_B และ dx/dt|_{t_B} = 0

### 7. สมการใน definebox — ใช้ `tabular` แทน `array` ถ้าต้องการ `\dfrac`
`tabular` อนุญาตให้ใช้ `\dfrac` ใน cell ได้โดยไม่ overflow
เพราะ cell จะขยายความสูงให้อัตโนมัติ ไม่เหมือน inline text

---

### 8. กราฟ 2 อัน side-by-side — ใช้ `minipage` + `tikzpicture` แยกกัน
```latex
\begin{minipage}[t]{0.48\linewidth}
\centering
\begin{tikzpicture}
\begin{axis}[width=6.8cm, height=5.5cm, ...]
  ...
\end{axis}
\end{tikzpicture}
\small (ก) คำอธิบาย
\end{minipage}
\hfill
\begin{minipage}[t]{0.48\linewidth}
...
\end{minipage}
```

### 9. กราฟ stacked (x-t, v-t, a-t) — ใช้ `groupplots` library
```latex
\usepgfplotslibrary{groupplots}  % ← ต้องมีใน preamble

\begin{groupplot}[
  group style={group size=1 by 3, vertical sep=0.5cm},
  width=9cm, height=3.6cm, ...
]
\nextgroupplot[ylabel={$x$ (m)}, ...]  ...
\nextgroupplot[ylabel={$v_x$ (m/s)}, ...] ...
\nextgroupplot[ylabel={$a_x$ (m/s$^2$)}, xlabel={$t$ (s)}, ...] ...
\end{groupplot}
```

---

## สิ่งที่ต้องทำหลัง compile เสมอ
```bash
grep "Overfull" ch2.log
```
- **< 5pt** — รับได้
- **5–20pt** — ควรแก้ (ปรับ text หรือแยก paragraph)
- **> 20pt** — ต้องแก้ (มักเกิดจากกฎข้อ 1–3 ข้างบน)

---

## สิ่งที่ยังไม่ได้ทำ / TODO
- [ ] ส่วน Exercise ของ ch2 — โจทย์ทำในคลาส (ไม่มีเฉลย)
- [ ] ส่วน Problems ของ ch2 — โจทย์บ้าน (มีเฉพาะตัวเลขเฉลย)
- [ ] สร้าง ch3.tex, ch4.tex ตามโครงสร้างเดิม
- [ ] อาจต้องเพิ่ม `\usepackage{siunitx}` สำหรับหน่วย SI ในอนาคต

## ตัวอย่างที่มีในแต่ละ section (ch2)
| section | เนื้อหา | ตัวอย่าง |
|---|---|---|
| 2.1 | ตำแหน่ง/ความเร็ว/อัตราเร็ว | 2.1 |
| 2.2 | ความเร็วขณะหนึ่ง | 2.3 |
| 2.3 | ความเร็วคงตัว | 2.4 |
| 2.4 | ความเร่ง | 2.5 (Conceptual), 2.6 |
| 2.5 | ไดอะแกรมการเคลื่อนที่ | — |
| 2.6 | ความเร่งคงตัว | 2.7, 2.8 |
| 2.7 | ตกอิสระ | 2.9 |
| 2.8 | สมการจากแคลคูลัส | 2.10 |

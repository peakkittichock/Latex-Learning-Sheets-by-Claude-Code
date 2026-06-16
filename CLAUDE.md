# CLAUDE.md — Physics LaTeX Sheet (Thai A-Level)

## Project
Thai A-level physics tutoring sheets translated and structured from Serway Physics 9th ed.

## File Structure
```
src/
├── ch2.tex        ← Ch2 standalone (compile independently)
├── ch3.tex        ← Ch3 standalone
├── ch4.tex        ← Ch4 standalone
├── summary.tex    ← 2-page formula cheat sheet Ch2–3
└── CLAUDE.md
sheets/
└── ch2.pdf, ch3.pdf, ch4.pdf, summary.pdf   ← compiled output
reference/
└── ch#_serway.pdf   ← Serway source PDFs (reference only)
```

Each `.tex` is **standalone** — compiled independently, never included by a main file.

## Build & Compile
```bash
xelatex -interaction=nonstopmode ch2.tex
```
Check overflow after compile:
```bash
grep "Overfull" ch2.log
```

## Tech Stack
- **Engine:** XeLaTeX (not pdflatex)
- **Font:** `Sarabun` (system name — NOT "TH Sarabun New")
- **Thai support:** `polyglossia` + `\setmainlanguage{thai}`
- **Graphs:** `pgfplots` + `\usepgfplotslibrary{groupplots}`
- **IDE:** VS Code + LaTeX Workshop

## Chapter Structure (3 parts per chapter, in order)
1. **Content** — theory + formulas + worked examples with solutions
2. **Exercises** — in-class problems (no solutions in sheet)
3. **Problems** — homework problems (numerical answers only, listed at end)

## Content Source
- Based on Serway Physics (`reference/ch#_serway.pdf`)
- Content translated to Thai; formulas and numbers follow Serway exactly
- Examples may be adapted from Serway or original

## Box Environments
| Environment | Color | Purpose |
|---|---|---|
| `definebox[name]` | blue | definition + formula (title = formula name) |
| `examplebox[n]` | gold | worked example with solution |
| `solutionbox` | gold/white | solution steps (inside examplebox) |
| `pitfallbox[topic]` | red | common mistakes / warnings |
| `keybox` | light blue | summary highlight |
| `exercisebox[E#]` | sectionblue | in-class exercise (no answer) |
| `problembox[P#]` | primaryblue | homework problem (numerical answer at end) |

## Chapter Status

### ch2.tex — 1D Kinematics (30 pages) ✓
- Part 1: 8 sections + y-t/vy-t free-fall graph (sec 2.7)
- Part 2: E2.1–E2.6 + scratch space
- Part 3: P2.1–P2.6 + scratch space + numerical answers

| Section | Topic | Examples | Graph (Serway Fig) |
|---|---|---|---|
| 2.1 | Position / velocity / speed | 2.1 | Pictorial (Fig 2.1a) + x-t (Fig 2.1b) |
| 2.2 | Instantaneous velocity | 2.3 | x-t side-by-side (Fig 2.2) + x-t in ex (Fig 2.3) |
| 2.3 | Constant velocity | 2.4 | x-t straight line |
| 2.4 | Acceleration | 2.5 (conceptual), 2.6 | 3-panel conceptual (Fig 2.8) + v-t in ex2.6 |
| 2.5 | Motion diagrams | — | strobe diagram (Fig 2.9) |
| 2.6 | Constant acceleration | 2.7, 2.8 | 3-panel x-t/v-t/a-t groupplot (Fig 2.10) |
| 2.7 | Free fall | 2.9 | 2-panel y-t / vy-t groupplot (Fig 2.14 equiv) ✓ |
| 2.8 | Calculus approach | 2.10 | — (no Serway graph) |

### ch3.tex — Vectors (17 pages) ✓
- Part 1: 4 sections + 5 examples
- Part 2: E3.1–E3.6 + scratch space
- Part 3: P3.1–P3.6 + scratch space + numerical answers

### ch4.tex — 2D Motion (15 pages) ✓
- Part 1: 6 sections + 3 graphs
- Part 2: E4.1–E4.6 + scratch space
- Part 3: P4.1–P4.6 + scratch space + numerical answers

| Section | Topic | Examples | Graph |
|---|---|---|---|
| 4.1 | Position / velocity / acceleration vectors | — | — |
| 4.2 | 2D motion, constant acceleration | 4.1 | — |
| 4.3 | Projectile motion | 4.2, 4.3 | Parabolic trajectory (Fig 4.9) ✓ |
| 4.4 | Uniform circular motion | 4.4 | Circular motion diagram (Fig 4.15) ✓ |
| 4.5 | Tangential and radial acceleration | — | — |
| 4.6 | Relative velocity | 4.5 | River crossing vectors (Fig 4.21) ✓ |

### ch5.tex — Laws of Motion (12 pages) ✓
- Part 1: 8 sections (forces, Newton's laws, friction) + 5 examples
- Part 2: E5.1–E5.6 + scratch space
- Part 3: P5.1–P5.6 + scratch space + numerical answers

### ch6.tex — Circular Motion (11 pages) ✓
- Part 1: 4 sections (centripetal force, nonuniform circular, fictitious forces, drag) + 5 examples
- Part 2: E6.1–E6.6 + scratch space
- Part 3: P6.1–P6.6 + scratch space + numerical answers

### ch7.tex — Energy of a System (12 pages) ✓
- Part 1: 7 sections (work, dot product, spring/Hooke's law, KE, PE, conservative forces) + 5 examples
- Part 2: E7.1–E7.6 + scratch space
- Part 3: P7.1–P7.6 + scratch space + numerical answers

### ch8.tex — Conservation of Energy (11 pages) ✓
- Part 1: 5 sections (nonisolated/isolated system, friction, nonconservative, power) + 5 examples
- Part 2: E8.1–E8.6 + scratch space
- Part 3: P8.1–P8.6 + scratch space + numerical answers

### ch9.tex — Linear Momentum and Collisions (11 pages) ✓
- Part 1: 6 sections (momentum, conservation, impulse, elastic/inelastic collisions 1D/2D, CM) + 5 examples
- Part 2: E9.1–E9.6 + scratch space
- Part 3: P9.1–P9.6 + scratch space + numerical answers

### ch10.tex — Rotation of a Rigid Object (11 pages) ✓
- Part 1: 8 sections (angular kinematics, torque, I=Σmr², parallel-axis, rotational KE, rolling) + 3 examples
- Part 2: E10.1–E10.6 + scratch space
- Part 3: P10.1–P10.6 + scratch space + numerical answers

### ch11.tex — Angular Momentum (10 pages) ✓
- Part 1: 4 sections (cross product, L=r×p, L=Iω, conservation) + 4 examples
- Part 2: E11.1–E11.6 + scratch space
- Part 3: P11.1–P11.6 + scratch space + numerical answers
- Note: `\mathbf{}` must NOT wrap `\ihat`/`\jhat`/`\khat` — causes "bad native font flag" crash; use `\boxed{}` for answer emphasis instead

### ch12.tex — Static Equilibrium and Elasticity (11 pages) ✓
- Part 1: 4 sections (equilibrium conditions, center of gravity, examples, elastic properties) + 5 examples
- Part 2: E12.1–E12.6 + scratch space
- Part 3: P12.1–P12.6 + scratch space + numerical answers

### ch13.tex — Universal Gravitation (11 pages) ✓
- Part 1: 6 sections (Newton's law, g and weight, Kepler's laws, gravitational PE, escape speed, field) + 5 examples
- Part 2: E13.1–E13.6 + scratch space
- Part 3: P13.1–P13.6 + scratch space + numerical answers

### ch14.tex — Fluid Mechanics (11 pages) ✓
- Part 1: 7 sections (pressure/density, pressure vs depth, Archimedes, continuity, Bernoulli, applications, viscosity) + 5 examples
- Part 2: E14.1–E14.6 + scratch space
- Part 3: P14.1–P14.6 + scratch space + numerical answers

### ch15.tex — Oscillatory Motion (11 pages) ✓
- Part 1: 7 sections (SHM definition, particle model, energy, circular motion comparison, pendulums, damped, forced/resonance) + 5 examples
- Part 2: E15.1–E15.6 + scratch space
- Part 3: P15.1–P15.6 + scratch space + numerical answers

### ch16.tex — Wave Motion (10 pages) ✓
- Part 1: 6 sections (wave types, sinusoidal waves, speed in string, reflection, power, wave equation) + 5 examples
- Part 2: E16.1–E16.6 + scratch space
- Part 3: P16.1–P16.6 + scratch space + numerical answers

### ch17.tex — Sound Waves (10 pages) ✓
- Part 1: 4 sections (pressure variations, speed of sound, intensity/dB, Doppler effect) + 5 examples
- Part 2: E17.1–E17.6 + scratch space
- Part 3: P17.1–P17.6 + scratch space + numerical answers

### ch18.tex — Superposition and Standing Waves (10 pages) ✓
- Part 1: 6 sections (superposition, standing waves, strings, resonance, air columns, beats) + 5 examples
- Part 2: E18.1–E18.6 + scratch space
- Part 3: P18.1–P18.6 + scratch space + numerical answers

### ch19.tex — Temperature (10 pages) ✓
- Part 1: 5 sections (zeroth law, temperature scales, absolute scale, thermal expansion, ideal gas law) + 5 examples
- Part 2: E19.1–E19.6 + scratch space
- Part 3: P19.1–P19.6 + scratch space + numerical answers

### ch20.tex — The First Law of Thermodynamics (11 pages) ✓
- Part 1: 6 sections (heat/internal energy, specific heat, latent heat, work, first law, processes) + 5 examples
- Part 2: E20.1–E20.6 + scratch space
- Part 3: P20.1–P20.6 + scratch space + numerical answers

### ch21.tex — Kinetic Theory of Gases (10 pages) ✓
- Part 1: 5 sections (molecular model/KE/v_rms, molar specific heats, equipartition, adiabatic processes, Maxwell-Boltzmann distribution) + 5 examples
- Part 2: E21.1–E21.6 + scratch space
- Part 3: P21.1–P21.6 + scratch space + numerical answers

### ch22.tex — The Second Law of Thermodynamics (11 pages) ✓
- Part 1: 6 sections (heat engines/efficiency, refrigerators/COP, reversible/irreversible, Carnot engine, entropy, entropy in irreversible processes) + 5 examples
- Part 2: E22.1–E22.6 + scratch space
- Part 3: P22.1–P22.6 + scratch space + numerical answers

### ch23.tex — Electric Fields (11 pages) ✓
- Part 1: 7 sections (charge properties, induction, Coulomb's law, electric field, continuous distributions, field lines, charged particle in field) + 5 examples
- Part 2: E23.1–E23.6 + scratch space
- Part 3: P23.1–P23.6 + scratch space + numerical answers

### ch24.tex — Gauss's Law (11 pages) ✓
- Part 1: 5 sections (electric flux, Gauss's law, spherical distributions, cylindrical/planar symmetry, conductors) + 5 examples
- Part 2: E24.1–E24.6 + scratch space
- Part 3: P24.1–P24.6 + scratch space + numerical answers

### ch25.tex — Electric Potential (11 pages) ✓
- Part 1: 6 sections (potential difference, uniform field, point charges, E from V, continuous distributions, charged conductors) + 5 examples
- Part 2: E25.1–E25.6 + scratch space
- Part 3: P25.1–P25.6 + scratch space + numerical answers

### ch26.tex — Capacitance and Dielectrics (11 pages) ✓
- Part 1: 6 sections (capacitance, parallel-plate/cylindrical/spherical, series/parallel, energy, dielectrics, Gauss's law in dielectrics) + 5 examples
- Part 2: E26.1–E26.6 + scratch space
- Part 3: P26.1–P26.6 + scratch space + numerical answers

### ch27.tex — Current and Resistance (11 pages) ✓
- Part 1: 6 sections (current/drift speed, resistance/Ohm's law, conduction model, temperature dependence, power, superconductors) + 5 examples
- Part 2: E27.1–E27.6 + scratch space
- Part 3: P27.1–P27.6 + scratch space + numerical answers

### ch28.tex — Direct Current Circuits (11 pages) ✓
- Part 1: 5 sections (EMF/internal resistance, series/parallel resistors, Kirchhoff's rules, RC circuits, measuring instruments) + 5 examples
- Part 2: E28.1–E28.6 + scratch space
- Part 3: P28.1–P28.6 + scratch space + numerical answers

### summary.tex — Formula Sheet Ch2–3 (2 pages) ✓
- Page 1: Ch2 (position/velocity, acceleration, kinematics, free fall, calculus)
- Page 2: Ch3 (coordinates, vector properties, unit vectors, addition, trig table)
- Box environments: `sumbox` (blue), `sumboxgold` (gold), `sumboxred` (red)

## Working Rules
- One section at a time; user sends Serway content to translate
- Compile and check PDF after every edit
- **Graph rule:** only include a graph if Serway has that exact figure
- **NEVER name a tcolorbox `fbox`** — conflicts with LaTeX built-in `\fbox`, causes cascading errors
- **Never add instructional keyboxes** before Exercise or Problems sections. These exact strings must NOT appear anywhere:
  - "โจทย์ต่อไปนี้ทำในชั้นเรียน — สามารถเปิดชีทเนื้อหาได้ ไม่ต้องท่องจำสูตร"
  - "ส่งคำตอบก่อนเรียนครั้งถัดไป — แสดงวิธีทำทุกข้อ เฉลยตัวเลขอยู่ท้ายหน้า"
- **Every `\end{exercisebox}` must be followed by `\scratch`** (6 lines) and every `\end{problembox}` by `\scratch[8]` (8 lines)
- **Do NOT use `flalign*` with Thai `\text{...}` inside tcolorbox+minipage** — causes XeLaTeX crash; use `align*` instead

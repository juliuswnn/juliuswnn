<h1>Hi, I'm Julius 👋</h1>

<p align="center">
  <img src="workbench-overview.jpg" width="720" alt="My workbench with the 3D printer and the drone">
  <br><sub><b>Welcome to my workbench</b>, where my hobby and my studies are put into practice.</sub>
</p>

**MSc Aerospace Engineering student at TU Delft**, with a BSc in Aerospace Engineering and a minor in Computer Science. I'm enthusiastic about aerospace, programming and AI, and I love tinkering with technology. On my workbench I put my studies into practice: design it, build it, and test whether it really works.

Right now I'm prototyping a 199 g version of my bachelor drone with a 3D-printed frame, and building a camera station that inspects every printed part before it goes on the drone.

[LinkedIn](https://www.linkedin.com/in/julius-wijnen-48644324b) · 📍 the Netherlands

---

### 🆕 New: [sub250-drone](https://github.com/juliuswnn/sub250-drone)

A 199 g drone (design mass) with a one-piece 3D-printed PLA frame, sized with my own Python tool, plus an automated inspection station that decides *good* or *reject* for each printed part.

<p align="center">
  <img src="drone-frame-v2.jpg" width="420" alt="Printed frame v2 with four motors and props fitted">
</p>

**What happened so far**

- ⚙️ **Sized it myself.** Propulsion from momentum theory with 9 physical checks (rpm, current, torque, C-rating, energy); arm sizing as a cantilever beam with PLA data, a print knockdown and a safety factor.
- 🖨️ **Tested a small part before printing the big one.** The motor's spec sheet said "9 × 9 mm" bolt pattern. My first test coupon didn't fit; measuring showed the 9 mm is the *diagonal*. Fixed in CAD before printing the frame.
- ⚖️ **Frame v1 weighed 34 g** against a 65 g budget. Frame v2 got stronger arms after I found the print was not solid, as my calculation had assumed.
- 🎯 **Even with the right pattern, printed holes don't always come out the same diameter.** So I wrote an AI pipeline that fine-tunes a YOLO detector (CNN) to identify and classify print defects, with its threshold set to miss as few defects as possible.
- 🔍 **Now:** the pipeline code is done and unit-tested: one photo per coupon → PASS / REJECT / DOUBT. Next: building the station around it (Raspberry Pi 5 + camera), and measuring a batch of numbered test coupons for process capability (Cp/Cpk, Gage R&R).
<table>
  <tr>
    <td align="center"><img src="coupon-plate.png" width="260" alt="Build plate with numbered motor-mount coupons"><br><sub>Test batch: three hole sizes, every plate position recorded</sub></td>
    <td align="center"><img src="bridge-sag.jpg" width="200" alt="Sagging bridge under the frame deck"><br><sub>A real defect: bridge sag under the deck. Root cause in progress</sub></td>
    <td align="center"><img src="drone-top.jpg" width="200" alt="Frame v2 from above with motors and props"><br><sub>Frame v2 test-fitted with motors and props</sub></td>
  </tr>
</table>
<p align="center">
  <a href="https://github.com/juliuswnn/sub250-drone#detector-code-diagrams">
    <img src="https://raw.githubusercontent.com/juliuswnn/sub250-drone/main/img/detector_function_layout.png" width="600" alt="How the inspection code fits together">
  </a>
  <br><sub>How the inspection code fits together (step-by-step version in the repo)</sub>
</p>
---

### 📂 Featured projects

| | Project | What it does |
|---|---|---|
| 🚁 | [sub250-drone](https://github.com/juliuswnn/sub250-drone) | 199 g quadcopter: sizing, CAD, 3D-printed unibody frame, and the automated inspection station (Pi 5 + camera + fine-tuned YOLO detector) that checks every printed part |
| 🛰️ | Bachelor design project *(code private)* | Autonomous 1.4 kg drone with a charging dock and on-board visual recognition (team of 10). I owned the power system: batteries, motors and power electronics, sized with Python tools I built and tested |

---

### 🧰 Tools I use

Python · Autodesk Fusion · CATIA V5 · Bambu Lab A1 (FDM) · Raspberry Pi 5 · OpenCV / YOLO · Git

---

### 📅 Next up
- [x] Inspection pipeline written and tested
- [ ] Inspection station built and the first real images labelled
- [ ] Capability results for the coupon batch
- [ ] Electronics in, first hover

<sub>Progress is logged in the [sub250-drone](https://github.com/juliuswnn/sub250-drone) repo.</sub>

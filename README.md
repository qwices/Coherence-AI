# 🚀 Coherence AI
### AI-assisted beam correction for flexible space antennas
 
<p align="center">
  <b>YRYS AI Startup · SpaceTech track · «Ғылым әлемін ашамыз» 2026–2027</b>
</p>
 
<p align="center">
  <a href="https://claude.ai/artifact/LH5w8ciL5QVCRAXJADh7M3"><b>▶️ Live demo (web simulation)</b></a> ·
  <a href="https://claude.ai/artifact/TJ1RvVAfqSQmBTQTkdfVCP"><b>Pitch deck</b></a> ·
  <a href="docs/TECHNICAL_DOCUMENTATION_EN.md"><b>Technical documentation</b></a>
</p>
 
Both links open in any browser, with no installation and no login.
 
> **Honesty note.** This is a demonstration MVP. It does not transmit real microwave energy, and the AI does not measure a real radio beam. Beam offset and energy loss come from a rule-based demonstration model. All numbers below are **simulation values**, not experimental results.
 
---
 
## 🌍 1. About the project
 
**Coherence AI** is a self-calibration layer for flexible phased-array antennas in space-based solar power (SBSP). Sensors measure how the antenna bends and heats up; AI estimates how far the microwave beam has drifted; the system corrects the phase of the antenna elements so the beam stays on the receiver.
 
Space-based solar power collects sunlight in orbit and sends the energy to Earth with a microwave beam. The energy arrives in full only if the beam is aimed precisely.
 
## 🎯 2. Problem
 
- In orbit, the Sun heats one side of a large, thin antenna while the other side faces cold space.
- The antenna bends, so the phases of its elements no longer match.
- The microwave beam drifts away from the receiver on the ground.
- Every bit of energy that misses the receiver is lost.
 
This is a known SBSP challenge: JAXA simulated thermal distortion of antenna panels in its 2014 ground test, and Caltech's MAPLE experiment (2023) used a flexible, lightweight antenna array in orbit.
 
## 👥 3. Customers
 
| Stage | Customer | What they need |
|---|---|---|
| Now | University and research labs | An affordable test kit to study how flexible arrays deform and lose energy |
| Next | SBSP startups and space agencies (e.g. Caltech SSPP, ESA SOLARIS, JAXA, Aetherflux) | Keeping flexible arrays aimed at the receiver |
| Later | Makers of large deployable satellite antennas | The same shape problem in communication, radar and Earth observation |
 
**Customer validation:** we are interviewing university space and radio labs and SBSP specialists. Until results are collected, customer demand is **to be validated**. Results will be added here.
 
## 💡 4. Solution
 
1. **Monitor** — flex and temperature sensors track the antenna's bending and temperature.
2. **Read** — an ESP32 microcontroller reads the sensors.
3. **Analyse** — the AI model estimates the beam offset and energy loss.
4. **Correct** — the phase of each antenna element is adjusted, so the beam is steered back with no moving parts (the panel does not need to be bent back).
 
```text
 Flexible antenna bends
          │
          ▼
 Flex + temperature sensors
          │
          ▼
     ESP32 reads data
          │
          ▼
 AI estimates beam offset
          │
          ▼
 Phase correction (no moving parts)
          │
          ▼
   Beam back on receiver
```
 
## 🤖 5. Role of AI
 
| | Now (MVP) | Next stage |
|---|---|---|
| Inputs | Temperature, deformation | More sensors and measurement history |
| Outputs | Beam-offset estimate, correction signal, energy-loss estimate | Predicting the offset in advance |
| How it is made | Rule-based demonstration model | Model trained in Python on measured test-bench data, running on the ESP32 |
 
Demonstration model used in the web simulation (d = deformation, %):
 
- Loss without AI: `L = 85 × (d / 100)^1.425`
- Loss with AI: `L_AI = L × 8 / 45`
- Offset without AI: `θ = 2.40° × L / 45`
- Offset with AI: `θ_AI = θ × 0.0125`
 
We use a rule-based model today because we do not yet have measured beam data. A test bench will give labelled data to train a real model.
 
## 🖥️ 6. MVP (prototype)
 
### A. Web simulation — ready
 
Open the [live demo](https://claude.ai/artifact/LH5w8ciL5QVCRAXJADh7M3). You can:
 
- change temperature (20–120 °C) and deformation (0–100 %), or let heat bend the panel automatically;
- see the antenna, the microwave beam and the receiver;
- get the warning “Beam missed the receiver” when the loss exceeds 30 %;
- switch **AI correction** on and see “AI is correcting the signal”;
- compare energy loss without and with AI;
- watch the **AI Correction Engine** panel update in real time;
- run the one-click scenario “Demo: 64% deformation”.
 
### B. Physical model — planned for the final stage
 
A desk-size model: flexible plastic panel, flex sensor, temperature sensor (DS18B20), ESP32 and LEDs as antenna elements (green — on target, yellow — drifting, red — missed). It will be built for the final stage of the competition and will run on USB power only, with no lasers above class 2 and no open heat sources.
 
## 📊 7. Results (simulation)
 
At 64 % deformation:
 
| | Without AI | With AI |
|---|---|---|
| Beam offset | 2.40° | 0.03° |
| Energy loss | 45 % | 8 % |
| Energy reaching the receiver | 55 % | 92 % |
 
These are values from the demonstration model, not measurements.
 
## 🆚 8. How we differ
 
| Approach | What it does | Gap |
|---|---|---|
| In-house beam-pointing control | Each SBSP programme builds its own pointing system | Not reusable across arrays and vendors |
| Pilot-signal steering | Corrects the beam from a reference signal sent up from the ground | Reacts to the beam; does not know the antenna's shape |
| Optical shape measurement | Cameras or lasers measure the surface shape | Measures, but does not correct by itself |
| **Coherence AI** | Shape + temperature sensing → AI estimate → phase correction | Works alongside the others; validation still ahead |
 
## 💼 9. Business model and market
 
**Model:** B2B.
 
| Revenue stream | Who pays and why |
|---|---|
| Software license | Per antenna array, for the calibration software |
| Yearly subscription | Updates, model retraining and support |
| Hardware modules | Sensor and control boards for test benches |
| Integration consulting | Fitting the system to a customer's array |
 
Prices: **to be validated** with first customers.
 
**Market:** the space-based solar power market in 2025 is estimated at **USD 0.38 B** ([Meticulous Research](https://www.meticulousresearch.com/product/space-based-solar-power-market-6895)) to **USD 0.71 B** ([Global Market Insights](https://www.gminsights.com/industry-analysis/space-based-solar-power-market)). The reports disagree, so both are estimates; our share is to be validated.
 
**Growth path:** MVP (web simulation) → physical model and measured test bench → lab validation with a small phased array → pilot with an SBSP or CubeSat team.
 
## 🛠️ 10. Technologies
 
| Technology | Why we chose it | Status |
|---|---|---|
| HTML / CSS / JavaScript | Simulation runs in any browser with no installation or login | Used in the MVP |
| Rule-based model | Honest choice while we have no measured beam data | Used in the MVP |
| ESP32 | Low-cost board that reads sensors, drives LEDs and talks to a laptop over USB or Wi-Fi | Physical model (planned) |
| Flex sensor + DS18B20 | Measure the two causes of the problem: bending and temperature | Physical model (planned) |
| Python + machine learning | Train a model on measured test-bench data | Next stage |
| GitHub | Code, documentation and teamwork | In use |
 
## 📁 11. Repository structure
 
```text
Coherence-AI/
├── README.md                          ← this file
└── docs/
    ├── TECHNICAL_DOCUMENTATION_EN.md  ← technical documentation (EN)
    └── Coherence_AI_Technical_Documentation_EN.pdf
```
 
Folders for the next stage: `firmware/` (ESP32 code), `models/` (AI model), `data/` (sensor data), `assets/` (images and diagrams).
 
## 🧪 12. How to try it
 
No installation is needed: open the [live demo](https://claude.ai/artifact/LH5w8ciL5QVCRAXJADh7M3), scroll to **Live Simulation**, set deformation to 64 % and switch **AI correction** on and off.
 
## ⚠️ 13. Limitations
 
- We have not built a real space solar power station, a working orbital antenna or a real microwave power transmission system.
- The AI does not measure a real radio beam; beam values come from a demonstration model.
- The AI in the MVP is rule-based, not yet a trained neural network.
- The physical model is planned and is not part of the current MVP.
- The system is not flight-ready and not commercially validated.
 
## 🤝 14. How we used AI tools
 
| Tool | What it helped with | What the team did |
|---|---|---|
| Claude (Anthropic) | Website and simulation code, documentation drafts | Gave content and requirements, checked and corrected the result |
| ChatGPT (OpenAI) | README structure and coding help | Checked and edited the text |
| Perplexity | Research on SBSP and phased arrays, questions for the organizers | Checked answers against sources |
 
The idea, the simulation values and all decisions are the team's own.
 
## 📚 15. Sources and licenses
 
1. Caltech — [Space Solar Power Demonstrator (MAPLE), 2023](https://hr.caltech.edu/news/in-a-first-caltechs-space-solar-power-demonstrator-wirelessly-transmits-power-in-space)
2. ESA — [SOLARIS](https://www.esa.int/Enabling_Support/Space_Engineering_Technology/SOLARIS)
3. JAXA — [Microwave wireless power transmission R&D](https://www.kenkai.jaxa.jp/eng/research/ssps/ssps-mssps.html)
4. Meticulous Research — [SBSP market 2025 (estimate)](https://www.meticulousresearch.com/product/space-based-solar-power-market-6895)
5. Global Market Insights — [SBSP market 2025 (estimate)](https://www.gminsights.com/industry-analysis/space-based-solar-power-market)
 
Website code was written for this project with no external code libraries. Fonts: Inter and Space Grotesk (SIL Open Font License). Simulation values come from our own demonstration model.
 
## 👥 16. Team
 
**Team Coherence AI** — four members. Following the competition rules, we show the team name and roles only.
 
| Role | Responsibilities |
|---|---|
| Project lead | Idea, website, presentation, coordination |
| AI & programming | Sensor data, AI model, code |
| Documentation | Technical documentation, README, GitHub |
| Business | Business model, market, customer interviews |
 
## 🏆 17. Competition
 
| | |
|---|---|
| Competition | «Ғылым әлемін ашамыз» 2026–2027 |
| Section | YRYS AI Startup |
| Track | SpaceTech |
| Project | Coherence AI |
| Stage | MVP |
 
## 🎯 18. Our mission
 
> We don't build the power station.
> We build the intelligent system that helps it work better.
 
---
 
**Team Coherence AI** · *A smarter future for space-based solar energy.* 🚀

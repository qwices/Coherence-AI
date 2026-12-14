# Coherence AI — Technical Documentation
 
Coherence AI is a demonstration MVP that shows how correcting the beam direction of a space antenna that heats up and deforms can cut energy loss from 45 % to 8 %.
 
> **Important note.** This is a demonstration simulation. The AI does not measure a real radio beam: it shows conditional data taken from sensors.
 
**Demo website:** [claude.ai/artifact/LH5w8ciL5QVCRAXJADh7M3](https://claude.ai/artifact/LH5w8ciL5QVCRAXJADh7M3) · **GitHub:** [github.com/qwices/Coherence-AI](https://github.com/qwices/Coherence-AI) · **Competition:** «Ғылым әлемін ашамыз» 2026–2027 · YRYS AI Startup · SpaceTech
 
## 1. Project name
 
**Coherence AI**
 
“Coherence” means that the waves from the antenna elements match each other and work in the same phase. When the antenna deforms, this match breaks. The goal of the project is to restore it with AI.
 
## 2. Idea
 
Coherence AI is an AI system that helps the large antennas of space solar power stations avoid losing energy when they heat up or deform.
 
The station collects solar energy and sends it to a receiver on Earth (a rectenna) with a microwave beam. The energy arrives in full only if the beam is aimed precisely. Coherence AI monitors the state of the antenna and corrects the beam direction in time.
 
**Why this matters.** In 2023, Caltech's [MAPLE experiment](https://hr.caltech.edu/news/in-a-first-caltechs-space-solar-power-demonstrator-wirelessly-transmits-power-in-space) used a flexible microwave antenna array in orbit to transmit energy wirelessly in space, and its signal was detected by a receiver on Earth. The beam was steered with no moving parts, by controlling the timing of the elements. The European Space Agency is also studying space solar power through its [SOLARIS](https://www.esa.int/Enabling_Support/Space_Engineering_Technology/SOLARIS) programme. Coherence AI is designed for the deformation problem of exactly this kind of flexible antenna.
 
## 3. Problem
 
When the antenna heats up, the beam drifts away from the receiver and part of the energy is lost. The chain has four steps:
 
1. One side of a space antenna faces the Sun and the other faces cold space, so it heats unevenly and deforms.
2. The phases of the antenna elements no longer match, and the microwave beam drifts.
3. Not all of the energy reaches the receiver.
4. As a result, energy is lost.
 
## 4. Solution
 
The system measures the state of the antenna, analyses it with AI and corrects the beam direction:
 
1. **Monitor** — sensors track the state of the antenna (its temperature and bending).
2. **Read** — the ESP32 reads the data from the sensors (in the physical model, planned; in the web MVP the values are set in the browser).
3. **Analyse** — the AI analyses the deformation.
4. **Correct** — the system adjusts the phase (signal timing) of each antenna element and points the beam back at the receiver. The panel does not need to be straightened mechanically: the beam is steered with no moving parts.
 
## 5. MVP
 
We are not building a real space station. To show the idea, our MVP is a web simulation. A physical model is planned for the final stage.
 
### 5.1. Web simulation
 
An interactive page that runs in the browser (HTML, CSS, JavaScript):
 
- temperature (20–120 °C) and deformation (0–100 %) can be changed; in the “heat bends the panel” mode both change together (deformation, % = temperature, °C − 20; for example, 84 °C → 64 %);
- the antenna, the microwave beam and the receiver are shown on screen;
- when the energy loss exceeds 30 %, the warning “Beam missed the receiver” appears;
- there is an “AI correction” switch: when it is on, the message “AI is correcting the signal” appears and the beam is pointed back at the receiver;
- the beam offset and the lost and received energy are shown in percent, and the loss without AI and with AI is shown as bars;
- the “Demo: 64% deformation” button starts the demonstration scenario in one click;
- the “AI Correction Engine” panel changes together with the simulation and shows the input → AI analysis → output chain in real time.
 
### 5.2. Physical model (planned for the final stage)
 
- **Flexible plastic panel** on a 3D-printed stand — plays the role of the antenna surface;
- **Flex sensor** — measures the bending (deformation) of the panel;
- **Temperature sensor** — measures the temperature of the panel. In the model the panel is heated only to about 20–50 °C, because 3D-printing plastic (PLA) softens at about 60 °C; this value is mapped to the 20–120 °C scale in the simulation;
- **LEDs** — the antenna elements, controlled by the ESP32: green — the beam is on the receiver, yellow — it is drifting, red — it is off the receiver;
- **ESP32** — reads the sensors, sends the data to the laptop over USB or Wi-Fi and changes the LED colours according to the result.
 
The model will be bent or heated by hand to show how the sensor values change. It will not send real microwave energy — it is a safe educational demonstration, powered by USB only.
 
**Safety (competition rule 35).** The model uses no open fire, pyrotechnics or chemicals. Heating is gentle (up to about 50 °C, for example with a hair dryer or warm hand), and if a laser pointer is ever added for the “beam”, it will be class 2 or lower.
 
## 6. Technologies
 
| Technology | Used for | Status |
| --- | --- | --- |
| HTML / CSS / JavaScript | Web simulation and website | Used in the MVP |
| ESP32 | Reads the sensors, sends data to the laptop | Physical model (planned) |
| Temperature sensor | Measuring temperature | Physical model (planned) |
| Flex sensor | Measuring bending (deformation) | Physical model (planned) |
| Python | Data processing and training the AI model | Next stage |
| Machine Learning | A trained AI correction model | Next stage |
| GitHub | Code, documentation and teamwork | In use |
 
**Why we chose these technologies.** Each choice keeps the prototype cheap, safe and easy for anyone to check:
 
- **Flex and temperature sensors** measure the two causes of the problem directly: how much the panel bends and how hot it is.
- **ESP32** is a low-cost microcontroller that can read both sensors, drive the LEDs and send data to a laptop over USB or Wi-Fi.
- **Rule-based model now, machine learning next.** We do not have measured beam data yet, so today's AI is an honest rule-based model. A test bench will give labelled data to train a model in Python.
- **Phase correction.** Like Caltech's MAPLE array, the beam is steered by the timing of each element, with no moving parts, so the panel does not have to be bent back.
- **Web simulation (HTML, CSS, JavaScript)** runs in any browser with no installation or login, so judges and customers can try it from a link.
 
## 7. How the system works
 
In the current MVP the temperature and deformation values are set in the browser; in the physical model they will come from the sensors through the ESP32. If the AI is on, the beam direction is corrected and the beam reaches the receiver again.
 
1. **Sensors** — the flex sensor and the temperature sensor measure the panel.
2. **ESP32** — reads the values and sends them to the laptop.
3. **AI model** — estimates the beam offset and the energy loss.
4. **Correction** — the phase of each element is adjusted and the beam is steered back.
5. **Receiver** — the beam reaches the receiver again.
 
With the AI off, the beam drifts and 45 % of the energy is lost; with the AI on, the loss falls to 8 %. The web simulation can also be shown without the model, using values entered by hand in the browser.
 
## 8. Simulation values
 
The simulation has three parameters; the demonstration is based on the scenario with 64 % deformation.
 
| Parameter | Minimum | Maximum |
| --- | --- | --- |
| Temperature | 20 °C | 120 °C |
| Deformation | 0 % | 100 % |
| Energy loss | 0 % | 85 % |
 
Deformation (%) is the flex sensor reading: 0 % means the panel is flat, 100 % is the largest bend in the model. Energy loss depends only on deformation; temperature affects it through deformation in the “heat bends the panel” mode. When the loss exceeds 30 %, a warning appears on screen.
 
At 64 % deformation:
 
| State | Beam | Message on screen | Offset | Energy loss |
| --- | --- | --- | --- | --- |
| AI off | Drifts, does not fully reach the receiver | “Beam missed the receiver” | 2.40° | 45 % |
| AI on | Pointed back at the receiver | “AI is correcting the signal” | 0.03° | 8 % |
 
## 9. Results
 
With the AI on, energy loss falls from 45 % to 8 %, so the energy reaching the receiver rises from 55 % to 92 %.
 
- The loss drops by 37 percentage points.
- The beam offset drops from 2.40° to 0.03°.
- The user clearly sees the problem (“Beam missed the receiver”) and its solution (“AI is correcting the signal”) on screen.
 
**If the offset is 0.03°, why does an 8 % loss remain?** Deformation damages not only the direction of the beam but also its shape: on a bent panel the positions of the elements change, the beam widens, and part of the energy goes into side lobes. Phase correction brings the beam back to the receiver, but it does not remove this loss completely. The model shows this remainder as 8 %.
 
These results are conditional values from the simulation, not results of a real experiment.
 
## 10. Limitations
 
The project demonstrates the idea, but it does not replace a real system:
 
- **This is a demonstration simulation.** We have not built a real space solar power station, a working orbital antenna or a real microwave power transmission system.
- **The AI does not measure a real radio beam** — it only shows conditional data taken from sensors.
- The AI in the MVP is a rule-based demonstration model, not yet a trained neural network.
- The energy-loss values are based on a predefined model, not on physical measurement.
- The model is small: it does not reproduce the scale, vacuum or radiation of a large antenna in space.
- The flex sensor and the temperature sensor are simple sensors with limited accuracy.
- The system is not flight-ready and has not been validated commercially.
 
## 11. Future plan
 
1. **Data collection** — collect more temperature and deformation data from the model and store it as a table.
2. **AI model in Python** — train a model that predicts the beam offset from the collected data.
3. **ESP32 and web link** — send sensor values to the simulation in real time.
4. **Several sensors** — monitor each part of the antenna separately.
5. **Physical correction** — add a servo motor to the model and really correct the direction of the “beam” (for example, a laser pointer).
6. **Scenario testing** — test the system under different types of deformation.
7. **Better interface** — add charts, data history and several scenarios.
8. **Integration** — study how the system could be combined with real space systems.
 
## 12. Use of AI
 
AI is used in two places in the project: inside the system, to correct the beam, and as a helper tool while building the project.
 
### 12.1. AI in the system
 
The AI in the MVP is not a trained neural network but a rule-based demonstration model. A model trained on real data is the work of the next stage.
 
|  | Now (MVP) | Next stage |
| --- | --- | --- |
| Place in the system | Between the ESP32 and beam correction | Same place |
| Input data | Temperature, deformation | More sensors and measurement history |
| Output | Estimating and correcting the beam offset | Predicting and correcting the offset in advance |
| How it is made | A predefined formula | A model trained in Python on data collected from the model |
 
The demonstration model in the web simulation (d — deformation, %; L — energy loss, %; θ — beam offset, degrees):
 
- **Loss without AI:** L = 85 × (d / 100)^1.425
- **Loss with AI:** L(AI) = L × 8 / 45
- **Offset without AI:** θ = 2.40° × L / 45
- **Offset with AI:** θ(AI) = θ × 0.0125
 
At 64 % deformation: L = 85 × 0.64^1.425 ≈ 45 %, L(AI) = 45 × 8 / 45 = 8 %; θ = 2.40°, θ(AI) = 2.40° × 0.0125 = 0.03°. The AI does not measure a real radio beam: it works with conditional data taken from sensors.
 
### 12.2. AI tools used to build the project
 
AI tools helped us work faster, while the idea, team roles, simulation values and all decisions are the team's own.
 
| Work | When | AI tool | What the AI did | What the team did |
| --- | --- | --- | --- | --- |
| Website | 27 Nov – 4 Dec 2026 | Claude (Anthropic) | Wrote the HTML, CSS and JavaScript code | Gave the content and design requirements, checked the result |
| Technical documentation | 27 Nov – 4 Dec 2026 | Claude (Anthropic) | Wrote the first draft from a prompt, then made corrections | Gave the content and numbers, checked and corrected the text |
| README | During the project | ChatGPT (OpenAI) | Suggested the README structure and text, helped with code | Checked and edited the README |
| Research | During the project | Perplexity | Found information on SBSP and phased-array antennas, helped write prompts and questions for the organizers | Asked the questions, checked the answers against sources |
 
 
 
## 13. Applications
 
Coherence AI is aimed at space solar power, but similar technology could be used in other systems with large antennas:
 
- space solar power stations;
- satellite communication systems;
- large orbital antennas;
- radar systems;
- space telescopes;
- Earth observation systems.
 
## 14. Business model
 
Coherence AI is a future product that works on a **B2B** (business-to-business) model.
 
**Target customers, step by step:**
 
| Stage | Customer | What they need |
| --- | --- | --- |
| Now | University and research labs | An affordable test kit to study how a flexible array deforms and how much energy it loses |
| Next | SBSP startups and space agencies (for example Caltech SSPP, ESA SOLARIS, JAXA, Aetherflux) | Flexible arrays that bend in orbit and must stay aimed at the receiver |
| Later | Satellite and antenna makers | Large deployable antennas for communication, radar and Earth observation face the same shape problem |
 
| Revenue stream | Description |
| --- | --- |
| Software license | Licensing companies to use Coherence AI |
| Subscription | Software updates and technical support |
| Hardware modules | Supplying sensor and control modules |
| Technical consulting | Helping organizations install and set up the system |
| Data analysis service | Analysing antenna performance and sensor data |
 
Prices: **to be validated** with our first customers.
 
**Value proposition:** Coherence AI aims to help future space solar power systems keep the antenna precisely aimed and reduce energy loss.
 
**Market position:** Coherence AI does not build the station itself. It is based on partnerships with station builders and research centres, as a calibration layer for flexible antenna arrays such as MAPLE.
 
### 14.1. Market size
 
| Indicator | Value | Source |
| --- | --- | --- |
| Space-based solar power market, 2025 | USD 0.38 billion (estimate) | Meticulous Research |
| Space-based solar power market, 2025 | USD 0.71 billion (estimate) | Global Market Insights |
| Coherence AI share of the market | to be validated | — |
 
The two reports disagree, so we treat both figures as third-party estimates, not as facts.
 
### 14.2. How we differ from existing solutions
 
| Approach | What it does | Gap |
| --- | --- | --- |
| In-house beam-pointing control | Each SBSP programme builds its own pointing system | Not reusable across arrays and vendors |
| Pilot-signal steering | Corrects the beam from a reference signal sent up from the ground | Reacts to the beam; does not know the antenna's shape or temperature |
| Optical shape measurement | Cameras or lasers measure the surface shape | Measures, but does not correct by itself |
| **Coherence AI** | Shape and temperature sensors on the array + AI estimate of the beam offset + phase correction | Works alongside the others; validation still ahead |
 
### 14.3. Customer interest
 
We have not yet collected customer feedback. Our next step is to interview university space and radio labs and SBSP teams and to record the answers in a contact log. Until then, customer demand is **to be validated**.
 
### 14.4. Growth path
 
1. **MVP** — web simulation (ready); physical sensor model (planned for the final stage).
2. **Measured test bench** — AI trained on real sensor data.
3. **Lab validation** — tests with a small phased array.
4. **Pilot** — with an SBSP or CubeSat team.
 
## 15. Project structure and GitHub
 
The project code and documents are stored in the [github.com/qwices/Coherence-AI](https://github.com/qwices/Coherence-AI) repository. The demo website opens in a browser with no installation.
 
```text
Coherence-AI/
├── README.md                    ← main description (EN)
├── index.html                   ← website + web simulation (GitHub Pages)
├── assets/  videos/             ← images and videos for the website
├── pitch/index.html             ← pitch deck (HTML, 12 slides)
├── submission/                  ← pitch deck PDF and one-pager PDF
├── docs/                        ← technical documentation (EN, .md + .pdf)
└── firmware/coherence_ai/       ← ESP32 sketch for the physical model (not yet tested on hardware)
```
 
Folders to be added in the next stage: `models/` (AI model) and `data/` (sensor data).
 
## 16. Team
 
Following the competition rules, our documents show the team name and roles only.
 
| Role | Responsibilities |
| --- | --- |
| Project lead | Developing the idea, coordinating the team, preparing the website and the presentation |
| AI and programming | Processing sensor data, building the AI correction model and programming |
| Documentation | Preparing the technical documentation, writing the README, organizing the GitHub repository |
| Business | Building the business model, describing the market value, customer interviews |
 
## 17. Competition information
 
| Item | Value |
| --- | --- |
| Competition | «Ғылым әлемін ашамыз» 2026–2027 (“Discovering the World of Science”) |
| Section | YRYS AI Startup |
| Track | SpaceTech |
| Project name | Coherence AI |
| Development stage | MVP |
 
## 18. Our mission
 
Our mission is to contribute to the future of space solar power through intelligent technologies that monitor antennas, keep them precisely aimed and make the whole system more efficient.
 
> We are not building a power station. We are building the intelligent system that helps it work better.
 
## 19. Sources and licenses
 
1. Caltech. [In a First, Caltech's Space Solar Power Demonstrator Wirelessly Transmits Power in Space](https://hr.caltech.edu/news/in-a-first-caltechs-space-solar-power-demonstrator-wirelessly-transmits-power-in-space) (MAPLE experiment, 2023).
2. ESA. [SOLARIS — Space-Based Solar Power for Earth's energy needs](https://www.esa.int/Enabling_Support/Space_Engineering_Technology/SOLARIS).
3. JAXA. [Microwave wireless power transmission R&D (SSPS)](https://www.kenkai.jaxa.jp/eng/research/ssps/ssps-mssps.html).
4. Meticulous Research. [Space-Based Solar Power Market](https://www.meticulousresearch.com/product/space-based-solar-power-market-6895) (2025 estimate).
5. Global Market Insights. [Space-Based Solar Power Market](https://www.gminsights.com/industry-analysis/space-based-solar-power-market) (2025 estimate).
6. Coherence AI demo website: [claude.ai/artifact/LH5w8ciL5QVCRAXJADh7M3](https://claude.ai/artifact/LH5w8ciL5QVCRAXJADh7M3).
7. GitHub repository: [github.com/qwices/Coherence-AI](https://github.com/qwices/Coherence-AI).
 
**Licenses and data.** Simulation values come from our own demonstration model, not from measurements or open datasets. The website code was written for this project and uses no external code libraries. Fonts: Inter and Space Grotesk (SIL Open Font License, via Google Fonts). The ESP32 sketch uses the Adafruit NeoPixel (LGPL-3.0), OneWire (MIT-style license) and DallasTemperature (LGPL-2.1) Arduino libraries. AI tools used are listed in section 12.2.

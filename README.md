# Particle Slingshot

**An interactive, browser-based particle physics game built on research from the ePIC collaboration.**

Pull back a slingshot, or load a shotgun, and fire protons, pions, electrons and muons into a simulated calorimeter. Every shower that lights up the detector follows models and parameters taken from GEANT4 simulations and neural-network studies of the ePIC Longitudinally Segmented Forward Hadronic Calorimeter (LFHCAL).

**Live demo:** https://epic-slingshot.netlify.app/

Available in English and Hungarian. Current version: **v1.3**.

---

## Contents

- [Features](#features)
- [How to play](#how-to-play)
- [The physics behind it](#the-physics-behind-it)
- [Validation](#validation)
- [Known limitations](#known-limitations)
- [Running locally and deploying](#running-locally-and-deploying)
- [Project structure](#project-structure)
- [Research team](#research-team)
- [About ePIC](#about-epic)
- [Magyar leírás](#magyar-leírás)

---

## Features

**Two launchers**
- **Slingshot.** Fires one particle per shot. The pull distance sets the momentum (0–20 GeV/c), and the pull direction sets the vertical angle.
- **Shotgun.** Fires a shell of up to 50 particles (10 by default) at once. Each particle has its own type and its own energy, random between 1 and 20 GeV by default and adjustable one by one. Directions are scattered around the aim with an adjustable Gaussian spread σ.

**Four particle types**, each with its own physics:

| Particle | What it leaves in the detector |
|---|---|
| Proton | Hadronic shower |
| Pion | Hadronic shower with a larger π⁰ (electromagnetic) share |
| Electron | Compact electromagnetic shower starting in the first layers |
| Muon | Straight, minimum ionising track through the whole detector |

**Detector views**
- Side view (z–y) and front view (x–y) of the octagonal detector, in three display modes: **Cells** (digitised response), **Hits** (individual deposits) and **Particle tracks** (true shower structure: charged hadrons, neutrons, π⁰ → γγ sub-showers, δ-electrons).
- **Colouring by particle type.** Checkboxes select which types are coloured; the rest keep the default energy colour scale. In a cell hit by several types, the colours blend by energy share.
- Shots accumulate: different particles can be fired any number of times, and energy deposited in the same cell by different particles adds up.

**Analysis panels**
- **Reconstruction** with each particle's own distilled (PySR) formulas for angle and momentum, compared with the true values.
- **Shower coordinates** in a 3 × 3 grid, laid out like the research figures: global, translated and local frames, each as X–Y, Z–X and Z–Y. Each panel can show the last event or all stacked events, with the incidence direction drawn as a dashed line.
- **Longitudinal energy profile**, layer by layer.
- **Depth statistics** from 1,000 simulated events, broken down by particle. Two modes: one randomly chosen particle per event, or one full shotgun shell per event. The table reports the probability of leaving without interaction, of reaching the last layer, and the mean deepest hit.
- **Shot log** with the true and reconstructed values for every particle.

**Extra pages**
- **Physics.** A bilingual summary of what the research learned with AI from GEANT4 data, with comparison tables and charts for all four particles.
- **Research team.** The people behind the physics, and the ePIC context.

---

## How to play

1. Choose a **launcher** (Slingshot or Shotgun).
   - With the slingshot, choose a **particle**.
   - With the shotgun, build the **shell** with the − / + buttons, and optionally open *Energy of each particle* to edit the energies one by one.
2. Optionally click on the **front view** to set the horizontal (x) target.
3. **Drag backwards** from the launcher and release.
   - Slingshot: the pull distance sets the energy, the pull direction sets the angle. The energy and the incidence angle θ are shown while you pull.
   - Shotgun: dragging only aims; the energies come from the shell. A ±2σ spread cone is shown in the side view and a 2σ circle on the detector face.
4. Use **Fire straight** for a precise shot at zero vertical angle. With the slingshot it uses the energy set on the slider.
5. Switch between **Cells / Hits / Particle tracks**, turn on **colouring by particle type**, and use **Clear detector** to start over.

---

## The physics behind it

### Detector geometry
- Octagonal calorimeter with **60 layers** of 20.5 mm and **108 × 108 cells** of 48.6 mm.
- The published ranges (x −2596.03 … 2601.03, y −2599.80 … 2599.80, z 3662.4 … 4871.9 mm) are the **centres of the outermost cells**. In the research data z − 3649 runs from exactly 13.4 to 1222.9 mm.
- Coordinates are in mm; the slingshot sits at the origin, and particles travel along +z.

### Taken directly from the research

| Ingredient | Used in the game for |
|---|---|
| Range formula **R ≈ 26838.85 · E<sup>0.9528</sup>** | Visible ionisation per layer (dE/dx ≈ 0.8–0.9 MeV per layer); R / 29.5 gives the true stopping distance (≈ 0.9 m at 1 GeV, typical of an iron-like absorber) |
| Hit count per momentum bin (mean and spread) | Number of hits per proton shot (pions scaled by 0.86) |
| Distilled energy formulas, e.g. **p ≈ 29.5 · E<sub>sum</sub> + 0.0024 · r** (proton) | Visible energy, as the inverse of each particle's absolute-frame formula |
| Distilled angle formulas, e.g. **θ ≈ 1.008 · θ<sub>centroid</sub>** (proton) | Angle reconstruction shown for each shot |
| Translation and rotation formulas | The three coordinate frames (global, translated, local); the local frame is rotated with the true incidence direction, as in the research |
| Stacked 1,000-event figure | Shower shape: forward-only particles within ~250 mm of the axis, narrowing after ~600 mm |

### Shower model by particle
- **Protons and pions.** Hadronic cascade with a nuclear interaction length λ<sub>I</sub> ≈ 180 mm, fitted to the hit table and close to iron.
  - Secondary particles carry ~0.35 GeV/c mean transverse momentum.
  - π⁰ → γγ decays start compact electromagnetic sub-showers (X<sub>0</sub> ≈ 18 mm, R<sub>M</sub> ≈ 17 mm).
  - Pions have a 1.2× longer interaction length and 15% charge exchange to π⁰.
- **Electrons.** An electromagnetic shower that starts after ~0.7 X<sub>0</sub>, is narrow at first and widens with depth.
- **Muons.** A straight track with ~0.9 MeV per layer, calibrated to the measured median hit energy of 0.73 MeV, plus δ-electrons and multiple scattering (θ<sub>0</sub> ≈ 13.6 MeV / p · √(x / X<sub>0</sub>)). A muon stops only when its range runs out.

---

## Validation

The simulation was checked against the research values:

| Quantity | Game | Research |
|---|---|---|
| Proton angle reconstruction, R² | 0.997–0.998 | 0.996 |
| Proton hits per momentum bin | within ~6% (−13% at 10 GeV) | hit table |
| Muon momentum error at 5 / 10 / 15 GeV/c | 5.5 / 1.3 / 4.5 GeV/c | 5.5 / 1.1 / 4.3 GeV/c |
| Muon hit energy, median | 0.73 MeV | 0.73 MeV |
| Electron mean depth | 175 mm | 179 mm |
| Electron momentum R² (absolute frame) | 0.928 | 0.935 |
| Pion / proton visible-energy ratio | 1.19 | 1.19 |

An automated audit of 864 runs (4 particles × 6 energies × 3 impact points, ~150,000 hits) also passed:
- every hit lies at a cell centre, with no duplicate cells and no non-finite values;
- visible energy never exceeds the incoming momentum;
- all depths stay inside the detector.

---

## Known limitations

- **Electron local-frame formula.** It uses the centroid angle in the local frame, whose exact definition could not be reproduced, so it overestimates by about 25–30%. The absolute- and translated-frame formulas are accurate.
- **Hadronic shower depth.** Hadronic showers are on average about 13% shallower than the measured 435 mm, because the narrowing envelope taken from the measured figure caps their deep part.
- **Estimated hit counts.** Electron (~136) and muon (~50) hit counts are estimated from the sizes of the combined datasets.
- **Formulas are not laws.** The distilled formulas approximate the networks' behaviour in this simulation; they are not physical laws.
- **Momentum vs. energy.** The value set in the game is the incoming momentum p (GeV/c), which the research also calls "energy".

---

## Running locally and deploying

The whole application is a **single, self-contained HTML file** with no build step and no dependencies. The only external resource is the IBM Plex font from Google Fonts, which falls back to system fonts.

**Run locally**

```bash
# option 1: open index.html directly in a browser

# option 2: serve it locally
python3 -m http.server 8000
# then open http://localhost:8000
```

**Deploy**
- **Netlify:** drag the folder containing `index.html` onto the Netlify dashboard, or connect the GitHub repository; no build command is needed.
- **GitHub Pages:** enable Pages for the repository (branch `main`, root folder).

---

## Project structure

```
.
├── index.html   # the complete application (HTML, CSS and JavaScript)
└── README.md
```

Inside `index.html` the script is organised into sections:

1. **Detector geometry:** cell grid, octagon, layer centres.
2. **Physics:** particle types, range and dE/dx, hit statistics, distilled reconstruction formulas, and the shower simulation for each particle (hadronic cascade, EM shower, muon track).
3. **Analysis:** centroid, translated and local coordinate transformations, reconstruction.
4. **Language:** English / Hungarian texts, the Physics page content and the team data.
5. **Game and visualisation:** launchers, flight, digitisation, canvas views, coordinate panels, statistics, shot log.

---

## Research team

| Name | Role | Institution | Contribution |
|---|---|---|---|
| Gábor Dávid | Research Professor, Nuclear and Particle Physics | Stony Brook University, Brookhaven National Laboratory | Concept, Physics |
| Norbert Novitzky | Relativistic Nuclear Physics Group, High Energy Nuclear Physics | Oak Ridge National Laboratory | Concept, Physics |
| Sofiya Kolesnyk | Physics student | University of Debrecen | Analysis, Physics, Coding |
| Tamás Majoros | Researcher | University of Debrecen | Concept, Physics, Coding, Simulated data generation |
| Tamás Menyhárt | PhD student, computer scientist, researcher | University of Debrecen | Artificial intelligence, Coding, Simulated data generation |
| Martin Sándor Tibor | PhD student, computer scientist, researcher | University of Debrecen | Artificial intelligence, Coding |
| Róbert Lakatos | Computer scientist, hobby researcher | University of Debrecen | Concept, Artificial intelligence, Coding |
| Claude AI | Artificial intelligence | Anthropic | Coding, Global Expert |
| Gemini | Artificial intelligence | Google | Coding, Global Expert |

---

## About ePIC

Particle Slingshot is a result of developments made within the ePIC programme.

> ePIC is a collaboration of hundreds of scientists and engineers united in a quest to understand the structure of the matter we are all made of — and indeed 99% of the visible matter that makes up our universe. We are working together to build the world's most sophisticated particle detector for analyzing collisions between electrons and protons and other nuclei.

---

## License

The license has not been chosen yet. Until a license is added, all rights are reserved by the authors.

---

## Magyar leírás

A **Részecske Csúzli** egy böngészőben futó, interaktív részecskefizikai játék, amely az ePIC együttműködés keretében végzett kutatásokra épül. Csúzlival vagy sörétes puskával protonokat, pionokat, elektronokat és müonokat lőhetsz egy szimulált kaloriméterbe. A felvillanó záporok az ePIC LFHCAL detektoráról készült GEANT4-szimulációk és neurálishálós vizsgálatok modelljeit és paramétereit követik.

**Élő változat:** https://epic-slingshot.netlify.app/

**Főbb funkciók**
- **Csúzli:** lövésenként egy részecske.
- **Sörétes puska:** legfeljebb 50 részecskés töltet, részecskénként állítható energiával és állítható szórással.
- **Négy részecsketípus**, mindegyik a saját fizikájával: hadronzápor, elektromágneses zápor, illetve minimálisan ionizáló nyom.
- **Cella-, hit- és részecskepálya-nézet**, részecsketípus szerinti színezéssel, amelyet jelölőnégyzetekkel lehet típusonként be- és kikapcsolni.
- **Rekonstrukció** a lepárolt (PySR) képletekkel, **záporkoordináták** három keretben, **mélységi statisztika** sok eseményből.
- **Fizika oldal:** kétnyelvű összefoglaló a kutatás eredményeiről.
- **Kutatócsoport oldal.**

**Helyi futtatás:** nyisd meg az `index.html`-t a böngészőben, vagy indíts egy helyi szervert a `python3 -m http.server 8000` paranccsal. Telepítés és fordítás nem kell.

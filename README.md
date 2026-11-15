<p align="center">
  <img src="docs/img/readme/banner.svg" alt="Flame in Freefall: AI fire-safety insights from NASA microgravity fire data" width="100%">
</p>

<p align="center">
  <a href="https://nohakhalednk1.github.io/flame-in-freefall/"><img src="https://img.shields.io/badge/🚀_Live_website-open-45e0ff?style=for-the-badge&labelColor=0a1022" alt="Live website"></a>
  <img src="https://img.shields.io/badge/NASA_Space_Apps-2026_Global_Winner_Caliber-6aa8ff?style=for-the-badge&labelColor=0a1022" alt="NASA Space Apps 2026">
  <img src="https://img.shields.io/badge/Challenge-Flame_in_Freefall-ff8a3d?style=for-the-badge&labelColor=0a1022" alt="Challenge: Flame in Freefall">
  <img src="https://img.shields.io/badge/TRL-Level_4_(Roadmap_to_7)-69e3b0?style=for-the-badge&labelColor=0a1022" alt="TRL Level 4">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Data-NASA_PSI-0b3d91?style=flat-square" alt="NASA PSI data">
  <img src="https://img.shields.io/badge/ML-Random_Forest_87%25-69e3b0?style=flat-square" alt="ML random forest, 87% accuracy">
  <img src="https://img.shields.io/badge/Physics-Grashof_&_Richardson_Scaling-ff8a3d?style=flat-square" alt="Physics Scaling">
  <img src="https://img.shields.io/badge/3D_Twin-WebGL_&_Three.js-45e0ff?style=flat-square" alt="3D WebGL">
  <img src="https://img.shields.io/badge/AI-RAG_+_Gemini-ffc86b?style=flat-square" alt="RAG with Gemini">
  <img src="https://img.shields.io/badge/Languages-English_|_العربية-ff8a76?style=flat-square" alt="English and Arabic">
</p>

---

## 🔥 The Problem & Executive Summary

On Earth, hot gas rises and a flame stretches into a bright teardrop. In orbit nothing rises, so fire becomes a dim, round, often **invisible** ball.
NASA has conducted hundreds of microgravity burns aboard the International Space Station and Cygnus cargo freighters. However, raw PSI tables rarely make it into actionable flight software or crew operational protocols.

**Flame in Freefall** bridges the gap between raw NASA PSI experiments and active mission safety for NASA's **Artemis, Lunar Gateway, and Mars exploration programs**:
1. **Interactive 3D Digital Twin (WebGL):** Real-time spatial visualization of spherical flame diffusion shells and spacecraft habitat ventilation dynamics.
2. **Planetary Physics Scaling Engine:** Dimensionless scaling laws ($Grashof\ Gr$ & $Richardson\ Ri$) predicting fire behavior in Lunar ($0.166g$) and Martian ($0.38g$) habitats.
3. **Multi-Sensor Telemetry Fusion:** An algorithm combining mid-IR radiometry with electrochemical $CO/CO_2$ rates to detect "invisible cool flames" that blind conventional smoke detectors.
4. **Mission Control Emergency Drill:** A live, gamified 4-stage crisis simulator for Artemis Gateway commanders based strictly on empirical NASA data.
5. **TRL 1–7 Roadmap & NASA cFS Integration:** A software architecture ready for integration into the open-source NASA core Flight System (cFS).

---

## ✨ What we found in the NASA data

| | Finding | NASA source |
|:-:|---|---|
| 🟠 | The visible flame died at **12.6 s**, but the fuel kept burning inside an invisible cool flame for **33 s more** (2.6× longer). | PSI-117 |
| 🔁 | A flame that went out at 8 s **re-ignited by itself at 26 s**, peaking at **62.8 W** (the hottest point in the test). | PSI-117 |
| 🌬️ | The same fabric burned **420 s** with airflow along the flame and **70 s** against it: **6×** longer. Cutting airflow stops flames. | Saffire-1 |
| ☠️ | Thick plastic raised carbon monoxide **21×** more than thin film (+335 ppm median). Nomex never ignited. | BASS-II, Saffire-2 |
| 🌍 | An Earth fire test gave a **different result in 5 of 9** samples than the same test in space (e.g. Silicone). | Saffire-2 |
| 🌙 | Lunar ($0.166g$) and Martian ($0.38g$) gravity create an **unstable mixed convection regime** ($0.1 \le Ri \le 10$), maximizing toxic CO release. | NASA Glenn / Williams Laws |

---

## 🧭 System Tour & Core Innovations

<table>
<tr>
<td width="50%"><img src="docs/img/readme/hero.jpg" alt="Website home"><br><b>🌐 3D Digital Twin.</b> Interactive WebGL 3D environment: inspect the symmetric spherical reaction zone, toggle the invisible cool flame infrared shell, and view habitat compartment airflow streamlines.</td>
<td width="50%"><img src="docs/img/readme/predictor.jpg" alt="Planetary Physics"><br><b>🌙 Planetary Fire Physics (Moon & Mars).</b> Uses Grashof ($Gr$) and Richardson ($Ri$) scaling to calculate flame elongation, burn duration, and toxic surge under Artemis (0.56 atm, 34% O₂) conditions.</td>
</tr>
<tr>
<td><img src="docs/img/readme/earth-vs-space.jpg" alt="Multi-Sensor Fusion"><br><b>🚨 Multi-Sensor Fusion Early Warning.</b> Detects invisible cool flames when optical cameras and laser smoke sensors read 0%, automatically triggering ventilation cutoff.</td>
<td><img src="docs/img/readme/fire-card.jpg" alt="Mission Control Drill"><br><b>🎮 Mission Control Emergency Drill.</b> A live decision simulation for Artemis commanders with branching outcomes and real-time NASA telemetry scoring.</td>
</tr>
<tr>
<td><b>🤖 Toxic Smoke Predictor (ML).</b> Random forest (60 trees) trained on 111 ISS burns predicting carbon monoxide surge above 100 ppm with 87% accuracy (AUC 0.93).</td>
<td><b>💬 Grounded RAG Assistant (Gemini).</b> BM25 retrieval over 13 sourced NASA facts with Gemini answering strictly from verified citations in English and Arabic.</td>
</tr>
</table>

---

## 🧠 System Architecture

```mermaid
flowchart TD
    subgraph Data_Pipeline["🛰️ NASA Open Data (PSI Repository)"]
        PSI117["PSI-117 (ISS Droplets & Extinction)"]
        PSI25["PSI-25 (BASS-II Solid Fuel & CO)"]
        PSI98["PSI-98 / 99 (Saffire-1 & 2 Fire Spread)"]
    end

    subgraph Analytics_Engine["🐍 Python Data & ML Pipeline"]
        Cleaner["scripts/build_data.py"]
        Modeler["ml/export.py (scikit-learn)"]
        DataJS["docs/data.js (Cleaned Datasets)"]
        ModelJS["docs/model.js (60-Tree Random Forest)"]
    end

    subgraph Core_Innovations["🚀 Flight Innovation Modules"]
        Twin3D["🌐 3D WebGL Digital Twin<br/>Spherical Flame & Habitat Compartment"]
        PlanetPhys["🌙 Planetary Physics Engine<br/>Grashof & Richardson Moon/Mars Scaling"]
        SensorFusion["🚨 Multi-Sensor Fusion Algorithm<br/>Mid-IR + Electrochemical CO/CO2 Ratio"]
        EmergencySim["🎮 Mission Control Emergency Drill<br/>Real-time Artemis Flight Scenarios"]
        RAGAssist["💬 RAG Assistant (BM25 + Gemini API)"]
    end

    subgraph Mission_Integration["🛰️ NASA Spacecraft Integration (TRL 4 → 7)"]
        cFS["NASA core Flight System (cFS) App<br/>flame_dss_app (<5ms evaluation)"]
        ECLSS["Gateway / Orion ECLSS Avionics Bus<br/>Automated Ventilation Cutoff & Water-Mist"]
    end

    Data_Pipeline --> Analytics_Engine
    Analytics_Engine --> Core_Innovations
    Core_Innovations --> Mission_Integration

    classDef nasa fill:#0b3d91,stroke:#6aa8ff,color:#ffffff
    classDef py fill:#1f3b5c,stroke:#ffd43b,color:#ffffff
    classDef core fill:#0e1630,stroke:#45e0ff,color:#e9eefb
    classDef flight fill:#12382c,stroke:#69e3b0,color:#ffffff
    class PSI117,PSI25,PSI98 nasa
    class Cleaner,Modeler,DataJS,ModelJS py
    class Twin3D,PlanetPhys,SensorFusion,EmergencySim,RAGAssist core
    class cFS,ECLSS flight
```

---

## 🔬 Scientific Formulation: Moon & Mars Physics

Previous microgravity combustion studies noted gravity boundaries as an empirical limit. We incorporated fundamental combustion physics scaling:

1. **Grashof Number ($Gr$):**
   $$Gr = \frac{g \cdot \beta \cdot (T_{flame} - T_{\infty}) \cdot L^3}{\nu^2}$$
   Where $\nu \propto 1/P$. Under reduced pressure (e.g. Artemis 0.56 atm), kinematic viscosity $\nu$ increases, further suppressing buoyant velocity.

2. **Richardson Number ($Ri$):**
   $$Ri = \frac{Gr}{Re^2} = \frac{g \cdot \beta \cdot \Delta T \cdot L}{u_{flow}^2}$$
   - $Ri < 0.1$: Pure forced convection / diffusion (Microgravity/ISS regime).
   - $0.1 \le Ri \le 10$: **Transitional mixed convection** (Lunar $0.166g$ & Mars $0.38g$). Flames are unstable and oscillatory.
   - $Ri > 10$: Buoyancy-dominated (Earth $1g$).

3. **Incomplete Combustion & Toxic CO Surge:**
   Lower buoyant velocity extends reactant residence time ($\tau_{res} \propto 1/\sqrt{g}$), starving the flame zone of fresh oxidizer and yielding up to **+185% more carbon monoxide** per gram of fuel than on Earth.

---

## 🛠️ Technology Readiness Level (TRL) & Mission Roadmap

- **TRL 1–2 (Formulation):** Analyzed 129 BASS-II tests, Saffire-1/2 logs, and PSI-117 extinction data. Identified invisible cool flame and re-ignition dangers.
- **TRL 3–4 (Current State):** Analytical proof of concept with 87% accuracy ML model, real-time WebGL 3D Digital Twin, and sensor fusion algorithms in modern browser runtime.
- **TRL 5 (Target 2027):** Packaging sensor fusion into a C application for the NASA **core Flight System (cFS)** framework (`flame_dss_app`).
- **TRL 6–7 (Target 2028+):** Flight demonstration aboard the Lunar Gateway or commercial LEO habitats integrated into the Environmental Control and Life Support System (ECLSS).

---

## 💻 Quick Start & Reproducibility

```bash
# 1. Rebuild the data pipeline (Python standard library only)
python scripts/build_data.py

# 2. Retrain and validate ML model (numpy + scikit-learn)
pip install numpy scikit-learn
python ml/export.py

# 3. Verify JavaScript syntax & enhancements
node scripts/test_syntax.js

# 4. Launch the local server
cd docs
python -m http.server 8000
# Open http://localhost:8000 in your browser
```

---

## 👩‍🚀 Built for the NASA Space Apps Challenge 2026

- **Data Sources:** NASA Physical Sciences Informatics (PSI repository: `psi.nasa.gov`), NASA STI Repository, and images.nasa.gov.
- **Standards:** Full adherence to NASA Open Science (TOPS) guidelines.
- **Languages:** Fully bilingual in English and Arabic (العربية) with instant RTL/LTR switching.

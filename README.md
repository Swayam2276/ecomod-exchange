# EcoMod Exchange — Modular Device Architecture & Component-Swap Marketplace

**Course:** 2026CSAE102 — Technology and Sustainability (B.Tech I Year, Semester I, SCSET, Bennett University)  
**Team Name:** Team Cyber Pulse  
**Milestone:** Milestone 2 — Project Design, Development & Demonstration (12 Marks)  
**Live Deployment:** https://swayam2276.github.io/ecomod-exchange/  
**Repository:** https://github.com/Swayam2276/ecomod-exchange

---

## Project Overview

Conventional smartphones and laptops rely on glued internal assemblies that drive planned obsolescence, inflating global IT e-waste to **4.6 million tonnes annually** with a global lithium-ion battery recycling rate **below 5%**. While existing modular hardware brands such as Fairphone and Framework prove repairability is technically possible, their premium pricing leaves students and budget consumers underserved.

**EcoMod** bridges this software and affordability gap through a dual-component ecosystem:
1. **Hardware Blueprint (EcoPin-6 Slide-and-Lock Cartridge):** An open, standardized 4500mAh Li-Po battery bay with aluminum guide rails and a 6-pin spring-loaded pogo-pin connector eliminating factory adhesives.
2. **EcoMod Exchange (Web Marketplace & Diagnostic Engine):** A localized peer-to-peer (P2P) component-swapping platform built for Greater Noida / Delhi NCR students and independent repair shops, enforcing a strict **>= 75% State of Health (SoH)** safety floor and routing degraded cells to certified recyclers.

---

## Milestone 2 Implemented Modules (`index.html`)

| Module | Key Functionality | Sustainability / Technical Value |
| :--- | :--- | :--- |
| **Live SDG Impact Dashboard** | Real-time counters for *Modules Swapped*, *E-Waste Diverted (kg)*, *Li-Ion Cells Saved*, and *CO2e Prevented* with `localStorage` persistence and one-click *Reset Demo*. | Quantifies SDG 12, SDG 9, and SDG 13 outcomes during live faculty demos. |
| **P2P Marketplace** | 6 Greater Noida / NCR listings in INR, live keyword search, category/SoH/trade-mode filters, EcoPin-6 verification badges, and interactive Buy/Swap confirmation modal. | Lowers student repair costs and encourages hyper-local campus handoffs. |
| **List a Module + Safety Gate** | Validated listing form with interactive SoH slider (50%–100%). Automatically blocks P2P resale below 75% SoH and triggers a **Certified Recycling Handoff** with a ₹250 swap credit token. | Prevents thermal-runaway risks from degraded cells while feeding certified recycling streams. |
| **Health & Pin Checker** | Live battery telemetry calculator (capacity, cycle count, internal resistance, 6-pin continuity), animated SVG SoH gauge, resale price estimator, 3 presets, and one-click pre-fill to the listing form. | Translates raw EEPROM & multimeter measurements into transparent student pricing. |
| **3D Hardware Blueprint** | Interactive isometric SVG CAD blueprint of the EcoMod chassis bay and removable battery cartridge with animated **Exploded** vs. **Locked-In** states, clickable hotspots, and clickable **EcoPin-6 (Pins 1–6)** specs. | Demonstrates hardware feasibility based on Milestone 1 mobile technician feedback. |

---

## Repository Structure

```text
ecomod-exchange/
├── index.html                                 # Complete self-contained Milestone 2 web prototype
├── README.md                                  # Project overview, live links, setup, and SDG mapping
├── CONTRIBUTIONS.md                           # Verified individual contribution log (Team Cyber Pulse)
├── .gitignore                                 # Standard macOS & VS Code ignore rules
├── docs/
│   ├── EcoMod_M2_Design_and_Pilot.pdf         # Architecture, workflow, EcoPin-6 specs & 8-case pilot matrix
│   ├── EcoMod_M2_Business_Model_Canvas.pdf    # 1-page Landscape Business Model Canvas + SDG impact strip
│   └── EcoMod_M2_Video_Script.md              # Timed 120-second progress reel narration & screen-cue script
└── screenshots/
    └── CAPTURE_GUIDE.txt                      # UI evidence capture guide for pilot verification images
```

---

## Team Cyber Pulse & Roles

| Name | Roll Number | Milestone 2 Primary Responsibility |
| :--- | :--- | :--- |
| **Swayam** (Team Leader) | `S26CSEU3364` | Prototype integration (`index.html`), GitHub repository setup, GitHub Pages live deployment, LMS submission coordination |
| **Saurav Balhara** | `S26CSEU3354` | System Architecture diagram, Dual-Gate Safety & Swap workflow, EcoPin-6 electrical/mechanical specifications |
| **Rajiv Ranjan** | `S26CSEU3340` | Functional verification & pilot test matrix (8 test cases), UI screenshot documentation, `CONTRIBUTIONS.md` log |
| **Abhav Thapar** | `S26CSEU3356` | 1-Page Business Model Canvas (unit economics & SDG impact) and 90–150s progress video script & voiceover coordination |

---

## Running Locally

No external build tools, Node modules, or paid APIs are required:
1. Clone or download this repository:
   ```bash
   git clone https://github.com/Swayam2276/ecomod-exchange.git
   ```
2. Open `index.html` directly in any modern browser (Chrome, Safari, Edge, Firefox) or preview using VS Code **Live Server**.
3. Use the **Reset Demo** button in the top-right header anytime to restore the default Greater Noida pilot dataset.

---

## UN SDG Alignment

- **SDG 12 (Responsible Consumption & Production — Primary):** Extends smartphone/laptop lifecycles and diverts rare-earth minerals and lithium-ion cells from landfills.
- **SDG 9 (Industry, Innovation & Infrastructure):** Establishes open, tool-free `EcoPin-6` slide-and-lock modular hardware specifications.
- **SDG 13 (Climate Action):** Lowers embodied greenhouse gas emissions by reducing premature manufacturing of replacement consumer devices.

# 5V-to-3.3V Linear Regulator Breakout PCB (AMS1117-3.3)

A compact, breadboard-friendly **5V-to-3.3V linear voltage regulator breakout board** designed from scratch in **EasyEDA**. This is my first complete end-to-end PCB design—covering schematic capture, DRC debugging, 2D routing, 3D visualization, and manufacturing file generation.

[![3D PCB Render](./3D%20View.jpeg)](./3D%20View.jpeg)
*Click the image or [`3D View.jpeg`](./3D%20View.jpeg) to view full size.*

## Overview
- **Input Voltage:** 5V DC (via 2-pin 2.54mm header `H1`)
- **Output Voltage:** Regulated 3.3V DC (via 2-pin 2.54mm header `H2`)
- **Output Current Rating:** Up to 1A (AMS1117-3.3 regulator rating, thermal-dependent)
- **Design Tool:** EasyEDA
- **Component Count:** 8 components (SMD 0805 passives + SOT-223 regulator + 2.54mm TH headers)

## Schematic & PCB Layout

### Final Schematic
[![Final Schematic](./Schematic.jpeg)](./Schematic.jpeg)
*Click the image or [`Schematic.jpeg`](./Schematic.jpeg) to view full size.*

### 2D PCB Routing
[![2D PCB Layout](./PCB.jpeg)](./PCB.jpeg)
*Click the image or [`PCB.jpeg`](./PCB.jpeg) to view full size.*

## Circuit Design Details
- **Voltage Regulator (`U1`):** `AMS1117-3.3` (SOT-223) fixed 3.3V LDO regulator. Pin 1 connects to `GND`, Pin 3 receives `5V` (`VIN`), and both Pin 2 and the top metal tab (Pin 4) connect to the `3.3V` output rail (`VOUT`) for proper connectivity and thermal dissipation.
- **Input Filtering (`C1`):** `10µF` 0805 ceramic capacitor across `5V` and `GND` to reduce incoming supply ripple.
- **Output Decoupling (`C2`, `C3`):** Parallel `10µF` and `100nF` 0805 ceramic capacitors across `3.3V` and `GND` for LDO stability and high-frequency noise suppression.
- **Power Indicator (`R1`, `LED1`):** Red 0805 SMD LED in series with a `1kΩ` current-limiting resistor (`3.3V → R1 → LED1 → GND`).
- **Headers (`H1`, `H2`):** Standard 2.54mm pitch 2-pin headers for easy breadboard prototyping.

## Bill of Materials (BOM)
Download the exported spreadsheet here: [`BOM_Board1_Schematic.xlsx`](./BOM_Board1_Schematic.xlsx)

| Designator | Function | Part Number (MPN) | EasyEDA / LCSC Part # | Package / Footprint | Qty |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `U1` | 3.3V 1A LDO Voltage Regulator | `AMS1117-3.3` | `C6186` | SOT-223 | 1 |
| `C1, C2` | 10µF 25V X5R Ceramic Capacitors | `CL21A106KAYNNNE` | `C15850` | 0805 SMD | 2 |
| `C3` | 100nF 50V X7R Ceramic Capacitor | `CC0805KRX7R9BB104` | `C49678` | 0805 SMD | 1 |
| `R1` | 1kΩ ±1% Current-Limiting Resistor | `0805W8F1001T5E` | `C17513` | 0805 SMD | 1 |
| `LED1` | Red Power Indicator LED | `NCD0805R1` | `C84256` | 0805 SMD | 1 |
| `H1, H2` | 2-Pin 2.54mm Input/Output Headers | `PZ254V-11-02P` | `C492401` | HDR-TH 1×2P (2.54mm) | 2 |

## Beginner Debugging Notes (Mistakes Caught & Fixed)
As a beginner building my first board, reviewing my early drafts caught three critical errors before layout and fabrication:

1. **Floating Pin 4 (`VOUT`) on `AMS1117-3.3`:** EasyEDA exposes the SOT-223 heatsink tab as Pin 4 (`VOUT`). It was initially left unconnected; tying it directly to the `3.3V` rail alongside Pin 2 clears DRC warnings and aids heat dissipation.
2. **Resistor and LED wiring error:** On the first draft, `R1` (`1kΩ`) sat in series with the main `3.3V` output header (`H2`) while `LED1` connected directly across `3.3V` and `GND`. Rewiring `H2` directly to `3.3V` and placing `R1` vertically in series above `LED1` fixed both the output current choke and LED overcurrent hazard.
3. **Ground routing over Pin 4:** A routed `GND` wire loop initially passed straight across `U1` Pin 4's endpoint. Replacing the loop with clean local `GND` symbols removed the short-circuit risk and improved schematic readability.

## Repository Contents (Click to View / Download)
- [`3D View.jpeg`](./3D%20View.jpeg) — 3D rendered preview of the finished PCB
- [`3D_PCB.step`](./3D_PCB.step) — 3D STEP CAD model for enclosure/mechanical inspection
- [`BOM_Board1_Schematic.xlsx`](./BOM_Board1_Schematic.xlsx) — Bill of Materials spreadsheet
- [`Gerber_PCB.zip`](./Gerber_PCB.zip) — Fabrication-ready Gerber archive
- [`PCB.jpeg`](./PCB.jpeg) — 2D routed PCB layout image
- [`Schematic.jpeg`](./Schematic.jpeg) — Final circuit schematic image

## Opening / Reusing This Project
1. **Fabrication:** Download [`Gerber_PCB.zip`](./Gerber_PCB.zip) and upload it directly to your PCB manufacturer without extracting it.
2. **3D Mechanical Check:** Open [`3D_PCB.step`](./3D_PCB.step) in Fusion 360, FreeCAD, SolidWorks, or any STEP viewer.
3. **Parts List:** Open [`BOM_Board1_Schematic.xlsx`](./BOM_Board1_Schematic.xlsx) to review component values and sourcing references.

## Author
**Ragavi B** — B.E. Electronics & Communication Engineering

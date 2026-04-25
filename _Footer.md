
<h1><b>6.4 Flow chart</b></h1>
```mermaid
flowchart TD
    A([Start]) --> B[Clipping of paper]
    B --> C[Image insertion]
    C --> D{Detection of format}

    D -- Not Proper --> E[LED red on]
    E --> C

    D -- Proper --> F[LED green on]
    F --> G[Converting to machine level]
    G --> H{Servo on}

    H --> I[Stepper X on]
    H --> J[Stepper Y on]

    I --> K[Servo off]
    J --> K

    K --> L{"Process completion?"}

    L -- NO --> H
    L -- YES --> M[LED screen off]

    M --> N([Stop])
```

<h1><b>6.12D Sketches of all parts</b></h1>

<h1><b>3.1 Bill of Material</b></h1>
# XY Plotter CNC Drawing Machine

## Bill of Materials (BOM)

| S.No | Part Name              | Material     | Qty | Unit            | Dimensions            |
|------|-----------------------|--------------|-----|-----------------|----------------------|
| 01   | MDF Sheet 18mm        | MDF          | 1   | Sheet (A2)      | 600×400×18 mm        |
| 02   | MDF Sheet 6mm         | MDF          | 1   | Sheet (A2)      | 600×400×6 mm         |
| 03   | NEMA17 Stepper Motor  | —            | 2   | Pcs             | 42×42×34 mm          |
| 04   | EasyDriver v4.4       | —            | 2   | Pcs             | PCB board            |
| 05   | SG90 Micro Servo      | —            | 1   | Pcs             | 23×12×29 mm          |
| 06   | ESP32 DevKit V1       | —            | 1   | Pcs             | PCB board            |
| 07   | 12V 2A DC Adapter     | —            | 1   | Pcs             | DC 5.5mm jack        |
| 08   | GT2 Timing Belt 6mm   | Rubber       | 2   | Metre each      | 6 mm width           |
| 09   | GT2 20T Pulley        | Aluminium    | 4   | Pcs             | 5 mm bore            |
| 10   | 8mm Linear Rod        | Steel        | 4   | Pcs             | Ø8 × 500 mm          |
| 11   | LM8UU Linear Bearing  | Steel        | 8   | Pcs             | Ø15 × 24 mm          |
| 12   | 625ZZ Ball Bearing    | Steel        | 4   | Pcs             | Ø16 × 5 mm           |
| 13   | M3 Bolt + Nut Set     | Steel        | 30  | Pcs             | M3 × 8/10/12 mm      |
| 14   | M4 Bolt + Nut Set     | Steel        | 20  | Pcs             | M4 × 16/20 mm        |
| 15   | 100µF 16V Capacitor   | Electrolytic | 2   | Pcs             | Ø6 × 12 mm           |
| 16   | Breadboard (Large)    | —            | 1   | Pcs             | 830 tie-points       |
| 17   | Jumper Wire Set       | Copper       | 1   | Set (65 pcs)    | M-M, M-F, F-F        |
| 18   | USB-A to Micro USB    | —            | 1   | Pcs             | 1 m cable            |
| 19   | Pen / Marker Refill   | —            | 5   | Pcs             | Ø8 mm standard       |
| 20   | A4 Drawing Paper      | 80gsm        | 1   | Pack (100)      | 210 × 297 mm         |

---

## Total Cost Estimate

| Category           | Cost (₹)     |
|------------------|-------------|
| Mechanical       | 1,200 – 2,000 |
| Electronics      | 900 – 1,600   |
| Fasteners & Wires| 300 – 500     |
| Consumables      | 100 – 200     |
| **TOTAL**        | **2,500 – 4,300** |

---

## Notes
- This project is a DIY XY Plotter CNC drawing machine.
- Uses ESP32 for control and EasyDriver for stepper motors.
- Suitable for drawing, plotting, and basic CNC experiments.

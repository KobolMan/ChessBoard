# Open decisions tracker

Owner: system-architect. Status: `open` → `evidence` (data being gathered) → `closed` (rationale written, brief updated).

| # | Question | Status | Evidence needed | Feeding agent(s) | Target phase |
|---|----------|--------|-----------------|------------------|--------------|
| O1 | Lanes vs. blocker displacement vs. hybrid | open | Lane magnet interaction (sim), base-diameter mock-ups, planner cost of displacement | em-physicist, industrial-designer, controls-robotics | P0 |
| O2 | Coil size and spacing (baseline 2×2 per square, 27.5 mm pitch) | open | Thrust continuity and centre holding stiffness from force sweeps | em-physicist | P0 |
| O3 | Parking zone for captured pieces | open | Footprint/fold concepts, planner reach | industrial-designer, controls-robotics | P3 |
| O4 | Drive topology: FET per coil vs. diode matrix | open | Cost per channel, PWM blending need (from sim) | electronics-bom, controls-robotics | P0→P1 |
| O5 | Piece identity: software tracking vs. RFID/LC tags | open | Failure modes, cost | electronics-bom, controls-robotics | P2 |
| O6 | Hinge/seam, cable, MCU per module | open | Seam flatness, bus spec | industrial-designer, electronics-bom | P3 |
| O7 | Power: USB-C PD 20 V/3 A, battery? | open | Peak and average power from thermal/motion sims | electronics-bom, em-physicist | P1 |

## Log
- 2026-11-28: tracker created from brief §1.2.

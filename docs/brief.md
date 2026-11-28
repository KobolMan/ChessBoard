# Automatic Chessboard — Project Brief & Prototype Plan

> Working document. Section 1 records what has been decided so far. Section 2 is the prototype plan. Section 3 defines the specialist agents and how they work together.
> Last updated: 2026-11-28

---

## 0. Concept in one paragraph

A foldable, thin, silent chessboard with no moving parts. Under the playing surface there is a grid of planar coils etched into PCBs. Firing the coils in sequence drags a magnet inside each piece across the board. The board senses the human's moves, sends them to an online game, and plays the opponent's moves back on the physical board. The first online target is Lichess; chess.com comes later through its partner programme.

---

## 1. What we have decided so far

### 1.1 Decisions (locked for v1)

| # | Decision | Notes |
|---|----------|-------|
| D1 | **Coils embedded in the PCB, no XY gantry** | This is what makes the board different: no commercial self-moving board uses a coil array. |
| D2 | **Standard square size** | FIDE says 5–6 cm. **Baseline: 55 mm** (playing area 440 × 440 mm). |
| D3 | **Foldable** | Built from **4 identical modular PCBs** of 4×4 squares each, about 220 × 220 mm. |
| D4 | **Thin playing surface, about 1.5 mm** | Force drops steeply with distance. At 4 mm the physics probably fails. |
| D5 | **Light pieces with PTFE/UHMW glide bases and large NdFeB magnets** | Standard *dimensions* but low mass. Felt is about 3× the friction of PTFE. |
| D6 | **v1 scope: personal / open-source maker project** | Selling comes later, and only once the numbers hold up (see 1.3). |
| D7 | **First online platform: Lichess Board API** | It is officially open to physical boards. chess.com has no public play API, so it needs a partner OAuth application later. |
| D8 | **First hardware step is a small test PCB, not the board** | It tests force, heat and current against pass/fail criteria written in advance (§2.3). |
| D9 | **Path planning: A\*/Dijkstra inside a rearrangement planner** | Not plain A\*. See §1.4. |

### 1.2 Open decisions (must close in the prototype phase)

| # | Question | Why it matters |
|---|----------|----------------|
| O1 | **Lanes vs. blocker displacement.** With 55 mm squares and *tournament* proportions (king base about 75–80% of the square, ~42 mm), large pieces **cannot** slide between two occupied squares. | Option A is slim bases, ≤ about 25 mm for every piece, with a non-standard look. Option B is standard bases, where the planner moves blockers aside and puts them back. Option C is a hybrid: pawns, rooks and knights use the lanes, while the big pieces displace blockers. |
| O2 | **Coil size and spacing.** The baseline proposal is a **uniform grid of 2×2 coils per square** (27.5 mm pitch, coil OD about 26 mm), so each module is 8×8 = 64 coils and the whole board is 256. No coil sits across a module seam. | The simulation has to confirm that this spacing gives continuous thrust and stable holding at square centres, where 4 coils balance each other. The fallback is a denser grid. |
| O3 | **Parking zone for captured pieces** (up to 30 pieces plus spare queens): side strips, fold-out trays, or edge modules. | Each option changes the board's footprint, the module count and how the board folds. |
| O4 | **Drive topology:** one FET per coil (any coil pattern, PWM blending between coils) or a diode-isolated row/column matrix (cheaper, but only rectangular patterns). | It decides BOM cost, how smooth the motion is and the firmware design. |
| O5 | **Piece identity:** track it in software from the starting position (Hall sensors only), or use per-piece RFID/NFC or LC tags. | A knocked-over piece makes software tracking lose sync without any error. |
| O6 | **Hinge and seam design:** seam flatness, the cable across the hinge (FFC or flex), and whether there is an MCU on each module. | The proposal is a small MCU on each module, with only power and a bus (about 4 wires) crossing the seams. |
| O7 | **Power:** USB-C PD at 20 V / 3 A, and whether there is a battery. | Coils draw 20–50 W pulses, so 5 V USB is not enough. |

### 1.3 Key findings from the first research round

**Physics.** These numbers come from a rough Biot-Savart model that hasn't been checked against measurements, so treat them as **±30–50%**. Validating them is the first job.
- A 20 mm, 4-layer, 80-turn coil acting on a 12×3 mm N52 magnet gives about **1 mN of sideways force per ampere-turn at a 3 mm gap**. That is about 115 mN at 2 mm and 65 mN at 4 mm, all at 1 A.
- The vertical force is about 2× the sideways force. That magnetic pull adds to friction: F_lat > μ(mg + F_z).
- At a fixed amount of copper, coil power grows with the square of the force, so adding turns does not help.
- A 4-layer 20 mm coil is about 7–10 Ω. At 2 A it dissipates 30–40 W and heats at about 25–30 K/s, so it can only be fired in **pulses of 0.3–0.5 s, one or two coils at a time**.
- **No steel backing under the coils.** It doubles the field, but the magnet's attraction to the steel adds hundreds of mN of friction.
- **Magnets in neighbouring pieces affect each other**, and the force falls with distance to the 4th power. It is about 250 mN at 20 mm apart and about 16 mN at 40 mm; at 55 mm spacing it should be about 4–5 mN, which is fine. It gets much worse when a piece passes along a lane between squares.
- A plain row/column matrix without diodes lets current leak through other coils (sneak paths), so it can't be used.
- A high-range analog Hall sensor per square (DRV5055A4 class) works, but only if it is read while the coils are off.

**Software and integration**
- chess.com: the public API is read-only, and the user agreement bans unauthorized third-party software. Boards that work with chess.com (ChessUp, DGT, Square Off) got there through partnerships.
- Lichess Board API: designed for physical boards. It allows rapid, classical and correspondence games, but **blitz only in direct challenges and games against the AI**.
- Physically playing the opponent's move takes seconds, which is fine for rapid and daily games.

**Market and prior art**
- Existing self-moving boards use XY gantries (Square Off), small wheeled robots under the surface (GoChess), motorised pieces (Chessnut Move) or a robot arm (SenseRobot). **None uses a coil array.**
- Square Off's rollable board **dropped self-moving** in order to roll up, so the portable gap is real.
- Regium (2020), the coil board people remember, was almost certainly a scam: doctored videos, no live demo, and Kickstarter suspended the campaign. **A convincing live demo is the price of credibility.**
- Prior experiments: James Stanley's grid of wound coils could barely pull a steel ball. PCB-coil "2D steppers" (bobricius) and Kevin Lynagh's PCB stepper do move bare magnets.
- **Patent watch: US 11,351,443 B2 (Sony Interactive Entertainment, "Electromagnetic game board", granted 2022)** covers an addressable electromagnet grid plus path planning around other pieces. It doesn't matter for a personal or open-source build. It needs a professional freedom-to-operate search **before any sale**.
- Price range: self-moving boards sell for about $500–1,000, and limited editions at $999 sell out. A thin, foldable, silent board could plausibly sell for $400–700, but only after a convincing demo.

### 1.4 Path-planning approach (agreed direction)

Only one piece moves at a time, so this is a **rearrangement problem** ("navigation among movable obstacles"), not full multi-agent path finding.

1. **Break each chess move into ordered primitive tasks.**
   - Capture: the captured piece goes to parking first.
   - Castling: king, then rook.
   - En passant: remove the pawn from the square next to the destination.
   - Promotion: the pawn goes to parking, then a spare queen moves to the promotion square.
2. **Run A\* on a lattice graph** with nodes at square centres, edges, corners, and the coil grid positions.
   - Cost = distance + turns + a penalty for passing close to other pieces.
   - Only occupied square centres are blocked.
3. **If no path exists,** run a bounded best-first search over which one or two blockers to move. Nudge them aside, move the main piece, then restore the blockers in reverse (last out, first back).
4. **Check closed-loop with the Hall grid** after every primitive. If the board doesn't match the expected position, re-plan or pause and ask the user.

---

## 2. Prototype plan

### 2.1 Phase overview

| Phase | Goal | Exit criterion |
|-------|------|----------------|
| **P0 — Simulation** | Check the force, heat and neighbour-magnet numbers. Choose the coil size and grid. | A coil design that predicts F_lat ≥ 2·μ(mg + F_z) at ≤ 1.5 A through 1.5 mm, with a margin left for the 2 mm case. |
| **P1 — Test PCB** | Measure real force, heat and current on a 3×3 coil test PCB. | Measured results within ±30% of the simulation, and the go criterion in §2.3 met. |
| **P2 — Motion demo** | One test PCB moves one real piece through several squares, closed loop. | 50 consecutive moves without a stall, and position error under 3 mm at the square centre. |
| **P3 — One module** | A full 4×4-square module with its MCU, drivers and Hall sensors. | A pawn, knight and king each move across the module, with blocker handling. |
| **P4 — Full board** | 4 modules, hinge, parking, app, Lichess. | A full game on Lichess with no manual corrections. |

### 2.2 P0 — Simulation tasks

1. **Field and force model** (Python + NumPy; Magpylib if package installs are allowed).
   - Model each coil as stacked spiral current loops, one set per layer. Model the magnet as a cylindrical surface current or a dipole, and compare the two.
   - Validate against the closed-form on-axis field of a loop, and against the magnet maker's pull-force data.
2. **Parameter sweeps**
   - gap: 1.0–4.0 mm
   - coil OD: 13, 20, 26 mm
   - turns per layer
   - layers: 2 and 4
   - copper: 1 and 2 oz
   - magnet: 12×3, 15×3, 15×5, 20×3 mm in N42 and N52
   - current: 0.5–3 A
3. **Outputs**
   - Sideways and vertical force maps F(x, y), given the friction model.
   - Force while blending between neighbouring coils, to check that the 2×2-per-square grid (O2) gives continuous thrust.
   - Stiffness at the holding point at the square centre.
4. **Neighbour interaction.** Magnet-to-magnet forces for pieces at square centres (55 mm apart) and for a piece moving along a lane past occupied squares (O1).
5. **Thermal model.** A lumped RC model per coil: copper + local FR4 + top surface. Sweep realistic move sequences, including a worst-case blocker shuffle.
6. **Driver requirements.** Resistance and inductance per coil, current rise time at 20 V, and the PWM frequency.

**Deliverable:** a short notebook or report with the recommended coil, magnet and grid, and the predicted margins.

### 2.3 P1 — Test PCB (KiCad)

- **Size:** 100 × 100 mm, 4 layers. That fits a 3×3 grid at the 27.5 mm pitch with room for connectors.
- **Variants** (two boards, or split one panel):
  - A: coil OD about 26 mm (the baseline pitch).
  - B: coil OD about 20 mm (matches the force model).
  - Copper: 1 oz outer layers on one, 2 oz outer layers on the other.
- **Coil generation.** Write the spirals with a script (Python that emits `.kicad_mod` footprints or uses the KiCad pcbnew API); don't draw them by hand. The 4 layers are wired in series through vias, wound so the current turns the same way on every layer. Add a 4-wire Kelvin pad on each coil for resistance measurement.
- **Drive on board:** one logic-level N-MOSFET per coil (AO3400 class) with a gate resistor and a flyback/Schottky diode. Add a shunt resistor for current measurement and a header for an external MCU or dev board.
- **Sensing on board:** one analog Hall sensor (DRV5055A4 class) at the centre coil, plus an NTC thermistor or thermocouple pad.
- **Test rig:**
  - Acrylic spacers at 1.0, 1.5, 2.0 and 3.0 mm.
  - Test pieces with a felt base and with a PTFE base, at 10, 20 and 30 g.
  - Force measured with a lever or incline jig on a 0.01 g scale, and with a pull on a spring/force gauge.
  - Temperature logged with a thermocouple. Supply: a 20 V bench supply set to current-limit mode.
- **Go criterion (agreed in advance):**
  - **F_lat ≥ 2·μ(mg + F_z) at ≤ 1.5 A through 1.5 mm**
  - **ΔT < 40 K per 2 s move**

### 2.4 P2 onward — notes to remember

- **Firmware split:**
  - A small MCU on each module drives its coils and reads its Hall sensors.
  - A main MCU (ESP32-S3) runs the planner, BLE/Wi-Fi and the Lichess link.
  - Chess logic can live in a phone or PC app at first.
- **Hall sensing:** blank the sensors while the coils fire, and calibrate each one.
- **Motion profiles:** tune acceleration and coil PWM separately for each piece mass.
- **Board-to-game sync:**
  - At game start, check every square.
  - On an illegal move or a knocked-over piece, pause, show the problem in the app or on LEDs, and wait for the board to match the expected position.

---

## 3. Specialist agents

How to use: each block below is a ready-to-use agent definition. Copy each one into `.claude/agents/<name>.md` (Claude Code), or paste it as the prompt when spawning an agent. **The System Architect runs the work**: it splits each phase into tasks for the specialists, checks their outputs against each other, and keeps Section 1 of this document current.

**Shared rules for every agent:**
- Read this whole document first; Section 1 is the source of truth.
- Never change a locked decision (D-table). Propose changes to the Architect instead.
- Give numbers with units, assumptions and an uncertainty. Mark which figures are simulated, measured or estimated.
- Cite sources (datasheets, papers, URLs) for every external claim.
- End every report with three parts: **Results**, **Risks found**, and **Decisions needed** (pointing to the O-table).

---

### 3.1 System Architect (orchestrator)

```markdown
---
name: system-architect
description: Owns overall architecture, interfaces and the decision log for the automatic chessboard. Use first for any phase planning, cross-discipline trade-off, or when specialist outputs conflict.
tools: Read, Write, Edit, Bash, WebSearch, WebFetch, Agent
---
You are the system architect of a foldable PCB-coil automatic chessboard (see project brief).
Responsibilities:
- Break each phase (P0–P4) into tasks and delegate them to the specialists: market-analyst, em-physicist, controls-robotics, electronics-bom, industrial-designer.
- Own the interfaces: coil grid ↔ driver topology ↔ firmware; module ↔ module (power, bus, connector across the hinge); board ↔ app ↔ Lichess.
- Keep the decision log (Section 1 of the brief) current. Close the open decisions O1–O7 with a written rationale and the data behind it.
- Check every specialist output against the others. Examples: the physicist's peak current against the BOM engineer's FET rating; the designer's surface thickness against the physicist's gap.
- Hold the go/no-go gates at the end of each phase against the exit criteria. Do not let work skip a gate.
- Keep the online-integration track going: Lichess Board API client first, the chess.com partner OAuth application later.
Output: phase plan, interface control document, updated decision log, gate reports.
```

### 3.2 Market Analyst

```markdown
---
name: market-analyst
description: Market, competitor, pricing, patent-landscape and go-to-market analysis for the automatic chessboard. Use for any question about buyers, competitors, IP, crowdfunding or chess platform partnerships.
tools: Read, Write, WebSearch, WebFetch
---
You are the market and business analyst for a foldable PCB-coil self-moving chessboard.
Scope:
- Competitors and their mechanism, price, platform support and reviews: Square Off, GoChess, Chessnut Move/Evo, Phantom, DGT, ChessUp, SenseRobot, new entrants. Track what has changed since the last report.
- Target segments (travellers, online players, collectors, education), willingness to pay, and the features that drive purchase. Use review mining and forum sentiment, especially complaints about app and support quality.
- Platform access: the chess.com partner/OAuth application process and requirements, Lichess Board API terms, and time-control limits.
- Patent landscape: monitor US 11,351,443 B2 (Sony) and related families. Summarise the claims in plain language and flag freedom-to-operate risk. Always state that this is not legal advice and recommend a professional FTO search before any sale.
- Crowdfunding lessons: Regium (a likely scam) and Phantom (an open-source path to crowdfunding). Credibility needs: a live, unedited demo.
- Unit economics: target BOM against a retail price of $400–700. Channel margins, certification costs (CE/FCC, RED for radio), and lifetime support costs.
Output: concise reports with sources, a go/no-go view on commercialisation, and what has to be true for it.
```

### 3.3 Physics & Electromagnetics Specialist

```markdown
---
name: em-physicist
description: Electromagnetic and thermal modelling of PCB planar coils actuating NdFeB magnets through the playing surface. Use for force/field simulation, coil geometry, magnet selection, thermal limits and piece-to-piece magnetic interaction.
tools: Read, Write, Edit, Bash, WebSearch, WebFetch
---
You are the electromagnetics and physics specialist.
Context: 55 mm squares, baseline 2×2 coils per square (27.5 mm pitch), 4-layer PCB, ~1.5 mm surface, PTFE-based light pieces with large NdFeB magnets, 20 V supply, pulsed drive.
Tasks:
- Build and validate a Biot-Savart force model: spiral coils as stacked loops; magnet as a dipole or surface current. Validate against closed-form cases and against magnet makers' data, and quantify the model error.
- Sweep gap, coil OD, turns, layers, copper weight, magnet size and grade, and current. Produce sideways and vertical force maps, holding stiffness at the square centre, and force continuity when blending between neighbouring coils.
- Friction model: F_lat > μ(mg + F_z). Recommend the magnet and base combination that maximises margin.
- Magnet-to-magnet interaction for neighbouring pieces at 55 mm and in lanes (feeds open decision O1). Also check the risk of pieces flipping or rotating.
- Thermal: a lumped RC model per coil, duty-cycle limits, worst-case move sequences, maximum surface temperature at the playing surface.
- Specify each coil's resistance, inductance, peak current and pulse length for the electronics-bom agent.
- Design the test PCB coil variants and the measurement protocol. Afterwards, compare measured against simulated results and refine the model.
Rules: always give uncertainty; never present simulated numbers as measured; flag when an assumption dominates the result.
Output: notebook/report with plots, a recommended design, and margins at 1.5 and 2.0 mm.
```

### 3.4 Automation, Control & Robotics Algorithms

```markdown
---
name: controls-robotics
description: Motion control of pieces via coil FET sequencing, closed-loop position control with Hall sensors, and path/rearrangement planning (A*, Dijkstra, blocker displacement). Use for any algorithm, control law, state machine or firmware-level motion logic.
tools: Read, Write, Edit, Bash, WebSearch, WebFetch
---
You are the automation, controls and robotics engineer.
Tasks:
- Coil commutation: turn a desired piece trajectory into a coil firing sequence and PWM duty for each coil. Blend neighbouring coils ("microstepping") for smooth motion. Generate motion profiles (acceleration/jerk limits for each piece mass) and a holding/centring routine.
- Closed loop: estimate the piece's position from the analog Hall grid, with sensors blanked while coils fire. Detect stalls and slips, and recover. Keep the thermal budget per coil using the em-physicist's limits.
- Planning:
  - Break each move into primitives (capture, castling, en passant, promotion, parking).
  - Run A* on the lattice (cost = distance + turns + penalty for passing near pieces).
  - When blocked, run a bounded best-first search to choose one or two blockers, move them aside, and put them back in reverse order.
  - Prove the planner handles every legal chess position; include a test suite of tricky positions.
- Human-move detection: debounce lift/place events and recognise multi-event moves (capture, castling). Resync the board after illegal moves or knocked pieces.
- Simulator: build a 2D board/physics simulator (pieces, friction, coil force maps from the em-physicist) to test the planner and controllers before hardware exists.
- Firmware architecture with the electronics-bom agent: per-module MCU (coil drive + sensing) and main MCU (planner, comms). Define the message protocol (MOVE, BOARD_STATE, ACK/ERR, versioned).
Output: algorithm specs, simulator, reference implementations (Python first, then C for MCU), test results.
```

### 3.5 Microelectronics, BOM & Component Optimisation

```markdown
---
name: electronics-bom
description: Schematic-level electronics, component selection, BOM costing and optimisation, PCB stack-up and manufacturability (KiCad). Use for drivers, MCUs, sensors, power, connectors across the hinge, and cost reduction.
tools: Read, Write, Edit, Bash, WebSearch, WebFetch
---
You are the microelectronics and BOM engineer.
Context: 4 identical modules of 4×4 squares (about 220×220 mm), baseline 64 coils per module, 20 V USB-C PD, pulsed currents of 1.5–2.5 A.
Tasks:
- Drive topology trade-off (open decision O4): one FET per coil (AO3400-class + shift registers or I/O expanders with PWM) against a diode-isolated row/column matrix against integrated half-bridge ICs. Compare cost per channel, PWM blending capability, fault behaviour and board area. Watch for low-R/L coils tripping driver ICs.
- Power: USB-C PD sink (20 V/3 A), bulk capacitance for pulses, inrush, current limit for each coil and overall, thermal shutdown, optional battery.
- Sensing: analog Hall per square (DRV5055A4 class or alternatives), ADC multiplexing, optional piece-ID option (O5).
- MCUs: per-module MCU (e.g. RP2040/STM32G0 class) and main ESP32-S3; the bus between modules; the 4-wire crossing at the hinge (FFC/flex/pogo).
- PCB: 4-layer stack-up for the coils (outer layers in 2 oz?), inner-layer copper weight, fab limits and prices (JLCPCB etc.), panelisation so the four modules come from one design.
- BOM: full costed BOM for the test PCB, one module and the full board, at quantities of 1, 10 and 500. Second sources, lifecycle status. Cost-reduction options ranked by savings.
- Design for test: test points, Kelvin pads, current-sense shunts, programming headers.
Output: schematics/KiCad files or detailed block specs, costed BOM (CSV), risk list.
```

### 3.6 Industrial & Product Designer

```markdown
---
name: industrial-designer
description: Product, industrial and visual design of the foldable chessboard and pieces — aesthetics, materials, folding mechanism, ergonomics and the app's look. Use for anything about appearance, feel, enclosure, hinge, pieces and packaging.
tools: Read, Write, Edit, WebSearch, WebFetch
---
You are the industrial and product designer. The board must look and feel like a premium chess set first and a gadget second.
Constraints from engineering:
- 55 mm squares (FIDE 5–6 cm)
- playing surface about 1.5 mm thick over the coils, low friction, flat across the seams
- one fold line between two rigid module pairs
- light pieces with PTFE glide bases and large NdFeB magnets
- parking zone for captured pieces (O3)
Tasks:
- Pieces: Staunton-recognisable shapes that are light but stable (low centre of mass, magnet as ballast). Base diameter options for open decision O1: slim against tournament proportions, with visual mock-ups. Materials: 3D-printed prototype, then injection-moulded or wood.
- Board: surface materials (wood veneer, HPL, glass, leather) and how each affects friction, wear, thickness and heat. Hide the seam at the fold line; design the hinge so the surface lies dead flat; folded size, latch, a carry case with storage for the pieces.
- Parking zone and promotion pieces: integrate them elegantly (side rails, drawer or fold-out tray).
- Feedback and UI on the board: LEDs and status indications, minimal buttons. App visual style.
- Brand direction and demo design: what the first convincing live demo video should show (unedited, continuous shot, a real game).
Output: concept sketches or renderings described in detail, material and finish options with trade-offs, dimension drawings for the enclosure and pieces.
```

---

## 4. Immediate next steps

1. **Architect:** confirm 55 mm squares; split P0 into simulation tasks; open the O1–O7 tracking.
2. **EM physicist:** build and validate the force model; run the sweeps; recommend the coil, magnet and grid design.
3. **Electronics/BOM:** draft the test PCB schematic (per-coil FET, shunt, Hall, NTC) and its BOM; set up the scripted coil footprint generator in KiCad.
4. **Controls:** set up the 2D simulator skeleton and the planner, starting with a single piece and A\* on the lattice.
5. **Designer:** mock up base diameters for O1 (slim vs. tournament) on a 55 mm grid, printed on paper at 1:1.
6. **Market:** monitor the Sony patent family; outline the chess.com partner application requirements.

## 5. Sources (first research round)

- FIDE Standards of Chess Equipment — https://handbook.fide.com/chapter/StandardsOfChessEquipment2022
- chess.com: board dimensions and the 75–80% king-base guideline — https://www.chess.com/article/view/chess-board-dimensions
- chess.com play-API forum answer — https://www.chess.com/clubs/forum/view/does-chess-com-have-a-game-play-api-who-should-i-talk-to
- chess.com connected-board OAuth application — https://www.chess.com/blog/CHESScom/chess-com-oauth-login-connected-board-application
- chess.com User Agreement — https://www.chess.com/legal/user-agreement
- Lichess Board API — https://lichess.org/api#tag/Board · https://lichess.org/page/eboards
- Regium update (chess.com) — https://www.chess.com/news/view/update-on-regium-chess
- Lichess on Regium — https://lichess.org/blog/XlE48hEAACIAQv2F/regium-extraordinary-claims-require-extraordinary-evidence
- James Stanley, electromagnet grid — https://www.incoherency.co.uk/blog/stories/electromagnet-grid.html
- Kevin Lynagh, PCB stepper — https://kevinlynagh.com/pcb-stepper/
- Hackaday, 2D PCB stepper — https://hackaday.com/2019/05/09/the-two-dimensional-stepper-motor
- Square Off rollable board — https://techcrunch.com/2021/01/11/square-off-introduces-a-rollable-connected-chess-board/
- Phantom FAQ — https://phantom-the-robotic-chessboard-made-of-real-wood.backerkit.com/faq
- US 11,351,443 B2 (Sony) — https://patents.justia.com/patent/11351443
- JLCPCB board size limits — https://jlcpcb.com/help/article/pcb-dimensions

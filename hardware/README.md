# Hardware (owner: electronics-bom)

- `coilgen/`: script that emits spiral coil footprints (`.kicad_mod`), 4 layers in series through vias, same winding direction on every layer, Kelvin pads.
- `test-pcb/`: P1 100 × 100 mm 4-layer 3×3 coil test board, variants A (OD ≈ 26 mm) and B (OD ≈ 20 mm), 1 oz vs. 2 oz outer copper. Per-coil AO3400-class FET + flyback, shunt, DRV5055A4 Hall at the centre, NTC. See brief §2.3.

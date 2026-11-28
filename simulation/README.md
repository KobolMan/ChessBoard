# P0 simulation (owner: em-physicist)

- `em/`: coil = stacked spiral loops per layer; magnet = dipole and cylindrical surface current (compare both). Validate against the closed-form on-axis loop field and maker pull-force data. Sweeps per brief §2.2.
- `thermal/`: lumped RC per coil (copper + local FR4 + top surface); move-sequence and worst-case blocker-shuffle sweeps.

Exit criterion (P0): a coil design predicting F_lat ≥ 2·μ(mg + F_z) at ≤ 1.5 A through 1.5 mm, with margin at 2 mm.

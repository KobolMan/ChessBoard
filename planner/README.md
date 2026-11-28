# Path and rearrangement planner (owner: controls-robotics)

Per brief §1.4: decompose each chess move into primitives (capture → parking, castling, en passant, promotion), A* on a lattice (square centres, edges, corners, coil positions), bounded best-first blocker displacement when no path exists, restore blockers in reverse. Then a 2D simulator that consumes force maps from `simulation/em/`.

`legacy/pygame_board_sketch.py` has a pygame board view that can be a starting point for visualisation only.

# Legacy repo review (2026-11-28)

## What exists
- `main`: one commit, README only.
- `master`: one commit (2025-04-20), `simulation.py`, a 392-line pygame UI sketch. Copied to `legacy/pygame_board_sketch.py`.
- No KiCad files, no physics or force models, no measurements, no firmware, no BOM.

## Results
- **Reusable:** the pygame board rendering and drag/drop handling, as a possible visual front end for the planner simulator. The commented-out hardware API sketch (activate magnet → compute path → move along path → deactivate) is a reasonable outline of the per-move flow, but it assumes one moving electromagnet (gantry-style), not a coil array.
- **Not reusable:** the straight-line move animation (moves through occupied squares, contradicts §1.4), the "can't move to occupied square" rule (no captures), and the lack of chess legality. `python-chess` replaces all of the rules logic.
- **Confirms/contradicts the brief:** nothing either way. There is no measured or simulated data to carry forward, so every number in brief §1.3 is still unvalidated.

## Risks found
- None from the legacy code. The real risk stays as stated in the brief: the §1.3 force figures are ±30–50% estimates.

## Decisions needed
- None. The `master` branch can be kept or deleted at the owner's choice; nothing on it is needed beyond the copy in `legacy/`.

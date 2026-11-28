# Automatic chessboard: working rules

Foldable, silent self-moving chessboard: a grid of PCB planar coils drags NdFeB magnets in light pieces. Full brief: `docs/brief.md`.

## Source of truth
- `docs/brief.md` Section 1 is the decision log. Locked decisions (D1–D9) are not changed by specialists; propose changes to the system-architect.
- Open decisions O1–O7 are tracked in `docs/decisions/open-decisions.md`. Only the system-architect closes one, with a rationale and the data behind it, and then updates the brief.

## Agents (`.claude/agents/`)
system-architect (runs the work), em-physicist, controls-robotics, electronics-bom, industrial-designer, market-analyst.

Claude Code subagents cannot spawn further subagents. To let the architect delegate, run it as the main session, e.g. `claude --agent system-architect`, or have the main session call the specialists directly with the architect's task list.

## Shared rules for every agent
- Read the whole brief first.
- Give numbers with units, assumptions and an uncertainty. Label every figure **simulated**, **measured** or **estimated**. Never present a simulated number as measured.
- Cite sources (datasheet, paper, URL) for every external claim.
- End every report with three parts: **Results**, **Risks found**, **Decisions needed** (pointing to the O-table).

## Layout
| Path | Owner | Contents |
|------|-------|----------|
| `docs/brief.md` | architect | Brief and decision log |
| `docs/decisions/` | architect | Open-decision tracker, gate reports |
| `docs/reports/` | all | Dated reports: `YYYY-MM-DD-<agent>-<topic>.md` |
| `simulation/em/` | em-physicist | Biot-Savart coil/magnet force model, sweeps |
| `simulation/thermal/` | em-physicist | Lumped RC coil thermal model |
| `planner/` | controls-robotics | Move decomposition, lattice A*, blocker displacement, 2D simulator |
| `hardware/coilgen/` | electronics-bom + em-physicist | Scripted spiral coil footprint generator (`.kicad_mod`) |
| `hardware/test-pcb/` | electronics-bom | P1 3×3 test PCB (KiCad) and BOM |
| `tests/` | all | pytest suite |
| `legacy/` | — | Earlier prototype code, read-only reference |

## Code conventions
- Python 3.11+, NumPy/SciPy/Matplotlib; Magpylib for cross-checks; `python-chess` for chess rules. Deps in `requirements.txt`.
- SI units internally (m, A, N, s, K). Convert to mm/mN only at plot or report time, and say so in axis labels.
- Every physics function gets a test against a closed-form case (e.g. on-axis loop field) in `tests/`.
- Run tests with `pytest -q`.

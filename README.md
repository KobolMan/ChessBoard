# ChessBoard

A foldable, thin, silent self-moving chessboard. A grid of planar coils etched into PCBs drags a magnet inside each piece across the board. The board senses moves and plays online opponents' moves back on the physical board, starting with the Lichess Board API.

- Brief, decisions and prototype plan: [`docs/brief.md`](docs/brief.md)
- Open decisions O1–O7: [`docs/decisions/open-decisions.md`](docs/decisions/open-decisions.md)
- Working rules and repo layout: [`CLAUDE.md`](CLAUDE.md)
- Specialist agent definitions: [`.claude/agents/`](.claude/agents)

Current phase: **P0 — Simulation** (force, heat and neighbour-magnet numbers; choose coil size and grid).

Setup: `python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt && pytest -q`

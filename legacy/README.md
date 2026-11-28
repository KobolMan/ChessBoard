# Legacy prototype (read-only reference)

Imported from the `master` branch (commit `1aea2e8`, 2025-04-20). The `master` branch itself is left untouched.

`pygame_board_sketch.py` (392 lines): a pygame 8×8 board UI. Click or drag a piece to an empty square; the piece slides along a straight-line interpolation; `_send_hardware_command` and electromagnet methods are commented-out placeholders. No chess rules, no captures, no physics, no hardware code.

See `docs/reports/2026-11-28-legacy-review.md` for what is reusable.

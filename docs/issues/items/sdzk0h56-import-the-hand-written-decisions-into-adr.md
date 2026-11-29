# Import the hand-written decisions into adr

## Goal
The 77 decisions in `docs/decisions/` (`0001` to `0077`) move into the adr log with their status, dates and supersessions, so `adr list`, `adr for <path>` and the before-edit hook find them like every new decision.

## Notes
Until then AGENTS.md tells agents to cite them by file. AGENTS.md and a test cite 0004 (the `src/core/` import boundary); keep those links working. Check whether adr can import a decision with its original date and accepted status, or whether each needs `adr new` and `adr accept` with a note naming the file it came from; if adr has no import path, file that in ark.

## Done when
- Every decision in `docs/decisions/` has an adr record whose body says which file it came from, and `adr verify` has no findings.
- `docs/decisions/` holds only a README pointing to `docs/adr/`, and nothing in the repository links a removed file.

---
run: 000-factory
intent: Build factory v0 (the factory's own first run, with stages run by hand)
started: 2026-12-12
---
# Run log: 000-factory

Append-only. One entry per event, newest last. Event types: `stage-start`, `stage-end`, `gate` (approve | reject | edit, with reason), `intervention` (any time I step in outside a gate: when, what, why).

| When | Stage | Event | Detail |
|------|-------|-------|--------|
| 2026-12-12 | frame | stage-start | Design session (grilling) in Claude Code |
| 2026-12-12 | frame | stage-end | `brief.md` written (commit 057396d) |
| 2026-12-12 | frame | gate: approve | I approved the brief at the end of the session. Edits during review: timeline moved to my prep plan; "Done by" renamed to "Success criteria" |
| 2026-12-12 | frame | intervention | Pointed out that the timeline is personal planning, not repo context. Possible lesson for Learn: briefs hold no dates or personal schedule |

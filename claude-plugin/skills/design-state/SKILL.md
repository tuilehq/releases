---
name: design-state
description: Use when designing, building, changing, or reviewing any user-facing surface, workflow, component, or visual artifact. Builds the required state and stress matrix and binds each state to evidence before implementation or approval.
---


Apply these whenever you design, build, change, or review a user-facing surface,
workflow, component, or visual artifact in any repository. Repository rules may
be stricter. Do not weaken this standard without an explicit user decision.

## Design the state space, not only the happy path

Do not call a surface designed because its default state looks complete. Before
implementation or approval, write an explicit state and stress matrix. Keep it
compact for a small change, but enumerate every applicable state or mark it
`N/A` with a reason. Treat a silent omission as a gap.

Cover the applicable dimensions:

- **Lifecycle** - default, empty, loading, active, dirty, saving, success,
  failure, retry, outcome unknown, conflict, stale, historical, read-only,
  permission-limited, and access removed.
- **Content and scale** - zero, one, many, realistic maximum N, long and
  multi-line content, unbroken strings, duplicates, overlaps, mixed item types,
  and content in different supported languages or scripts.
- **Container and input** - narrow, current, and wide layouts; short viewport;
  browser zoom or text scaling; keyboard-only use; focus order; pointer and
  touch where applicable.
- **Combinations and transitions** - stacked states, repeated actions, rapid
  actions, navigation while work is dirty or saving, interruption, reload,
  resumption, and transitions between roles or authority states.
- **Failure and performance** - latency, partial failure, unavailable
  dependencies, offline or reconnecting behavior, bounded rendering at scale,
  and interaction responsiveness.

Use domain judgment. Add product-specific stress states, invariants, and unsafe
combinations. For an annotation surface, for example, cover many selections,
multi-line selections, overlap, mixed annotation types, long labels, save
failure, conflict, history, and narrow-width management.

## Propose a change against today

Show every proposed change beside the surface as it is today, so the reviewer sees only what the change is about.
Repository rules may name a different place for proposals; keep this layout wherever they go.

- Start from today's real surface: a capture of the running app, or a copy of its real markup and styles.
  Never hand-draw a screen, and never invent a component the product already has.
- Change only what the current exercise is about, and name each change.
  When many things change at once, nobody can tell which change serves the goal.
- Lay a design canvas out from the start as one titled row per screen or state.
  Put the Today board on the left and the Proposed board directly right of it, with a short note of what changes at the row's end.
  When one screen gets several proposals, add them to the right in the same row.
- Pack the canvas so a row fits on one screen: about 80px between boards in a row, about 350px between rows, and no separate column headings.
- When a proposal is replaced, move the old boards to an "Earlier drafts" section at the bottom; never leave them between the current rows.
- After the design is approved, the build matches it: put a shot of the built surface beside the approved board, and fix or name every difference before handoff.

## Bind the matrix to evidence

- Render the materially different and highest-risk states in the real container,
  not only as isolated fragments. Use stable fixtures or stories so the states
  reproduce.
- Give every applicable state an evidence path: visual review, behavior test,
  accessibility check, layout-integrity check, performance check, or an
  acceptance criterion naming the future check.
- Verify overflow, clipping, ordering, access cost, recovery actions, and state
  transitions. Do not treat a screenshot of the default state as proof of the
  matrix.
- Where a state cannot yet be rendered or tested, record it as an explicit gap.
  Do not imply the surface is fully designed or approved.
- Treat a resolved comment, a green happy-path test, and a single approved render
  as scoped evidence only. Do not let them approve unreviewed states.

## Report the design handoff

For design work, report:

1. the state and stress matrix;
2. which states you rendered and verified;
3. which states are `N/A` and why;
4. unresolved gaps or decisions; and
5. the exact evidence artifacts and checks.

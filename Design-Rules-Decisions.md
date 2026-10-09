# Design rules: decision record

> **Status (2026-10-09):** **v1 shipped**. The user-facing spec is in the repo: `docs/reference.md`, "Design rules". The starter set is an example only: `boards/examples/design-rules.csv`.
>
> **Still open:**
> - `protect`: [#5](https://github.com/hack4impact/xcld-collab/issues/5) (versions are built; enforcement through the merge listener is next).
> - v2 predicates beyond `crosses=`: `near`, `inside`, `points_to`, color families, `label~=`.
>
> Migrated from an earlier issue thread. Below is the record as it stood when v1 was built.
Status: in discussion. Not implemented. Implementation waits for wave 1 to merge, because the
relay lives in `tools/diff.mjs` (W2 touches it) and the MCP `diff` tool (W3) wraps it.

## Decided

1. **Free-form by default.** Every change is relayed, and the agent interprets it. Rules only
   add meaning; they never filter.
2. **One CSV with a `kind` column.** Kinds: `interpret`, `protect`, `draw`, `check`,
   `export`, `snapshot` (names to confirm). Existing columns: `rule_id,on,match,means,instruct`.
3. **Location: inside `boards/`.**
   - The default file is `boards/design-rules.csv`, with its path overridable by an env
     variable (`XCLD_DESIGN_RULES`).
   - A `design-rules.csv` in a boards subfolder **replaces** the inherited rules for that
     folder and everything below it.
   - There is no merging rule by rule and no user-level file.
4. **"Was → now" rules are in v1.** A rule can describe a change, e.g. "it was light blue
   and is now black". A rule that only checks the new state ("is now black") would also
   fire when you recolor a red box black.
5. **Rules also brief the agent.**
   - `xcld rules <board>` prints the conventions that apply to a board.
   - The MCP `read_board`/`write_mermaid` responses include them, so agents draw the right
     way.
6. **Relay format.** Each change gets a short tag, e.g. `[approved]`. Each fired rule's
   instruction is listed **once** in a legend at the end. In JSON, each change carries
   `rules: [...]`.
7. **Fail loud.**
   - `xcld rules check` exits with an error when a rule is invalid.
   - `xcld diff` still shows the diff, with a prominent WARNING block naming the bad rule (the
     same in MCP responses).
   - A bad rule is skipped, never silently ignored.
8. **No shipped defaults yet.** We brainstorm the starter set below first.

## What rules govern (v1 scope)

| Kind | Governs | Example |
|---|---|---|
| interpret | What your edits mean (the relay) | "light blue → black = approved" |
| protect | Approved = protected: agents may not edit or delete approved (black) boxes. Merge on re-import respects this | approved boxes survive a Mermaid rewrite |
| draw | Drawing conventions for agents: colors and meanings, default direction, max boxes, flowcharts only | "draw proposals light blue" |
| check | Done checks: `xcld check <board>` lists open proposals and unanswered notes | not "done" while light-blue boxes remain |
| export | Export policy per folder (overrides `XCLD_AUTO_EXPORT`) | `docs/` folder: export on every save |
| snapshot | Auto-snapshot whenever an agent writes a board | snapshot before every agent write |

Not chosen for v1: per-folder agent permissions beyond "protected = approved".

## Starter conventions (brainstorm; lead's edits applied)

1. **Approve:** a proposed (light-blue) box turned black.
2. **Reject:** a proposed box deleted, meaning "don't re-add".
3. **Note** (was "change request"): text near a box is a note. It may be a description, a
   question or a requested change, and the agent works out which.
4. **Question:** yellow fill on a box means "answer in a note". Overlaps with 3; confirm
   whether to keep both.
5. **Optional / conditional:** a **dashed** arrow *or* dashed shape outline.
6. **Blocked:** an arrow ending in a bar ⊣.
7. **Priority / hot path:** an extra-bold outline.
8. **Out of scope:** gray fill, meaning "ignore for now".
9. **Belongs together:** a frame around boxes, **or a Mermaid subgraph** (depends on W2's
   subgraph fix).

## Open

- Exact `kind` names and which columns each kind uses. For example, `draw` rows need no
  `on`/`match`, and `export` rows need a folder value. Draft the CSV together.
- Does "4. Question" merge into "3. Note"?
- Ship the starter set as `boards/examples/design-rules.csv` (an example only), or keep it
  in docs?
- Later: rules keyed on *who* made a change, once versions add authorship.

## Draft CSV for review (2026-10-02, post-spike)

**Lead review (2026-10-02):** the CSV shape is approved, with these changes:

- **Question and note both stay.** Yellow fill = question ("answer in a note"); free text =
  note. Restore the `question` interpret row.
- **A note is resolved when it's struck through, plus a follow-up.**
  - A resolved note has a line drawn across it and a follow-up reply note next to it.
  - The user may also simply delete it.
  - The done check counts a note as open until it's struck through or deleted.
  - Excalidraw text has no strikethrough style, so "struck through" means a line or arrow
    *crossing* the note. That needs the geometric `crosses=` predicate, which moves from v2
    into v1, scoped to this check.
- **`protect` waits.** Don't ship it until merge on re-import (W5) and versions (W4) can
  enforce it. No advisory-only version.
- **Default rules ship, but are clearly overridable.** The docs for users and the agent
  briefing (`xcld rules`, MCP responses) must say plainly that every default is a suggestion
  and can be overridden by a folder's `design-rules.csv`. This replaces decision 8 ("no
  shipped defaults yet").
- **Follow-up, another session:** generate the rules linter (`xcld rules check`)
  deterministically from Excalidraw's type definitions at the pinned SHA, with no
  inference. Tracked as a GitHub issue.

One file, one row per rule. Columns: `kind,rule_id,on,match,means,instruct`. Kinds use only
the columns they need; empty cells are fine.

```csv
kind,rule_id,on,match,means,instruct
interpret,approve,restyled,was.strokeColor=#1971c2;strokeColor=#1e1e1e,approved,"Promote to agreed; keep it in the Mermaid source"
interpret,reject,removed,was.strokeColor=#1971c2,rejected,"Human removed a proposal; don't re-add without asking"
interpret,note,added,type=text;bound=false,note,"A description, question or requested change for the nearest node; ask if unclear"
interpret,optional,*,strokeStyle=dashed|dotted,optional,"Optional or conditional step/path; keep it dashed in Mermaid (-.->)"
interpret,blocked,*,type=arrow;endArrowhead=bar,blocked,"Flow is blocked here; explain why or remove"
interpret,priority,*,strokeWidth=4,priority,"Hot path; keep it prominent (==>)"
interpret,out-of-scope,restyled,backgroundColor=#e9ecef,out-of-scope,"Ignore for now; don't expand or connect"
interpret,group,added,type=frame,group,"These belong together; use a subgraph in Mermaid"
protect,approved-locked,,strokeColor=#1e1e1e;type=rectangle|diamond|ellipse,approved,"Don't edit or delete approved nodes; propose changes as new light-blue nodes"
draw,proposed-style,,,proposed,"Draw new or unapproved parts with classDef proposed fill:#a5d8ff,stroke:#1971c2,color:#1971c2"
draw,direction,,,LR,"Lay flowcharts out left to right"
check,open-proposals,,strokeColor=#1971c2,open proposal,"Not done while light-blue nodes remain"
check,open-notes,,type=text;bound=false,open note,"Not done while free notes remain; resolve each, then delete it"
export,export-mode,,,save,"Keep .exports/<path>.mmd current for this folder"
snapshot,on-agent-write,,,on,"Snapshot before every agent write"
```

How each kind reads its columns:

| kind | on | match | means | instruct |
|---|---|---|---|---|
| interpret | change type | predicates (`was.` = before) | tag in the diff | legend text |
| protect | — | which elements are locked | label | what agents do instead |
| draw | — | — | value (style name, direction) | briefing for agents |
| check | — | what counts as open | label | why it blocks "done" |
| export | — | — | `off`, `snapshot` or `save` | note |
| snapshot | — | — | `on` or `off` | note |

Questions:
- **Question vs note.** This draft drops the yellow-fill question rule and treats any free
  text as a note. Merge, or keep both?
- **`check open-notes` needs a resolve convention.** The draft uses "delete the note once
  handled". Alternatives: strike it through, or recolor it gray.
- **Protecting approved nodes** blocks agent *writes* only after merge on re-import (W5) and
  versions (W4) land. Until then it's advisory: the briefing tells agents, and `diff` flags
  violations.

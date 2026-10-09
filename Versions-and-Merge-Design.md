# Versions and merge design

> **Status (2026-10-09): built and released** in `v0.1.0-prototype`. Parallel editing is supported.
> The current design is [docs/DESIGN.md](https://github.com/hack4impact/xcld-collab/blob/main/docs/DESIGN.md); this page is the decision record
> as it stood before the build, kept for history. Statements below such as "not built" or
> "parallel editing is not safe" describe that time, not today.

**Status:** design confirmed by the lead (2026-10-02/03, hook model and conflict rules
2026-10-06), **not built**. Build order: a
stale-save guard first, then versions with merge on re-import. Done only when the
concurrency test passes (see Acceptance). Plan docs live in this wiki, not the repo (lead, 2026-10-03).

## Today: parallel editing is not safe

The board is **last write wins**, and the supported model is **turn-taking** (snapshot,
human edits, `diff`, agent writes). The table reflects main at `0d7330e` (2026-10-03).

| Simultaneous writers | Behavior today |
|---|---|
| Human + agent rewrites `.mmd` | The tab converts it and **replaces** the board (documented). (verified) |
| Human + agent writes `.excalidraw` | The tab reloads the agent's version. If the human edited in the last ~1 s, the pending autosave still holds their old scene and **saves it over the agent's write**. (believe; read from `App.tsx`, not reproduced) |
| Two agents | The last write lands; nothing detects the overlap. (believe) |
| `open_in_canvas` | Refuses an existing board unless `overwrite`. (verified) |

`PUT /api/board/<path>` accepts any save without checking what the writer started from.
`diff` and snapshots show changes after the fact; nothing prevents lost updates.

## The branch model (lead's design)

> "Imagine versions as a mini branch scenario: a file with `.version-<user>` only to signal
> a listener event to rebase an untouched master copy and merge into that version with a new
> timestamp."

- **Master** is `boards/<path>.excalidraw`, the only file read by the board browser,
  `diff`, `check` and export. It is written **only by the merge listener**.
- **Every writer has a branch**, including the human, symmetrically:
  `boards/.xcld/branches/<path>/<author>.excalidraw`. The human tab's autosave writes the
  human branch. Agent writes (`write_mermaid`, `open_in_canvas`, direct JSON edits) write
  agent branches.
- **The listener** notices a new or changed branch, then:
  1. Takes the base, i.e. `history/<baseVersion>`, the master version the branch started
     from.
  2. Does a three-way merge of base, current master and branch.
  3. Writes a new master plus a history entry
     (`boards/.xcld/history/<path>/<UTC>-<author>.excalidraw`).
  4. Archives the branch.
  - **Fast-forward** when master still equals the base.
- **Before any agent merge,** the human's active scene is saved as its own version. As of
  2026-10-06 this means the tab saves before it accepts a reload; there is no blocking
  server hook.
- **The Mermaid inbox is an agent branch.** As of 2026-10-06 the **server** applies it
  against master (gap 4). Only a brand-new board waits for a tab to lay out the full
  diagram. It then merges like any other branch. This unifies merge on re-import with
  versions and retires "a rewrite replaces the board".
- **Merge logic is pure Node,** in one deterministic, unit-testable module.

## Decided parameters

- **Version triggers:**
  - every agent write
  - an idle checkpoint after **3 min** of human inactivity following edits
  - an explicit save (Ctrl+S, intercepted) **when something changed**
  - the human copy before every agent merge
- **Authors:** `human`; agents identified by MCP client name plus a per-session id (gap 1);
  CLI `XCLD_AUTHOR` (default `cli`).
- **Retention:** every version for **48 hours** (revised from 7 days), then snapshots only.
  Proposed setting: `XCLD_HISTORY_HOURS`.
- **Conflicts** (the same element changed on both sides since the base): **last writer
  takes all**, decided 2026-10-06. This replaces "not applied, flagged until resolved". The
  overwritten version stays in history and is reported in `diff` and the banner.
- **New nodes from Mermaid:** the converter's coordinates, offset into free space.
- **After a merge:** the tab reloads master in place, with a banner listing the applied
  and overwritten changes.
- **Snapshots** become pinned, named versions. `xcld diff <board> --since
  <version|time|author>`.
- **Element identity** is the Excalidraw element id (Mermaid ids survive with
  `regenerateIds: false`). Bound text follows its container; arrows go by id plus bindings.

## Gaps to close before building (agreed 2026-10-03)

1. **Per-session agent identity.** Branches keyed only by MCP client name would collide:
   two Copilot CLI sessions both report `copilot-cli`. Use client name plus a session id
   (e.g. from the MCP connection or `XCLD_AUTHOR`).
2. **One merge at a time per board.** Queue merges per board in the listener, so two
   branches arriving together never merge against the same master.
3. **The human mid-edit.** Reloading master after a merge must not drop in-flight
   keystrokes. The tab should rebase its pending edits onto the new master, or defer the
   reload until idle.
4. **Mermaid branches with no tab open.** `.mmd` branches need a tab to convert. Define
   what happens when two agents write `.mmd` and no tab is open (queue; the briefing tells
   agents to call `board_url`).

## Hook model and board review (2026-10-06)

Whiteboarded on `xcld-collab/versions/hooks-today` and `hooks-proposed`
(snapshots taken 2026-10-07). Today, writes reach master four ways: tab autosave `PUT
/api/board` (`api.mjs:362`, no base, no author), `write_mermaid` and `open_in_canvas`
(the tab converts, then the same PUT), and **direct file writes, which bypass the server**
(the watcher notices after the fact). There's no queue. (verified, code read)

Proposed chain: Hook 0 ingest (stamps author and base, saves the branch), a per-board
FIFO queue, Hook 1 pre-merge (tab flush), fast-forward or three-way merge, Hook 2 commit
(the only writer of master, plus history), Hook 3 post-commit (SSE, export, rules,
pruning).

**Decided (lead, 2026-10-06):**
- **Hook 1 is dropped.** The blocking flush risked holding loops: the flush branch
  re-triggering the flush, and a busy drawer never going idle. Instead, every write carries
  its base, and the tab **saves before it accepts a reload**: pending autosave, then the
  server merges, then the merged master is applied. Unsaved tab edits therefore three-way
  merge instead of being lost. This also resolves gap 3 and the fast-forward data-loss
  concern (fast-forward only happens when master still equals the base).
- **Direct writes:** tolerate them through the merge; Hook 0 does not restore master.
- **Same element edited at once:** no locking; **last writer takes all**. The losing
  version is kept in history, and `diff` plus the banner report "overwritten by
  <author>". This replaces the 2026-10-02 rule that conflicts are not applied.
- **Coupled elements merge as units:** a shape and its bound text form one unit. An arrow
  whose bound target was deleted on the other side is kept but unbound. Edits to disjoint
  units merge cleanly and deterministically.
- **MCP writes wait for the merge result** for up to **5 s**. After that the call
  returns `queued` with the branch id, never an error, and the write is never dropped.
  This means MCP and CLI writes go through the server API rather than branch files
  (gap 2, Q1).
- **"Last" means write time** (lead, 2026-10-06), not merge time. A stale queued branch
  (e.g. Mermaid written at 1 pm, converted at 5 pm) loses to a newer edit of the same unit
  (made at 3 pm).
- **Crash recovery:** the branch files are the journal. Hook 0 persists the branch before
  queueing it, and a restart re-queues unarchived branches oldest-first. The commit order is
  history entry, then master, then archive, so a replay is idempotent.
- **Queue scope:** one FIFO queue per board.
- **Gap 4: Mermaid with no tab open** (lead, 2026-10-06): the **server applies a Mermaid
  write against master**. Mermaid node ids equal element ids, so the server can apply these
  directly with no browser: relabels, deletions, restyles, and straight bound arrows between
  existing shapes. New shapes are placed next to a connected neighbor, in free space. Only
  a brand-new board (no master yet) waits for a tab's full Mermaid layout.
  - Reason: the converter needs real page layout (`getBBox`/`getBoundingClientRect` in
    mermaid-to-excalidraw; verified, source read).
  - Under the merge rules, master keeps existing positions anyway, so the browser layout
    only ever mattered for new shapes.
  - This retires "a rewrite replaces the board".
- **D5 budget:** measure the merge module first, then set a budget with headroom.

### TODO: author name overlay (lead, 2026-10-06)

- The human tab shows its author as a bottom-of-screen overlay (e.g. "Author: Javid
  Fathi").
- The default is the current user. An environment variable or the agent's startup config
  can set it, and the name can be renamed in the tab. This is groundwork for several people
  working in parallel on one shared server.
- With no name configured, the tab gets a random dictionary name (e.g. `hoppy-dinosaur`).
  **The server confirms the name is free** before assigning it to the tab session.
- This feeds gap 1 (identity): each tab is its own named author.
- **Same user, several tabs (lead, 2026-10-06):** every tab keeps the same default name, with
  no "(2)" suffix and no random name. The display name is therefore not unique, so branch
  keys must add a hidden per-tab session id (`Javid Fathi#<tab>`), or one tab's branch
  overwrites another's.
- Random names and the server's name-free check are for **future shared servers**
  (several engineers over SSH or HTTP). That's far off, so it isn't part of the prototype.

## Wave 2 build decisions (lead, 2026-10-06)

Summary of the Wave 2 build brief.
- **A tab save from an old base merges** and returns the merged master (200). 409 now only
  means the base is unknown, e.g. pruned. D1 becomes "a stale save merges, nothing lost".
- **History coalesces** consecutive commits from one author into one entry. The entry closes
  when another author commits, after 3 min idle, on Ctrl+S, or before an agent merge. "History
  reconstructs each step" means each author turn.
- **In Wave 2:** `diff --since <version|time|author>`, and snapshots as pinned versions.
  **Follow-ups, with their own backlog issues:** 48 h pruning (D4,
  https://github.com/hack4impact/xcld-collab/issues/4) and the `protect` rule kind
  (https://github.com/hack4impact/xcld-collab/issues/5).
- **Default human name:** the build seeds `XCLD_AUTHOR_NAME` from `git config user.name`,
  falling back to the OS user. Env overrides it, and a rename in the tab is remembered per
  browser.
- **Server-side Mermaid parse** uses Mermaid's own parser plus jsdom, loaded once in the
  background at startup. Measured (verified, mermaid 11.17.2 + jsdom 25):
  - The parse returns nodes (id, text with real newlines, shape, classes), edges with labels,
    and subgraphs.
  - Without jsdom it fails with `DOMPurify.addHook is not a function`.
  - The cold import takes about 43 s. Mermaid writes queue while it warms up.
- **Slices**, each one a PR: 1 merge module, 2 branch store/queue/commit, 3 write API +
  identity, 4 server-side Mermaid apply (a second agent, in parallel), 5 tab, 6 concurrency
  test + docs. Then the lead's real check.

## Stale-save guard (first, small PR; agreed 2026-10-03)

Before versions, stop lost updates with optimistic concurrency:
- Each save sends the version or hash it started from.
- The server rejects a stale save with **409**.
- The tab then reloads and re-applies instead of overwriting.
- Agent JSON writes get the same check.

## Acceptance (agreed 2026-10-03)

Versions counts as done only when a **concurrency test** passes repeatedly. In it, a
simulated human and **two agents** write the same board, interleaved at random. It asserts:
- no silent loss (revised 2026-10-06 for last writer takes all): every write is reflected in
  master, or kept in history and reported as overwritten;
- history can reconstruct each step;
- overwritten elements appear in `diff` and the banner.

That's followed by one **real check by the lead**: the lead draws in a tab while a file
watcher and **live Sonnet agents** interact with the lead and each other on the same board,
then confirms that nothing was silently lost and that the banner and `diff` explain what
happened (agreed 2026-10-06). Check the user-visible outcome itself, not adjacent checks.

**Release-blocking test additions (lead, 2026-10-06):**
- D1: a stale save gets 409 and the tab re-applies.
- D2: the server is killed mid-merge and restarted, with nothing lost.
- D3: same-element edits produce the same result on every seed.
- D5: a 1,500-element merge stays under a time budget, set after measuring the merge module.
- D6: two tabs with the same name, plus two CLI sessions with the same client name.
- D7: Mermaid written with no tab open.
- D8: a stale queued write loses to a newer edit of the same unit.
- D9: an MCP write waits 5 s, then returns `queued` and is never dropped.

D4 (48 h pruning) is a follow-up.

## Open questions

- ~~Exact rebase strategy for the human tab (gap 3)~~: resolved 2026-10-06. Hook 1 is
  dropped; the tab saves (with its base) before it accepts a reload.
- ~~Gap 4 (Mermaid branches with no tab open)~~: resolved 2026-10-06 (server applies
  against master).
- How `protect` (design-rules kind, deferred) and `snapshot on` hook into the listener.

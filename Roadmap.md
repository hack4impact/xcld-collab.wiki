# Roadmap

Updated 2026-10-09, at the first public prototype release (`v0.1.0-prototype`).

## Where things stand

- **Canvas and CLI:** a local Excalidraw canvas in Docker, the `xcld` CLI and an MCP server
  for coding agents (read, write, Mermaid, diff, snapshots, design-rule checks).
- **Parallel editing:** humans and agents can edit the same board at once. Every write is a
  version; concurrent writes merge per shape, and when two writers change the same shape the
  later write wins and the other version is kept in history. `xcld diff --since` shows what
  changed and what was overwritten.
- **Mermaid:** named Mermaid sources apply server-side and round-trip with element ids and
  edge styles.
- **Chat widget:** experimental and off by default (see below).
- **Prebuilt image** on GHCR (multi-arch), and CI on every push to `main`.

## Next

Open issues are labelled `post-release`. Roughly in priority order:

1. **Merge correctness:** arrow points can go stale when a bound shape moves on the other side
   ([#6](https://github.com/hack4impact/xcld-collab/issues/6)); an agent can't delete its own
   later add when writing from an older base ([#11](https://github.com/hack4impact/xcld-collab/issues/11)).
2. **Agent experience:** wait for board changes instead of polling
   ([#10](https://github.com/hack4impact/xcld-collab/issues/10)); the agent skill should
   prioritize clean connector routing ([#12](https://github.com/hack4impact/xcld-collab/issues/12)).
3. **Performance:** versions latency toward p95 250 ms at 1,500 elements
   ([#7](https://github.com/hack4impact/xcld-collab/issues/7)); Mermaid write latency
   ([#8](https://github.com/hack4impact/xcld-collab/issues/8)).
4. **History:** 48 h pruning, then snapshots only ([#4](https://github.com/hack4impact/xcld-collab/issues/4));
   the `protect` design-rule kind ([#5](https://github.com/hack4impact/xcld-collab/issues/5)).
5. **Chat widget:** renders only with upstream esm.sh JS
   ([#3](https://github.com/hack4impact/xcld-collab/issues/3)); font CSP errors in VS Code
   ([#2](https://github.com/hack4impact/xcld-collab/issues/2)).
6. **Upstream:** report the mermaid-to-excalidraw subgraph fallback
   ([#1](https://github.com/hack4impact/xcld-collab/issues/1)); a build-time patch covers it today.
7. **Tests:** timing-sensitive write tests can flake when a Windows dev disk stalls
   ([#9](https://github.com/hack4impact/xcld-collab/issues/9)).

Design-rules follow-ups (v2 predicates such as `near`, `inside`, `points_to`) are tracked in
[[Design Rules Decisions|Design-Rules-Decisions]].

## Contributing

Issues and discussions are welcome. Report security problems privately: see
[SECURITY.md](https://github.com/hack4impact/xcld-collab/blob/main/SECURITY.md).

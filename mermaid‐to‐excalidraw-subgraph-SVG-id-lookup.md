# mermaid-to-excalidraw subgraph SVG id lookup

## Issue summary

`parseMermaidToExcalidraw()` falls back to `graphImage` for valid flowcharts that contain `subgraph ... end` when built from `excalidraw/mermaid-to-excalidraw@7849b487be67cf2d439c713c847839d2494d59b6` with consumer-resolved Mermaid `11.14.0` and later. The same source tree declares `mermaid: ^11.12.1`; its checked-in `yarn.lock` pins `11.12.1`, but consumers of the published package are not bound to that lockfile.

## Repro

```ts
import { parseMermaidToExcalidraw } from "@excalidraw/mermaid-to-excalidraw";

await parseMermaidToExcalidraw(`flowchart LR
  subgraph G[Group]
    A[One] --> B[Two]
  end`, {
  startOnLoad: false,
  flowchart: { curve: "linear" },
  themeVariables: { fontSize: "20px" },
});
```

Flat control converts to editable elements:

```mermaid
flowchart LR
  A[One] --> B[Two]
```

Control result in Chromium/Playwright: `rectangle, rectangle, arrow`.

Subgraph result before the patch: one `image` element with SVG data in `files`.

## Version context

- Upstream source at `7849b48`: `package.json` declares `mermaid ^11.12.1`.
- Upstream source lockfile: `yarn.lock` resolves that range to `mermaid 11.12.1`.
- Our app build: npm resolves the package range to `mermaid 11.17.2` at build time
  (the app stage is intentionally semi-deterministic).
- Browser harness against the unpatched converter:
  - `11.12.1`: works; subgraph SVG id is bare `G`.
  - `11.12.3`: works; subgraph SVG id is bare `G`.
  - `11.13.0`: works; subgraph SVG id is bare `G`.
  - `11.14.0`: first failing version observed; subgraph SVG id is `<renderId>-G`.
  - `11.15.0`, `11.16.0`, `11.17.0`, `11.17.2`: fail the same way.

Consumers hit this even if upstream development works locally because npm installs honor
`^11.12.1` from the published package but do not consume the repository's `yarn.lock`.
At the time of this test, that range resolved to `11.17.2`.

## Captured error

```text
Error processing Mermaid diagram: Error: SubGraph element not found
    at parseSubGraph (bundle.js:187293:13)
    at bundle.js:187441:14
    at Array.map (<anonymous>)
    at parseMermaidFlowChartDiagram (bundle.js:187440:75)
```

A direct harness call to `parseMermaidFlowChartDiagram(diagram.db, svgContainer)` throws the same error. At that point `diagram.db.getSubGraphs()` returns:

```json
[{ "id": "G", "title": "Group", "nodes": ["B", "A"] }]
```

but the rendered SVG contains the prefixed id, for example:

```text
browser-harness-...-G
```

and not a bare `G` id.

## Root cause

`src/parser/flowchart.ts` looks up the subgraph container with:

```ts
containerEl.querySelector(`[id='${data.id}']`)
```

Starting in Mermaid `11.14.0`, rendered subgraph SVG ids are prefixed with the render id that was passed to `mermaid.render()`. Vertex parsing already tolerates prefixed ids via a partial-id query, but subgraph parsing only checks the raw database id. That null lookup throws `SubGraph element not found`; `src/parseMermaid.ts` catches it and intentionally falls back to `convertSvgToGraphImage()`.

This matches public reports:

- excalidraw/mermaid-to-excalidraw#107: `parseSubGraph throws "SubGraph element not found" for valid flowchart with subgraph (falls back to graphImage)`.
- excalidraw/excalidraw#11515: `Cannot generate subgraphs of Excalidraw using Mermaid text`.

## Patch summary

Resolve the subgraph SVG element by raw id first, then by the Mermaid-rendered `-<subgraphId>` suffix among cluster elements only:

```ts
const el: SVGGraphicsElement | null =
  containerEl.querySelector(`[id='${data.id}']`) ||
  Array.from(
    containerEl.querySelectorAll<SVGGraphicsElement>(
      "g.cluster[id], [id].cluster"
    )
  )
    .find((element) => element.id.endsWith(`-${data.id}`)) ||
  null;
```

The cluster-only suffix fallback avoids choosing an unrelated marker, edge, root SVG or node
whose id might also end with `-<subgraphId>`. In real rendered flowchart SVGs checked with
subgraph ids `G` and `A`, the only suffix matches after Mermaid `11.14.0` were `g.cluster`
elements; node ids used forms like `flowchart-A1-0`, edge ids used `L_A_B_0`, and marker/root
ids did not collide.

After patching, the same repro returns editable elements:

```text
rectangle(G), rectangle(A), rectangle(B), arrow(A_B)
all groupIds: ["subgraph_group_G"]
```

The parsed subgraph is preserved as a container rectangle titled `Group`; children and the arrow are grouped under `subgraph_group_G`.
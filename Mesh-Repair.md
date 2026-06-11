# Mesh Repair

trimesh-boolean includes a comprehensive mesh repair pipeline and individual repair functions that can be used standalone.

## High-Level Repair Pipeline

### `repairMesh(soup, config?, onProgress?)`

Async pipeline that runs all repair steps in sequence.

```javascript
import { repairMesh } from 'trimesh-boolean';

var repaired = await repairMesh(meshA, {
  closeMode: 'stitch',
  snapTolerance: 0.01
});
// repaired = { soup, points, triangles }
```

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `closeMode` | `"none"` \| `"weld"` \| `"stitch"` \| `"closeSolid"` | `"none"` | How to close open boundaries |
| `snapTolerance` | `number` | `0` | Weld tolerance in metres |
| `stitchTolerance` | `number` | `1.0` | Stitch tolerance |
| `removeDegenerate` | `boolean` | `true` | Remove degenerate/sliver triangles |
| `sliverRatio` | `number` | `0.01` | Sliver aspect ratio threshold |
| `cleanCrossings` | `boolean` | `true` | Remove over-shared edge duplicates |
| `removeOverlapping` | `boolean` | `false` | Remove anti-parallel internal wall triangles |
| `overlapTolerance` | `number` | `1e-4` | Overlap detection tolerance |
| `maxCapLoopVerts` | `number` | `32` | `closeSolid` only: loops larger than this are reported, never capped |

## Pipeline Steps

The repair pipeline runs these steps in order:

1. **Vertex deduplication** — spatial-grid merge of coincident vertices
2. **T-junction resolution** — detect and split edges at mid-edge vertices
3. **Welding** — merge vertices within tolerance
4. **Degenerate removal** — filter zero-area and sliver triangles
5. **Stitching** — connect nearby boundary edges
6. **Capping** — triangulate boundary loops
7. **Force-close** — fill remaining gaps iteratively

**Exception:** `closeMode: "closeSolid"` bypasses this pipeline entirely — see below.

## Honest Closing: `closeSolid()` (v0.5.7)

The legacy pipeline can *manufacture* geometry: proximity stitching bridges edges that were never connected, and force-close drapes panels across structural openings. On real terrain booleans this invented thousands of triangles. `closeSolid()` is the conservative alternative:

1. **Weld** — a boolean result built on a shared vertex pool (BMS) already has coincident seam vertices, so welding alone should close it.
2. **Cap pinhole loops only** — small boundary loops (≤ `maxCapLoopVerts` vertices) are capped with triangles drawn *on the loop itself*. Nothing is ever bridged across the mesh.
3. **Report, never force** — large loops indicate a real upstream problem (classification error, missing region, intentional open boundary). They are never capped; they appear in the diagnostics.

It never deletes input triangles and never adds a triangle whose vertices are not all on a single small boundary loop.

```javascript
import { closeSolid } from 'trimesh-boolean';

var result = closeSolid(soup, { snapTolerance: 0.001, maxCapLoopVerts: 32 });
// result = { soup, points, triangles, diagnostics }

if (result.diagnostics.closed) {
  console.log('Closed: 0 open edges');
} else {
  console.log('NOT closed:', result.diagnostics.openEdges, 'open edges in',
              result.diagnostics.openLoops, 'loop(s)');
}
```

### `closeSolid(soup, options?)`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `snapTolerance` | `number` | `0.001` | Weld tolerance in metres |
| `maxCapLoopVerts` | `number` | `32` | Loops with more vertices are reported as structural openings, never capped |
| `maxPasses` | `number` | `3` | Re-extract/cap passes (capping one loop can reveal another after re-welding) |

### Diagnostics

| Field | Type | Meaning |
|-------|------|---------|
| `closed` | `boolean` | `true` when the result has 0 open edges |
| `openEdges` | `number` | Remaining boundary edge count |
| `openLoops` | `number` | Remaining boundary loop count |
| `loopSizes` | `number[]` | Vertex count of each remaining loop |
| `skippedLargeLoops` | `number[]` | Sizes of loops left open because they exceed `maxCapLoopVerts` |
| `cappedLoops` | `number` | Pinhole loops that were capped |
| `capTriangles` | `number` | Triangles added by capping |
| `nonManifoldEdges` | `number` | Edges shared by 3+ triangles |

### Via `repairMesh`

```javascript
var result = await repairMesh(soup, { closeMode: 'closeSolid', snapTolerance: 0.001 });
// result.diagnostics is present in this mode
```

`closeMode: "closeSolid"` skips the entire legacy pipeline — no dedup, no T-junction splitting, no proximity stitching, no force-close. The progress callback reports the verdict, e.g. `"Closed: 0 open edges."` or `"NOT closed: 14 open edges in 2 loop(s)"`.

## Individual Repair Functions

Each step is available as a standalone function:

| Function | Description |
|----------|-------------|
| `deduplicateSeamVertices(tris, tol?)` | Merge coincident seam vertices |
| `resolveTJunctions(soup, tol?, maxPasses?)` | Split edges at T-junction vertices |
| `weldVertices(tris, tolerance)` | Merge vertices within tolerance -> indexed mesh |
| `weldedToSoup(weldedTris)` | Convert indexed mesh back to soup |
| `removeDegenerateTriangles(tris, minArea?, sliverRatio?)` | Remove zero-area and sliver triangles |
| `extractBoundaryLoops(tris)` | Find open boundary loops (rewritten in v0.5.7 — see [[Known Issues]]) |
| `triangulateLoop(loop)` | Triangulate a 3D polygon loop |
| `capBoundaryLoops(tris)` | Cap all boundary loops (parallel) |
| `capBoundaryLoopsSequential(tris)` | Cap all boundary loops (sequential) |
| `stitchByProximity(tris, tolerance?)` | Connect nearby boundary edges |
| `cleanCrossingTriangles(tris)` | Remove over-shared edge duplicates |
| `removeOverlappingTriangles(tris, tol?)` | Remove anti-parallel internal walls |
| `forceCloseIndexedMesh(points, triangles)` | Force-close an indexed mesh |
| `fillOpenEdgeLoops(soup)` | Fill closed loops of open edges with fan triangles |
| `closeSolid(soup, options?)` | Honest closing: weld + pinhole caps only, with diagnostics (see above) |
| `weldBoundaryVertices(tris, tolerance)` | Weld boundary-only vertices |
| `soupToIndexed(tris, tolerance)` | Alias for `weldVertices` |
| `indexedToSoup(weldedTris)` | Alias for `weldedToSoup` |

## Usage Examples

### Fix T-junctions before boolean

```javascript
import { resolveTJunctions, boolean } from 'trimesh-boolean';

var fixedA = resolveTJunctions(meshA, 0.001);
var fixedB = resolveTJunctions(meshB, 0.001);
var result = boolean(fixedA, fixedB, 'subtract');
```

### Weld and clean a mesh

```javascript
import { weldVertices, removeDegenerateTriangles, weldedToSoup } from 'trimesh-boolean';

var welded = weldVertices(soup, 0.01);
var cleaned = removeDegenerateTriangles(weldedToSoup(welded.triangles));
```

### Close open boundaries

```javascript
import { stitchByProximity, capBoundaryLoops } from 'trimesh-boolean';

var stitched = stitchByProximity(soup, 0.5);
var capped = capBoundaryLoops(stitched);
```

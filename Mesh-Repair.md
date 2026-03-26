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
| `closeMode` | `"none"` \| `"weld"` \| `"stitch"` | `"none"` | How to close open boundaries |
| `snapTolerance` | `number` | `0` | Weld tolerance in metres |
| `stitchTolerance` | `number` | `1.0` | Stitch tolerance |
| `removeDegenerate` | `boolean` | `true` | Remove degenerate/sliver triangles |
| `sliverRatio` | `number` | `0.01` | Sliver aspect ratio threshold |
| `cleanCrossings` | `boolean` | `true` | Remove over-shared edge duplicates |
| `removeOverlapping` | `boolean` | `false` | Remove anti-parallel internal wall triangles |
| `overlapTolerance` | `number` | `1e-4` | Overlap detection tolerance |

## Pipeline Steps

The repair pipeline runs these steps in order:

1. **Vertex deduplication** — spatial-grid merge of coincident vertices
2. **T-junction resolution** — detect and split edges at mid-edge vertices
3. **Welding** — merge vertices within tolerance
4. **Degenerate removal** — filter zero-area and sliver triangles
5. **Stitching** — connect nearby boundary edges
6. **Capping** — triangulate boundary loops
7. **Force-close** — fill remaining gaps iteratively

## Individual Repair Functions

Each step is available as a standalone function:

| Function | Description |
|----------|-------------|
| `deduplicateSeamVertices(tris, tol?)` | Merge coincident seam vertices |
| `resolveTJunctions(soup, tol?, maxPasses?)` | Split edges at T-junction vertices |
| `weldVertices(tris, tolerance)` | Merge vertices within tolerance -> indexed mesh |
| `weldedToSoup(weldedTris)` | Convert indexed mesh back to soup |
| `removeDegenerateTriangles(tris, minArea?, sliverRatio?)` | Remove zero-area and sliver triangles |
| `extractBoundaryLoops(tris)` | Find open boundary loops |
| `triangulateLoop(loop)` | Triangulate a 3D polygon loop |
| `capBoundaryLoops(tris)` | Cap all boundary loops (parallel) |
| `capBoundaryLoopsSequential(tris)` | Cap all boundary loops (sequential) |
| `stitchByProximity(tris, tolerance?)` | Connect nearby boundary edges |
| `cleanCrossingTriangles(tris)` | Remove over-shared edge duplicates |
| `removeOverlappingTriangles(tris, tol?)` | Remove anti-parallel internal walls |
| `forceCloseIndexedMesh(points, triangles)` | Force-close an indexed mesh |
| `fillOpenEdgeLoops(soup)` | Fill closed loops of open edges with fan triangles |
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

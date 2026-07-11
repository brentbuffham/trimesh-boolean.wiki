# API Reference

## Core Boolean Functions

### `boolean(soupA, soupB, operation)`

Perform a boolean operation on two triangle soups.

- **soupA** / **soupB**: `Triangle[]` — arrays of `{ v0, v1, v2 }` where each vertex is `{ x, y, z }`
- **operation**: `"subtract"` | `"union"` | `"intersect"`
- **Returns**: `{ soup, points, triangles }` or `null`

### `splitMeshPair(soupA, soupB)`

Split two meshes into 4 inside/outside groups without combining them. This is the "split-and-pick" workflow: compute groups, then the caller decides which to keep.

- **soupA** / **soupB**: `Triangle[]`
- **Returns**: `{ groups: { aInside, aOutside, bInside, bOutside }, segments }` or `null`

### `mergeSplitGroups(groups, operation)`

Merge split groups into a single result based on the operation type.

- **groups**: `{ aInside, aOutside, bInside, bOutside }` from `splitMeshPair`
- **operation**: `"subtract"` | `"union"` | `"intersect"`
- **Returns**: `{ soup, points, triangles }` or `null`

### `selectSplits(groups, selections)`

Select specific split groups by name, with optional normal flipping.

- **groups**: `{ aInside, aOutside, bInside, bOutside }` from `splitMeshPair`
- **selections**: `{ aInside?: boolean|"flip", aOutside?: boolean|"flip", bInside?: boolean|"flip", bOutside?: boolean|"flip" }`
- **Returns**: `{ soup, points, triangles }` or `null`

---

## BMS Pipeline Functions

### `bmsBooleanOp(soupA, soupB, operation?, options?)`

Run the full BMS pipeline. Both meshes are split into a unified mega soup where intersection points are shared by object reference.

- **operation**: `"subtract"` | `"union"` | `"intersect"` — omit to get groups only
- **options.preRepair**: `boolean` — resolve T-junctions + weld before splitting
- **options.tolerance**: `number` — vertex pool merge tolerance
- **options.indexed**: `boolean` — also attach `result.indexed`, a compact indexed twin of the groups (shared points pool + per-group `[i,j,k]` triples). Back-compatible; the soup `groups` are unchanged. See [Indexed Group Output](#indexed-group-output).
- **Returns**: `{ groups, segments, polylines, meshEdgePolys, componentWalks, megaSoup, pool }` — plus `indexed` when `{ indexed: true }` is passed

### Indexed Group Output

The pipeline's native output is **triangle soup** — every triangle carries its own three `{x,y,z}` vertex objects. That form is simple but stores each shared vertex many times (~5–10× heavier than an indexed mesh). For a multi-million-triangle result, use the **indexed twin**: one shared vertex pool plus per-group `[i,j,k]` index triples. The pool is shared **across all four groups**, so the `aInside`/`aOutside` (and `bInside`/`bOutside`) seam welds automatically.

Purely additive — the soup `groups` are never modified. Opt in on `bmsBooleanOp` with `{ indexed: true }`, or call `indexGroups` on any soup groups.

#### `indexGroups(groups, tolerance?)`

Convert soup split groups (`{ v0, v1, v2 }` triangles) into a compact indexed representation.

- **groups**: `{ aInside?, aOutside?, bInside?, bOutside? }` — soup groups from `splitMeshPair`, `bmsBooleanOp`, etc.
- **tolerance**: `number` — vertex-weld quantization in world units (default: `1e-4`)
- **Returns**: `{ points, groups }` — `points` is a shared `Vertex[]` pool; `groups` is `{ aInside, aOutside, bInside, bOutside }`, each an array of `[i, j, k]` index triples into `points`

```javascript
import { bmsBooleanOp, indexGroups, splitMeshPair } from 'trimesh-boolean';

// Opt in on the pipeline result...
var bms = bmsBooleanOp(meshA, meshB, 'subtract', { indexed: true });
// bms.indexed = { points: Vertex[], groups: { aInside: [i,j,k][], ... } }

// ...or index any soup groups after the fact:
var indexed = indexGroups(splitMeshPair(meshA, meshB).groups, 1e-4);
```

#### `indexGroupsToTypedArrays(indexed)`

Flatten indexed groups into typed arrays for transfer or GPU upload. Positions are the **same shared pool** across all groups (indices are global), so one position buffer can back every group's index buffer.

- **indexed**: the return value of `indexGroups`
- **Returns**: `{ positions, index }` — `positions` is a `Float64Array` of `[x,y,z,...]`; `index` is `{ aInside, aOutside, bInside, bOutside }`, each a `Uint32Array` of flattened triangle indices

```javascript
import { indexGroupsToTypedArrays } from 'trimesh-boolean';

var flat = indexGroupsToTypedArrays(bms.indexed);
// flat.positions -> Float64Array, flat.index.aInside -> Uint32Array, ...
```

### `bmsIntersect(trisA, trisB, options?)`

Compute intersections with a shared vertex pool. Every segment endpoint goes through the pool — both meshes get the exact same object reference at each intersection location.

### `bmsSplit(trisA, trisB, intersectResult)`

Re-triangulate crossed triangles using fan triangulation with pool vertex references. Produces a tagged mega soup: `[{v0, v1, v2, mesh: "A"|"B", origIdx}]`.

### `bmsChain(segments)`

Chain intersection segments using pool vertex identity (integer ID lookup, not distance threshold). Two segments sharing a pool vertex connect by definition.

### `chainedOpenEdge(tris, megaSoup?, segments?)`

Walk the complete open boundary of a mesh as a closed polygon. Uses a half-edge structure to correctly navigate bowtie (non-manifold) vertices. Returns the largest loop as an ordered array of `{key, vertex}`, with the first vertex repeated at the end.

### `bmsClosePolylines(polylines, trisA, trisB, megaSoup?, segments?)`

Build mesh edge polygons connecting intersection polylines via graph-walks and boundary edge-walks. Graph-walks avoid crossing intersection lines (barrier-aware BFS).

### `bmsClassify(megaSoup, closedPolylines, segments, trisA, trisB)`

Hybrid classification. Barrier flood-fill produces connected components per mesh. Classification method depends on mesh type:
- **Open meshes**: boundary topology — component touching mesh open boundary = outside, enclosed by barriers = inside.
- **Closed meshes**: barrier-normal — dot product of component direction vs other mesh's face normal at barrier edges.

Also extracts per-component boundary walk segments (`componentWalks`) for visualization.

---

## Heffalump Classifier

The heffalump classifier is a barrier-only classification strategy for meshes with defective topology (non-manifold edges, fragmented boundaries, cracks, holes). Instead of relying on boundary walks, it classifies each triangle individually:

- **Closed other mesh**: ray-cast each triangle's centroid through the other mesh (odd crossings = inside)
- **Open other mesh**: find nearest surface triangle and check which side the centroid is on (normal direction = outside)

### `heffalumpClassify(megaSoup, segments, trisA, trisB, opts?)`

Barrier-only classification for meshes with defective topology.

- **megaSoup**: Split triangles with `mesh` tags from `bmsSplit`
- **segments**: Intersection segments with pool vertex endpoints
- **trisA** / **trisB**: Original mesh triangles
- **Returns**: `{ aInside, aOutside, bInside, bOutside, componentWalks }`

### `shouldUseHeffalump(trisA, trisB)`

Detect whether a mesh pair needs the heffalump classifier. Returns `true` if either mesh has non-manifold (over-shared) edges.

- **Returns**: `boolean`

---

## Reclassification Functions

### `reclassifyTriangles(groups, mesh, fromSide, triIndices)`

Move triangles between inside/outside groups by index.

- **groups**: `{ aInside, aOutside, bInside, bOutside }`
- **mesh**: `"A"` | `"B"`
- **fromSide**: `"inside"` | `"outside"` — triangles are moved to the opposite side
- **triIndices**: `number[]` — indices within the source array to move
- **Returns**: Updated groups (mutated in place)

### `reclassifyAtPoint(groups, cx, cy, cz, tolerance?)`

Reclassify a single triangle identified by its centroid coordinates. Useful for click-to-toggle in a 3D viewer.

- **cx**, **cy**, **cz**: Centroid coordinates to match
- **tolerance**: Match tolerance (default: `0.01`)
- **Returns**: `{ moved: boolean, mesh?: string, from?: string, to?: string }`

### `reclassifyRegion(groups, mesh, fromSide, seedIdx)`

Reclassify a connected region — flood fill from a seed triangle to move all connected same-side triangles together.

- **mesh**: `"A"` | `"B"`
- **fromSide**: `"inside"` | `"outside"`
- **seedIdx**: Index of the seed triangle in the source array
- **Returns**: `number` — count of triangles moved

---

## Component Functions

| Function | Description |
|----------|-------------|
| `findConnectedComponents(soup)` | Split a soup into connected components via shared edges |
| `findConnectedComponentsPooled(soup, options?)` | Integer-id twin — same result, no `toFixed` string keys (see [Scaling](#scaling-at-millions-of-triangles)) |
| `splitToComponents(groups, options?)` | Decompose 4 split groups into per-component list (`{ pooled: true }` for the fast path) |
| `connectedComponentsIndexed(tris)` | Components of an already-indexed mesh via shared-vertex union-find |
| `decomposeIndexedGroups(indexed, smallThreshold?)` | Decompose indexed groups (shared pool + `[i,j,k]`) — soup-free |
| `mergeSmallComponents(comps, threshold?)` | Merge small fragments into nearest same-group neighbor |
| `mergeSmallIndexedComponents(comps, threshold)` | Fold small indexed components into the largest |
| `mergeComponents(picks)` | Merge user-selected component soups into welded result |
| `selectSplits(groups, selections)` | Select specific groups with optional flip |

### `splitToComponents(groups, options?)`

Decompose each of the 4 split groups into connected components.

- **groups**: `{ aInside, aOutside, bInside, bOutside }` from `splitMeshPair`
- **options.pooled**: `boolean` — route each group through `findConnectedComponentsPooled` (identical result, no `toFixed` string keys). Default off.
- **options.tolerance**: `number` — vertex-weld quantization for the pooled path (default `1e-6`)
- **Returns**: `[{ mesh: "A"|"B", side: "inside"|"outside", index: number, soup: Triangle[], triCount: number }, ...]` — sorted largest-first within each group

### Scaling at millions of triangles

`findConnectedComponents` and the default `splitToComponents` key their edge map on `toFixed(6)` **strings**; at millions of triangles that string hashing dominates time and heap. Three opt-in, back-compatible integer-id paths avoid it — the default string paths are unchanged.

#### `findConnectedComponentsPooled(soup, options?)`

Same shared-**edge** adjacency and largest-first ordering as `findConnectedComponents`, but each distinct vertex is hashed to an integer id so the edge map uses integer keys (`lo * P + hi`) instead of string concatenation. Identical result on clean input.

- **options.tolerance**: `number` — vertex-weld quantization (default `1e-6`, mirroring the default's 6-dp rounding)
- **Returns**: `Triangle[][]` — components, largest-first

#### `connectedComponentsIndexed(tris)`

Components of an **already-indexed** mesh via shared-**vertex** union-find over pool ids — O(N·α(N)), no soup, no string keys.

- **tris**: `[[i,j,k], ...]` — index triples into a shared points pool
- **Returns**: `[[[i,j,k], ...], ...]` — an array of components, each an array of its index-triple triangles

> **Vertex vs edge:** union-find groups by shared **vertex**, which is *coarser* than the soup path's shared **edge** relation (it also joins triangles meeting at a single vertex). On a clean, seam-welded boolean result the two agree; on meshes with genuine vertex-only touches the indexed decompose yields fewer, larger components. For an exact edge-based partition over soup, use `findConnectedComponentsPooled`.

#### `decomposeIndexedGroups(indexed, smallThreshold?)`

Decompose the four indexed groups (from `indexGroups(...)` or `bmsBooleanOp(..., { indexed: true }).indexed`) into connected components — the indexed twin of `splitToComponents`, keeping the `[i,j,k]` form.

- **indexed**: `{ points, groups: { aInside, aOutside, bInside, bOutside } }`
- **smallThreshold**: `number` — components below this triangle count are folded into their group's largest (default `0` = off)
- **Returns**: `[{ mesh, side, group, index, points, triangles, triCount }, ...]` where `triangles` are `[i,j,k]` triples into the shared `points`

#### `mergeSmallIndexedComponents(comps, threshold)`

Fold indexed components below `threshold` triangles into the largest component. Mirrors `mergeSmallComponents` for the indexed representation.

### `mergeSmallComponents(comps, threshold?)`

Merge small fragment components into their nearest same-group larger component by centroid proximity.

- **comps**: Component array from `splitToComponents`
- **threshold**: Triangle count below which a component is merged (default: `50`)
- **Returns**: Reduced component array with fragments absorbed

### `mergeComponents(picks)`

Merge an arbitrary selection of component soups into a single welded result.

- **picks**: `[{ soup: Triangle[], flip?: boolean }, ...]`
- **Returns**: `{ soup, points, triangles }` or `null`

---

## Intersection Functions

| Function | Description |
|----------|-------------|
| `triTriIntersection(triA, triB)` | Moller tri-tri intersection -> segment |
| `triTriIntersectionDetailed(triA, triB)` | With signed distances |
| `intersectMeshPair(trisA, trisB)` | Find all intersection segments between two meshes |
| `intersectMeshPairTagged(trisA, trisB)` | Like above but with source triangle indices |
| `chainSegments(segments, threshold)` | Chain segments into polylines |
| `simplifyPolyline(points, spacing)` | Distance-based simplification |

### Spatial Grid

| Function | Description |
|----------|-------------|
| `buildSpatialGrid(tris, cellSize)` | Build XY spatial hash (for Z-ray) |
| `buildSpatialGridOnAxes(tris, cellSize, getA, getB)` | Build spatial hash on arbitrary axes |
| `queryGrid(grid, bb, cellSize)` | Query XY spatial hash |
| `queryGridOnAxes(grid, a, b, cellSize)` | Query arbitrary-axis spatial hash |

### Bounding Boxes

| Function | Description |
|----------|-------------|
| `computeBBox(tris)` | Compute axis-aligned bounding box of a triangle array |
| `triBBox(tri)` | Compute bounding box of a single triangle |
| `bboxOverlap(a, b)` | Test if two bounding boxes overlap |
| `estimateAvgEdge(tris)` | Estimate average edge length of a triangle array |

---

## Normal Functions

| Function | Description |
|----------|-------------|
| `triNormal(tri)` | Unit face normal of a triangle |
| `ensureZUpNormals(tris)` | Flip downward-facing triangles to Z-up |
| `flipAllNormals(tris)` | Reverse all triangle winding |
| `classifyNormalDirection(tris, isClosed, volume)` | Classify dominant normal direction |
| `computeSignedVolume(tris)` | Signed volume via divergence theorem |
| `computeProjectedArea(tris, plane)` | Projected footprint area |
| `compute3DSurfaceArea(tris)` | True 3D surface area |
| `orientSolid(soup, options?)` | Topological winding coherence + signed-volume direction (v0.5.7) |

### `orientSolid(soup, options?)` (v0.5.7)

Fixes "checkerboard normals" — meshes that are watertight but contain patches of flipped winding (common with survey DXF `3DFACE` input, which carries no winding convention). Per-triangle heuristics can't fix this; `orientSolid` does it topologically in two steps:

1. **Coherence** — flood-fill across shared manifold edges, flipping each neighbour so adjacent triangles traverse their shared edge in opposite directions. Pure topology — no centroid rays, no Z-up guessing. After this, every triangle in a connected component agrees.
2. **Direction** — one global decision per component via signed volume: negative volume means the coherent family points inward, so the whole component is flipped. Exact for closed components; open sheets are left as-coherent.

Propagation deliberately does not cross non-manifold edges (3+ triangles), where orientation is ambiguous. The input soup is not mutated.

- **options.outward**: `boolean` (default `true`) — closed components face outward; set `false` for inward
- **Returns**: `{ soup, diagnostics }` where diagnostics is `{ components, flippedForCoherence, componentsFlippedForDirection, windingViolationsBefore, windingViolationsAfter, signedVolume, closedComponents, openComponents }`

```javascript
import { orientSolid, computeSignedVolume } from 'trimesh-boolean';

var oriented = orientSolid(booleanResult.soup);
console.log(oriented.diagnostics.windingViolationsBefore, '→',
            oriented.diagnostics.windingViolationsAfter); // e.g. 16000 → 0
console.log('volume:', oriented.diagnostics.signedVolume);
```

---

## Repair Functions

See [[Mesh Repair]] for the full repair pipeline (`repairMesh`), the honest closer `closeSolid()` (v0.5.7), and all standalone repair functions.

---

## Utility Functions

| Function | Description |
|----------|-------------|
| `dist3(a, b)` | 3D Euclidean distance |
| `distSq3(a, b)` | Squared 3D distance |
| `triangleArea3D(tri)` | Triangle area via cross product |
| `computeBounds(points)` | Axis-aligned bounding box |
| `cross(a, b)` | 3D cross product |
| `lerpVert(a, b, t)` | Linear vertex interpolation |
| `countOpenEdges(tris)` | Count boundary and non-manifold edges |
| `vKey(v)` | Vertex to string key for spatial hashing |
| `edgeKey(k1, k2)` | Canonical edge key from two vertex keys |
| `createVertexPool(tolerance)` | Shared vertex pool with spatial hash deduplication |

---

## Boolean Internals (Advanced)

| Function | Description |
|----------|-------------|
| `classifyPointMultiAxis(point, otherTris, grids)` | Classify inside/outside via 3-axis majority vote |
| `classifyByFloodFill(tris, crossedMap, otherTris, otherGrids)` | BFS flood-fill classification with multi-axis seeds |
| `fanTriangulate(tri, segments)` | Fan triangulation of crossed triangle (primary method) |
| `retriangulateWithSteinerPoints(tri, segments)` | CDT split of crossed triangle with Steiner points (fallback) |
| `buildCurtainAndCap(tris, floorOffset)` | Extrude boundary to floor + cap |
| `generateClosingTriangles(tris, maxDist)` | Iteratively close boundary gaps |

**Internal (non-exported) functions:**

| Function | Description |
|----------|-------------|
| `splitStraddlingAndClassify(...)` | Split crossed tris via fan triangulation, classify via border-segment priority + half-space fallback |
| `halfSpaceTest(point)` | Classify a point against the nearest intersection segment |
| `segHalfSpace(point, seg)` | Classify a point against a specific segment's other-mesh triangle plane |

# BMS Pipeline

The **BMS (Brent's Mega Soup)** pipeline is a boolean pipeline designed specifically for open surfaces. It was introduced in v0.4.0 and has been refined through v0.5.x releases.

## Why BMS?

The original boolean pipeline uses ray-casting to classify triangles as inside/outside. This works well for closed solids but fails for open surfaces — rays escape through open edges and give wrong results.

BMS solves this with:
- **Shared Steiner points** via a vertex pool — both meshes share the exact same object reference at each intersection location
- **Identity-based segment chaining** — integer ID lookup instead of distance threshold
- **Fan triangulation** with guaranteed constraint edges
- **Hybrid classification** (v0.5.0) — boundary topology for open meshes, barrier-normal for closed meshes
- **Heffalump per-triangle classifier** (v0.5.5) — for defective/non-manifold meshes

## Pipeline Stages

### 1. Pre-Repair (optional)

If `options.preRepair` is enabled, the pipeline resolves T-junctions and welds vertices before splitting. This fixes common mesh defects that would otherwise cause classification errors.

### 2. Intersection (`bmsIntersect`)

Compute all triangle-triangle intersections with a shared vertex pool. Every segment endpoint goes through the pool — both meshes get the exact same object reference at each intersection location. This eliminates the string-matching and tolerance-based deduplication that plagued the original pipeline.

### 3. Splitting (`bmsSplit`)

Re-triangulate all crossed triangles using fan triangulation with pool vertex references. Produces a **tagged mega soup**: every triangle carries `mesh: "A"|"B"` and `origIdx` tags so it can be traced back to its source.

### 4. Chaining (`bmsChain`)

Chain intersection segments into ordered polylines using pool vertex identity. Two segments sharing a pool vertex connect by definition — no distance threshold needed.

### 5. Closing (`bmsClosePolylines`)

Build mesh edge polygons connecting intersection polylines via:
- **Graph-walks** between polyline endpoints
- **Boundary edge-walks** along the mesh open boundary
- **Barrier-aware BFS** that avoids crossing intersection lines

### 6. Classification (`bmsClassify`)

Hybrid classification using barrier flood-fill to produce connected components per mesh:

| Mesh type | Classification method |
|-----------|----------------------|
| **Open** | Boundary topology — component touching mesh open boundary = outside, enclosed by barriers = inside |
| **Closed** | Barrier-normal — dot product of component direction vs other mesh's face normal at barrier edges |

Also extracts per-component boundary walk segments (`componentWalks`) for visualization in the demo.

### 7. Heffalump Fallback (v0.5.5)

If meshes have defective topology (detected by `shouldUseHeffalump`), the pipeline falls back to per-triangle classification:
- **Closed other mesh**: ray-cast centroid (odd crossings = inside)
- **Open other mesh**: nearest surface triangle normal check

See [[API Reference#heffalump-classifier]] for details.

## Usage

```javascript
import { bmsBooleanOp, splitToComponents } from 'trimesh-boolean';

// Full pipeline — returns groups without combining
var bms = bmsBooleanOp(meshA, meshB, null, { preRepair: true });

// Access results
bms.groups       // { aInside, aOutside, bInside, bOutside }
bms.segments     // pool-vertex intersection segments
bms.polylines    // chained intersection polylines
bms.meshEdgePolys // { A: {...}, B: {...} } — per-mesh boundary polygons
bms.componentWalks // per-component boundary walk segments
bms.pool         // shared vertex pool

// Decompose into components for per-region analysis
var comps = splitToComponents(bms.groups);

// Or combine directly with an operation
var result = bmsBooleanOp(meshA, meshB, 'subtract', { preRepair: true });
```

## Version History

| Version | Change |
|---------|--------|
| v0.4.0 | Initial BMS pipeline — shared vertex pool, identity chaining, fan triangulation |
| v0.5.0 | Hybrid classification — boundary topology for open, barrier-normal for closed |
| v0.5.4 | Exact arithmetic predicates (`robust-predicates`, `tiny-exact-math`) |
| v0.5.5 | Heffalump per-triangle classifier for defective meshes |
| v0.5.6 | README/export cleanup, demo rebuild |

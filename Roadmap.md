# Roadmap

## v0.7.6 — Corner near-miss: no needle across a split edge — SHIPPED

When two meshes have corners a few microns apart (a solid extruded from a polygon drawn on a wall vertex),
the vertex pool merges them, but `bmsRetriangulate` matched pool vertices to the host triangle's corners by
exact key only. The merged vertex entered the CDT a hair from the corner and was capped across a split edge:
a 28 m x 1 µm needle on Kirra's WALL x EXTRUDED405 split. 0.7.6 treats a pool vertex within the pool
tolerance of a corner AS that corner. Real-pair regression test (shifted to a local origin). See [[BMS Pipeline]].

Releases 0.6.6 – 0.7.5 are recorded in the repository's `CHANGELOG.md`.

## v0.6.5 — Hole-free T-junction near-edge snap — SHIPPED

`resolveTJunctionsHoleFree` snaps each on-edge hit to its perpendicular projection (the point exactly on
the host edge) before re-triangulating, instead of inserting the neighbour's raw off-edge vertex. Boolean/
clip seams place the hanging vertex *within tolerance* of the edge but not on it; the raw insert left
wafer-thin Delaunay slivers, dropped some as "outside parent" (→ holes), and left the vertex a residual
T-junction. Now the fan tiles the parent exactly. Measured (flat 10 m triangle, 0.5 mm-off hits): before
`tj 8→7` / min sub-area `2.5e-4`; after `tj 8→0` / min sub-area `0.25`, no new open edges, local + UTM.
See [[Mesh Repair]]. (v0.6.2–0.6.4 introduced the hole-free pair + on-edge perf fixes.)

---

## v0.5.8 — Auto-Classifier (kill the heffalump checkbox) — SHIPPED

Implemented in v0.5.8 (together with the fan-sliver guard, Known Issue #21). `bmsBooleanOp({ classifier: "auto" })` is the default:

1. **Census** inputs — closed / open-one-loop / messy (via `shouldUseHeffalump`-style checks; messy → heffalump + auto pre-repair)
2. **Run hybrid, then verify post-conditions:**
   - *Partition check* — if intersection segments exist, BOTH meshes must have non-empty inside AND outside groups
   - *Chain-closure check* — every intersection polyline closes or ends on a mesh boundary; a chain dying mid-mesh = guaranteed flood leak
   - *Barrier constraint* — triangles sharing a segment edge classify to opposite sides
3. **On any failure, re-run ONLY the classification stage with heffalump on the existing mega soup** — intersection/pool/split are classifier-independent, so this costs milliseconds, not a re-split
4. **Report which path ran per mesh**, e.g. `classifier: { A: "hybrid", B: "heffalump (barrier gap)" }`

Motivated by Known Issue #20 (silent partition failure on real mine data). The post-condition checks are exported standalone as `verifyBmsClassification()`.

---

## v0.6.0 — Intersection Robustness & Precision

### Problem Statement

The BMS pipeline has correct classification but **intersection detection** can miss triangle-triangle crossings for real-world mine geometry. Large UTM-coordinate meshes with near-coplanar faces are the primary challenge.

### Planned Improvements

#### 1. Shewchuk's Adaptive Predicates (HIGH VALUE)
Replace fixed-epsilon orientation tests with exact adaptive predicates from `robust-predicates`. Already partially implemented in v0.5.4. Remaining work: apply to all orientation tests in the Moller intersection and CDT fallback paths.

#### 2. Steiner Point Reprojection (MEDIUM VALUE)
After computing an intersection point, project it back onto both original triangle planes to ensure it lies exactly on both surfaces. Prevents altered normals in re-triangulated faces.

#### 3. Spatial Grid Improvements (MEDIUM VALUE)
Ensure all potentially-intersecting triangle pairs are tested. Options:
- Conservative expansion (add triangles to all cells their bbox touches)
- Two-level grid for varying triangle sizes
- BVH acceleration

#### 4. Near-Coplanar Handling (MEDIUM VALUE)
Options ranging from lowering the rejection threshold to full coplanar polygon intersection or Simulation of Simplicity (SoS).

### Test Cases
1. Kirra terrain + convoluted — 9 components (regression)
2. Kirra terrain + cylinder — A-inside = 894 (regression)
3. Cube vs cube — clean closed solid subtract (regression)
4. `project-TRIMESH.kap` — PRESPLIT-A vs SHELL: clean block-shaped cut

---

## Future Ideas

- ~~**Integer-id connected components** (drop `toFixed` string keys at scale)~~ — **done (0.5.12):** `findConnectedComponentsPooled`, `splitToComponents({ pooled: true })`, and soup-free `decomposeIndexedGroups`. See [[API Reference|API-Reference#scaling-at-millions-of-triangles]].
- **Integer-id classic pipeline** — the remaining `toFixed` sites (`bmsSplit`, `heffalumpClassify`, `classifyTriangles`, `splitTriangles`, `fillOpenLoops`, `resolveTJunctions`, `math.vKey`) still use string keys; porting them off `vKey` risks the classic pipeline, so left as future work.
- **Web Worker offloading** for large meshes (100K+ triangles)
- **Streaming/chunked processing** for very large surfaces
- **Selectable gap filling** — detect loops, then fill only user-selected ones
- **Segment-constrained flood fill** — stop at segment boundaries for cleaner multi-crossing classification

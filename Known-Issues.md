# Known Issues

## Resolved Issues

### 1. Z-Ray Classification: +Z Only (Open Surfaces)
**Status:** RESOLVED

Replaced single-axis Z-only ray casting with 3-axis majority vote (`classifyPointMultiAxis`). Casts rays along +Z, +X, and +Y — 2+ inside votes = inside. Handles any geometry from flat terrain to vertical walls.

### 2. Flood-Fill Barrier Incomplete for Open Surfaces
**Status:** RESOLVED (partially — see #9 for full fix)

Two combined fixes: multi-axis seed classification (majority vote across 3 axes) and vertex-adjacency sub-triangle classification (inherits from adjacent non-crossed triangles via shared vertices).

### 9. Open Cup / Open Surface Not Splitting Correctly
**Status:** RESOLVED

Non-crossed triangles of open surfaces were misclassified because flood-fill ray-casting is unreliable for open meshes (rays escape through open edges). Fixed with:
1. **Half-space test for ALL triangles** — uses the other mesh's triangle normal at the intersection
2. **Calibrated normal convention** — auto-detected by sampling points near the intersection
3. **Confidence propagation** — correct classifications override wrong flood-fill results

### 11. All-Steiner Pocket Triangles from CDT
**Status:** RESOLVED

CDT produced sub-triangles where all 3 vertices were Steiner points on the intersection line. New `fanTriangulate()` as primary method reduced pocket triangles from 93 to 5 across test meshes (95% reduction).

### 12. Border-Segment Classification and Constraint Enforcement
**Status:** IMPLEMENTED (v0.3.0) — improved but residual spill remains

Added border-segment priority (Step D0) and constraint enforcement (Step E3). Multi-crossing classification significantly improved but sub-triangles sharing only a vertex with a segment can still pick the wrong nearest segment.

### 14. Fill Gaps Not Selectable
**Status:** RESOLVED (v0.5.7) by `closeSolid()`

`fillOpenEdgeLoops` fills ALL open loops, but for terrain surfaces some open edges are intentional boundaries. `closeSolid()` resolves this with a size threshold instead of a selection UI: pinhole loops (≤ `maxCapLoopVerts` vertices) are capped locally, large structural openings are never capped and are reported in the diagnostics (`skippedLargeLoops`).

### 15. extractBoundaryLoops: Triangular Pinholes Undetectable
**Status:** RESOLVED (v0.5.7)

An off-by-one (`loop.length > 2` checked before the closing vertex was counted) made 3-vertex loops — a single missing triangle — undetectable. This is likely why the forceClose "safety net" existed at all: the most common small hole was invisible to the loop detector, so the pipeline carpet-bombed instead.

### 16. extractBoundaryLoops: Pinch-Vertex Petals Lost
**Status:** RESOLVED (v0.5.7)

A pinch vertex where 2+ loops meet (boundary degree 4, 6, ...) was consumed by the first loop walked, so the remaining petals could never close. Fixed by consuming **edges** instead of marking vertices used — a pinch vertex now resolves naturally into separate simple loops.

### 17. extractBoundaryLoops: Mixed-Winding Walks Dead-End
**Status:** RESOLVED (v0.5.7)

Merged boolean results can contain regions of opposite winding (user-flipped normals, mixed Z+/Z− regions), so walking directed half-edges dead-ended mid-loop. Fixed by chaining **undirected** edges; `triangulateLoop()` corrects cap orientation afterwards via the Newell normal.

### 18. Constrainautor Infinite Loop (Frozen Tabs)
**Status:** RESOLVED (v0.5.7)

Degenerate loop input could send the Constrainautor CDT path into an infinite loop, freezing the browser tab. Guarded in the `boundaryLoops` rewrite.

### 20. Hybrid Classifier: Flood Fill Leaks Through Barrier Gaps
**Status:** RESOLVED (v0.5.8) by the auto-classifier

On real mine data (~190k-triangle survey vs an extruded prism), the hybrid classifier's flood fill leaked through a gap in the intersection barrier and the survey never partitioned — 3 components instead of 4, with no error. Since v0.5.8 `bmsBooleanOp` defaults to `classifier: "auto"`: census (non-manifold → heffalump + pre-repair), hybrid run, then partition / chain-closure / barrier post-condition verification via the new `verifyBmsClassification()`; any failure re-runs only the classification stage with the heffalump on the existing mega soup, per mesh. `result.classifier` reports which path ran (e.g. `{ A: "hybrid", B: "heffalump (partition)" }`). No caller needs a Force Heffalump checkbox anymore.

### 21. Fan-Sliver Re-Triangulation on Extreme Size Mismatch
**Status:** RESOLVED (v0.5.8) by the fan-sliver guard

Splitting a giant triangle (e.g. a 50 m wall face) against a dense intersection chain made the fan triangulators emit needle slivers from the face's far corners to every chain point — coin-flip classification and visible "spurs". Since v0.5.8 both fan triangulators detect extreme triangle/chain size mismatch (max edge ≥ 32× chain spacing, ≥ 16 chain points) and switch to a chain-constrained CDT seeded with graded chain-offset rows plus an interior hex lattice. Added points are strictly interior — no T-junctions. Regression result: needles (normalised aspect > 100) from ~160 to 0.

### 19. Checkerboard Normals on Watertight Results
**Status:** RESOLVED (v0.5.7) by `orientSolid()`

Boolean results built from inputs with no winding convention (e.g. survey DXF 3DFACE) could be watertight yet have thousands of winding violations — patches of flipped triangles. Every volume tool reported a different wrong number, and per-triangle heuristics couldn't fix it. `orientSolid()` resolves it topologically: edge-coherence flood fill, then one signed-volume direction decision per component.

---

## Open Issues

### 13. mergeSmallComponents Over-Merging
**Severity:** Low

`mergeSmallComponents` can absorb legitimate small zones into larger ones for double-crossing scenarios. **Workaround:** Use a lower threshold or skip merging for complex multi-crossing meshes.

---

## Backlog

| Item | Status |
|------|--------|
| Jittered ray-cast edge case verification | Open — verify sub-mm edges, UTM 600000+, near-vertical triangles |
| Performance: Large mesh support (100K+) | Open — consider Web Workers, BVH tree, chunked processing |
| Half-space calibration sample size | Open — consider per-triangle normal consistency pre-check |

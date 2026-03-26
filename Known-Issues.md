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

---

## Open Issues

### 13. mergeSmallComponents Over-Merging
**Severity:** Low

`mergeSmallComponents` can absorb legitimate small zones into larger ones for double-crossing scenarios. **Workaround:** Use a lower threshold or skip merging for complex multi-crossing meshes.

### 14. Fill Gaps Not Selectable
**Severity:** Medium — planned for v0.3.1

`fillOpenEdgeLoops` fills ALL open loops, but for terrain surfaces some open edges are intentional boundaries. Needs a two-step API: detect loops, then fill only selected ones.

---

## Backlog

| Item | Status |
|------|--------|
| Jittered ray-cast edge case verification | Open — verify sub-mm edges, UTM 600000+, near-vertical triangles |
| Performance: Large mesh support (100K+) | Open — consider Web Workers, BVH tree, chunked processing |
| Half-space calibration sample size | Open — consider per-triangle normal consistency pre-check |

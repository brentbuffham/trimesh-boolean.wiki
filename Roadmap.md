# Roadmap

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

- **Web Worker offloading** for large meshes (100K+ triangles)
- **Streaming/chunked processing** for very large surfaces
- **Selectable gap filling** — detect loops, then fill only user-selected ones
- **Segment-constrained flood fill** — stop at segment boundaries for cleaner multi-crossing classification

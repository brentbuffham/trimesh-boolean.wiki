# Boolean Algorithm — Step by Step

This page explains how the boolean algorithm works internally, from intersection detection through to the final welded result.

## Step 1: Intersection Detection

Find all triangle-triangle intersection segments between mesh A and mesh B using the **Moller algorithm**.

- Each segment records its source triangle indices (`idxA`, `idxB`)
- Builds a `crossedMap` — which triangles are "crossed" by the other mesh
- **Caveat:** Moller can miss near-coplanar or edge-on intersections. Deterministic jitter offsets mitigate this. v0.5.4 added exact arithmetic predicates for robustness.

## Step 2: Spatial Grid Construction

Build 3 spatial hash grids per mesh (XY, YZ, XZ) for accelerated ray casting along Z, X, and Y axes.

- Cell size is `2x` the average edge length of each mesh
- Three grids enable multi-axis ray casting (no single-axis blind spots)
- **Caveat:** Very small or very large meshes (sub-mm edges, or UTM 600000+) can cause hash collisions. The library centroid-shifts large coordinates internally.

## Step 3: Flood-Fill Classification

BFS from non-crossed seed triangles to classify connected regions as inside/outside via **multi-axis majority vote**.

- Seed triangles ray-cast along +Z, +X, +Y; 2+ inside votes = inside
- Classification propagates to all connected non-crossed triangles in the same component
- **Caveat (open surfaces):** Ray-casting against an open mesh is unreliable — rays can escape through open edges and give wrong inside/outside results. For open surfaces, Step 5 corrects these errors using the half-space test.

## Step 4: Fan Triangulation

Split every crossed triangle at its intersection segment endpoints using **fan triangulation** (CDT fallback for edge cases).

1. Chain intersection segments into ordered polylines
2. Identify boundary entry/exit points via barycentric coordinates
3. Fan from each original vertex to sequential chain points — every sub-triangle has at least 1 original vertex and 1 edge on the intersection boundary
4. Winding consistency check against the original triangle's normal

This eliminates "pocket triangles" (all-Steiner sub-triangles) that plagued the CDT-only approach — reduced from 93 to 5 across test meshes.

**CDT fallback** triggers for: multiple disconnected polylines, entry/exit on same edge, chain endpoint at original vertex.

## Step 5: Half-Space Classification

Classify every triangle (non-crossed and crossed sub-triangles) using a multi-stage approach:

### Stage D0 — Border-segment priority
If a crossed sub-triangle shares an edge with an intersection segment, classify its centroid directly against that specific segment's other-mesh triangle plane. This prevents "nearest segment" from picking a wrong crossing in multi-crossing scenarios.

### Stages D1-D4 — Fallback chain
1. Half-space test against nearest segment
2. Vertex adjacency inheritance
3. Sub-triangle centroid half-space
4. Ray-cast centroid (last resort)

### Stage E3 — Constraint enforcement
After initial classification and adjacency propagation, iterate through all segment edges. Sub-triangles sharing a segment edge **must** have opposite classifications (one inside, one outside). Violations are corrected using the specific segment's plane.

### Calibration
The normal convention (outward vs inward) is auto-detected by sampling points near the intersection, offsetting along the triangle normal, and ray-casting.

### Why this works for open surfaces
Unlike ray-casting (which counts boundary crossings and fails for non-watertight meshes), the half-space test only needs local geometry at the intersection.

## Step 6: Seam Deduplication

Merge coincident vertices along the intersection boundary to produce a clean seam.

- Tolerance-based deduplication at `1e-4`
- Applied independently to each of the 4 groups (aInside, aOutside, bInside, bOutside)

## Step 7: Normal Propagation

Ensure consistent winding order across the result mesh.

- BFS-based winding propagation from a seed triangle
- Falls back to Z-up normal enforcement if BFS doesn't reach all triangles

## Step 8: Group Combination

Combine inside/outside groups based on the requested operation:

| Operation | Formula | Groups kept |
|-----------|---------|-------------|
| `subtract` | A \ B | A-outside-B + B-inside-A (flipped) |
| `union` | A ∪ B | A-outside-B + B-outside-A |
| `intersect` | A ∩ B | A-inside-B + B-inside-A |

## Step 9: Weld & Return

Weld the combined triangle soup into an indexed mesh and return `{ soup, points, triangles }`.

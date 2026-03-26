# trimesh-boolean

Triangle mesh boolean operations for JavaScript — **supports open surfaces**.

Unlike every other mesh boolean package in the npm ecosystem, `trimesh-boolean` works on open (non-watertight) meshes like terrain surfaces, DTMs, and partial shells. It also works on closed solids.

## Why trimesh-boolean?

| Package | Open surfaces? | Approach |
|---------|----------------|----------|
| three-bvh-csg | No | BVH-accelerated BSP |
| three-csg-ts | No | BSP tree (TS) |
| manifold-3d | No | WASM C++ |
| **trimesh-boolean** | **Yes** | Moller intersection + fan triangulation + shared Steiner points + hybrid classification + heffalump classifier |

Every existing package requires **closed, manifold** input. If you're working with terrain surfaces, geological models, or any open mesh — they won't work. `trimesh-boolean` will.

## Quick Links

- **[Live Demo](https://brentbuffham.github.io/trimesh-boolean/)** — interactive 3D boolean demo
- **[npm](https://www.npmjs.com/package/trimesh-boolean)** — `npm install trimesh-boolean`
- **[GitHub](https://github.com/brentbuffham/trimesh-boolean)** — source code

## Wiki Contents

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation, quick start, data model |
| [[API Reference]] | Complete function reference |
| [[BMS Pipeline]] | The BMS (Brent's Mega Soup) pipeline for open surfaces |
| [[Algorithm]] | Step-by-step boolean algorithm walkthrough |
| [[Mesh Repair]] | Repair pipeline and individual repair functions |
| [[Three.js Adapter]] | Using trimesh-boolean with Three.js |
| [[Kirra Integration]] | Working with Kirra mining surface data |
| [[Known Issues]] | Known issues, backlog, and workarounds |
| [[Roadmap]] | Future plans (v0.6.0+) |

## Dependencies

- **[delaunator](https://github.com/mapbox/delaunator)** — Fast Delaunay triangulation
- **[@kninnug/constrainautor](https://github.com/kninnug/Constrainautor)** — Constrained Delaunay
- **[robust-predicates](https://github.com/mourner/robust-predicates)** — Exact arithmetic orientation and incircle tests
- **[tiny-exact-math](https://www.npmjs.com/package/tiny-exact-math)** — Exact cross product and dot product for degenerate-case handling

Optional peer dependency:
- **[three](https://threejs.org/)** `>=0.150.0` — Only needed for `trimesh-boolean/three` adapter

## License

MIT

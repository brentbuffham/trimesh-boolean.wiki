# Getting Started

## Install

```bash
npm install trimesh-boolean
```

Or use the CDN for browser scripts:

```html
<script src="https://unpkg.com/trimesh-boolean/build/trimesh-boolean.min.js"></script>
<!-- Exposes window.TrimeshBoolean -->
```

## Data Model

The library uses plain JavaScript objects — no classes, no Three.js types:

```javascript
// Vertex
{ x: number, y: number, z: number }

// Triangle (soup format)
{ v0: Vertex, v1: Vertex, v2: Vertex }

// Welded triangle (indexed format)
{ vertices: [Vertex, Vertex, Vertex] }

// Segment
{ p0: Vertex, p1: Vertex }
```

## Quick Start

### One-shot boolean

```javascript
import { boolean } from 'trimesh-boolean';

var meshA = [
  { v0: {x:0,y:0,z:0}, v1: {x:2,y:0,z:0}, v2: {x:1,y:2,z:0} },
  // ... more triangles
];
var meshB = [/* ... */];

var result = boolean(meshA, meshB, 'subtract');
// result = { soup: Triangle[], points: Vertex[], triangles: WeldedTri[] }
```

### Split-and-pick workflow

Inspect groups before merging — useful when you want manual control:

```javascript
import { splitMeshPair, mergeSplitGroups } from 'trimesh-boolean';

var split = splitMeshPair(meshA, meshB);
// split.groups = { aInside, aOutside, bInside, bOutside }
// split.segments = TaggedSegment[]

var merged = mergeSplitGroups(split.groups, 'union');
```

### Custom surface workflow

Pick individual components for full control over the result:

```javascript
import { splitMeshPair, splitToComponents, mergeSmallComponents, mergeComponents } from 'trimesh-boolean';

var split = splitMeshPair(meshA, meshB);
var comps = splitToComponents(split.groups);
// comps = [{ mesh:"A", side:"inside", index:0, soup:[...], triCount:599 }, ...]

comps = mergeSmallComponents(comps, 50);  // collapse tiny fragments

var picked = mergeComponents([
  { soup: comps[0].soup },              // keep A-inside #0
  { soup: comps[2].soup, flip: true }   // keep B-outside #0, flip normals
]);
```

### BMS Pipeline (recommended for open surfaces)

```javascript
import { bmsBooleanOp } from 'trimesh-boolean';

var bms = bmsBooleanOp(meshA, meshB, null, { preRepair: true });
// bms.groups = { aInside, aOutside, bInside, bOutside }
// bms.segments, bms.polylines, bms.meshEdgePolys, bms.componentWalks, bms.pool
```

See [[BMS Pipeline]] for full details.

### Heffalump Classifier (defective meshes)

```javascript
import { heffalumpClassify, shouldUseHeffalump } from 'trimesh-boolean';

if (shouldUseHeffalump(meshA, meshB)) {
  var hResult = heffalumpClassify(megaSoup, segments, meshA, meshB);
  // hResult.aInside, hResult.aOutside, hResult.bInside, hResult.bOutside
}
```

### Just intersection segments (no boolean)

```javascript
import { intersectMeshPair } from 'trimesh-boolean';

var segments = intersectMeshPair(meshA, meshB);
// segments = [{ p0: {x,y,z}, p1: {x,y,z} }, ...]
```

### Manual reclassification

```javascript
import { reclassifyAtPoint } from 'trimesh-boolean';

var fix = reclassifyAtPoint(groups, clickX, clickY, clickZ, 0.01);
// fix = { moved: true, mesh: "A", from: "inside", to: "outside" }
```

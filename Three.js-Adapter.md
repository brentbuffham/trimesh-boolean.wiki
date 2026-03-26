# Three.js Adapter

trimesh-boolean includes a Three.js adapter for working directly with Three.js meshes.

> **Note:** Three.js (`>=0.150.0`) is an optional peer dependency — only needed if you use the adapter.

## Import

```javascript
import { booleanFromMeshes, meshToSoup, soupToMesh } from 'trimesh-boolean/three';
```

## Functions

### `booleanFromMeshes(threeGroupA, threeGroupB, operation)`

Perform a boolean operation directly on Three.js meshes or groups.

```javascript
var resultMesh = booleanFromMeshes(threeGroupA, threeGroupB, 'subtract');
scene.add(resultMesh);
```

### `meshToSoup(threeMesh)`

Convert a Three.js mesh to triangle soup format.

```javascript
var soup = meshToSoup(threeMesh);
// soup = [{ v0, v1, v2 }, ...]
```

### `soupToMesh(soup, options?)`

Convert triangle soup back to a Three.js mesh.

```javascript
var mesh = soupToMesh(soup, { color: 0xff0000 });
scene.add(mesh);
```

## Full Example

```javascript
import * as THREE from 'three';
import { booleanFromMeshes, meshToSoup, soupToMesh } from 'trimesh-boolean/three';

// Create two Three.js meshes
var boxGeom = new THREE.BoxGeometry(2, 2, 2);
var sphereGeom = new THREE.SphereGeometry(1.5, 32, 32);

var boxMesh = new THREE.Mesh(boxGeom, new THREE.MeshStandardMaterial());
var sphereMesh = new THREE.Mesh(sphereGeom, new THREE.MeshStandardMaterial());

// Boolean subtract
var result = booleanFromMeshes(boxMesh, sphereMesh, 'subtract');
scene.add(result);

// Or do it manually for more control
var soupA = meshToSoup(boxMesh);
var soupB = meshToSoup(sphereMesh);

import { splitMeshPair, splitToComponents } from 'trimesh-boolean';
var split = splitMeshPair(soupA, soupB);
var comps = splitToComponents(split.groups);
// ... pick components, then convert back
var outputMesh = soupToMesh(comps[0].soup, { color: 0x00ff00 });
```

# Kirra Integration

trimesh-boolean includes support for real-world mining surface data from the [Kirra](https://github.com/brentbuffham/Kirra) application.

## Kirra Surface Format

Kirra surfaces use the format `{ vertices: [{x,y,z}, ...] }` per triangle. To convert to trimesh-boolean soup:

```javascript
function kirraToSoup(surface) {
  var soup = [];
  for (var i = 0; i < surface.triangles.length; i++) {
    var verts = surface.triangles[i].vertices;
    if (verts && verts.length >= 3) {
      soup.push({ v0: verts[0], v1: verts[1], v2: verts[2] });
    }
  }
  return soup;
}
```

## Included Test Data

Pre-extracted Kirra surfaces are included in `examples/public/kirra-surfaces.json` with UTM coordinates centroid-subtracted for demo use:

| Surface | Triangles | Description |
|---------|-----------|-------------|
| Terrain | ~11,200 | Large open terrain surface |
| Cylinder | 60 | Simple closed surface |
| Cup | 16 | Small open surface |
| Convoluted Block | 32 | Open surface that crosses the terrain twice — hardest test case for multi-crossing classification |

## KAP Import/Export

The Three.js demo (`examples/index.html`) supports **Import KAP** and **Export KAP**:

- **Import KAP**: Reads `surfaces.json` from a Kirra `.kap` ZIP and populates the Mesh A/B dropdowns
- **Export KAP**: Writes a minimal Kirra-compatible archive (manifest + two surfaces for the current Mesh A and B) for round-tripping or testing in Kirra

## Working with UTM Coordinates

Kirra surfaces typically use UTM coordinates (e.g., 478000, 6771000). trimesh-boolean handles large coordinates by centroid-shifting internally to avoid floating-point precision issues with the spatial hash grid.

For the demo, the included surfaces have already been centroid-subtracted. If you're loading raw Kirra data, you may want to subtract the centroid yourself for visualization:

```javascript
function centroidShift(soup) {
  var cx = 0, cy = 0, cz = 0, n = 0;
  for (var t of soup) {
    for (var v of [t.v0, t.v1, t.v2]) {
      cx += v.x; cy += v.y; cz += v.z; n++;
    }
  }
  cx /= n; cy /= n; cz /= n;
  return soup.map(t => ({
    v0: { x: t.v0.x - cx, y: t.v0.y - cy, z: t.v0.z - cz },
    v1: { x: t.v1.x - cx, y: t.v1.y - cy, z: t.v1.z - cz },
    v2: { x: t.v2.x - cx, y: t.v2.y - cy, z: t.v2.z - cz }
  }));
}
```

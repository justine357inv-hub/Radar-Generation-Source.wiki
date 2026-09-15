# Face3D Reconstruction

## Purpose

Face3D reconstruction converts the mathematical plane representation of a VMF brush side into an actual ordered 3D polygon.

This is one of the critical stages of Radar-Generation-Source.

A VMF brush side provides a plane, but the plane itself does not directly provide the final polygon boundary.

The application must determine where that plane intersects the other planes belonging to the same brush.

## Concept

A convex Source brush can be represented as a collection of half-spaces:

```text
Brush
 ├── Plane A
 ├── Plane B
 ├── Plane C
 ├── Plane D
 ├── Plane E
 └── Plane F
```

For each plane:

```text
Plane A
   +
Intersections with B,C,D,E,F
   ↓
Candidate vertices
   ↓
Points lying on the plane
   ↓
Ordered polygon
   ↓
Face3D
```

## Reconstruction Process

For every brush side:

### 1. Select the target plane

The current brush side becomes the face being reconstructed.

```text
Target Plane = current side
```

### 2. Intersect plane pairs

The target plane is intersected with combinations of the other brush planes.

For three planes:

```text
P1
P2
P3
```

the application calculates:

```text
P1 ∩ P2 ∩ P3
```

A valid result is a 3D point where all three planes meet.

### 3. Validate the candidate point

The candidate point must satisfy the complete brush.

A point is considered inside/on the brush if it satisfies the half-space condition for every brush plane within a numerical tolerance.

Conceptually:

```text
for every plane:
    evaluate plane(point)

    if point violates plane:
        reject
```

This prevents unrelated plane intersections from becoming fake vertices.

### 4. Keep points belonging to the target face

Only points that lie on the target plane are retained.

The result is a collection of valid 3D vertices:

```text
v0
v1
v2
v3
...
```

### 5. Remove duplicates

Floating-point calculations can generate nearly identical points.

The reconstruction stage therefore requires epsilon-based vertex comparison.

For example:

```text
distance(v1, v2) < epsilon
```

means the two points should be treated as the same geometric vertex.

### 6. Sort the vertices

The vertices cannot simply be rendered in the order in which they were discovered.

They must be ordered around the face perimeter.

The general process is:

```text
Face normal
     ↓
Choose local coordinate basis
     ↓
Project vertices into 2D
     ↓
Calculate angle around centroid
     ↓
Sort
     ↓
Restore 3D coordinates
```

## Local Face Coordinates

Given a face normal:

```text
N
```

the algorithm constructs two perpendicular vectors:

```text
U
V
```

forming a local coordinate system on the plane.

Each vertex can then be represented as:

```text
x = dot(vertex, U)
y = dot(vertex, V)
```

The vertices can be sorted by their angle around the polygon centroid.

## Winding Order

Correct winding is important.

The reconstructed polygon must have a consistent orientation relative to its plane normal.

The application should calculate the polygon normal after sorting and compare it with the VMF plane normal.

If necessary, reverse the vertex order:

```text
[v0, v1, v2, v3]

↓

[v3, v2, v1, v0]
```

This ensures:

```text
polygon normal ≈ plane normal
```

## Degenerate Faces

A reconstructed face should be rejected if it has:

* fewer than 3 unique vertices
* zero or near-zero area
* collinear vertices
* invalid plane intersections
* numerically unstable geometry

## Face3D Data Model

A reconstructed face should conceptually contain:

```text
Face3D
 ├── vertices[]
 ├── normal
 ├── plane
 ├── center
 ├── area
 ├── material
 ├── brush reference
 └── classification
```

Additional metadata can later be added for:

* world/entity ownership
* visgroup
* floor level
* bombsite relationship
* radar visibility
* special geometry flags

## Why This Stage Matters

Everything after Face3D reconstruction depends on having reliable polygons.

The following stages require actual faces:

```text
Face3D
  ↓
Floor Detection
  ↓
Level Detection
  ↓
Polygon Projection
  ↓
Polygon Union
  ↓
Radar Generation
```

If face reconstruction is incorrect, later radar rendering will also be incorrect.

Therefore Face3D reconstruction should be independently validated before implementing more advanced radar processing.

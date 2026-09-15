# Multi-Level Geometry

Counter-Strike: Source maps are not necessarily single-plane environments.

A radar generator must therefore account for vertical structure.

## Example

A map may contain:

```text
Level 3
 └── Balcony

Level 2
 └── Upper floor

Level 1
 └── Main floor

Level 0
 └── Basement
```

A naïve top-down projection would combine all of these surfaces.

That can produce confusing radar geometry.

## Level Detection

After floor faces are reconstructed, their elevations can be analyzed.

Each face provides a representative Z coordinate.

The application can cluster nearby elevations:

```text
100.0
100.2
99.8
100.1
```

→ same level

while:

```text
100
264
512
```

→ different levels.

## Future Level Model

A level can contain:

```text
RadarLevel
 ├── elevation
 ├── floor faces
 ├── projected polygons
 ├── bounds
 └── metadata
```

## Radar Composition

Depending on the final implementation, levels may be:

* selected independently
* composited using visibility rules
* represented using different layers
* combined where appropriate

The important requirement is that geometry from unrelated elevations should not automatically destroy radar readability.

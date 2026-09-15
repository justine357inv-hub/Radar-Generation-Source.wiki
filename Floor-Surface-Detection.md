# Floor Surface Detection

## Purpose

The radar should primarily represent surfaces that players can occupy.

The project therefore needs to distinguish floor-like surfaces from:

* walls
* ceilings
* underside faces
* decorative geometry
* vertical structures
* inaccessible surfaces

## Surface Normal

The first classification signal is the reconstructed face normal.

For a conventional Source coordinate system, upward-facing surfaces have a positive Z component.

Conceptually:

```text
normal.z → 1
```

represents a surface facing upward.

A configurable threshold can be used:

```text
normal.z >= floorThreshold
```

## Horizontal Floors

A nearly horizontal face will have:

```text
normal ≈ (0, 0, 1)
```

These are strong floor candidates.

## Sloped Surfaces

The system should not necessarily require perfectly horizontal geometry.

Sloped walkable surfaces may still be valid radar geometry.

Therefore the threshold should allow some deviation from vertical:

```text
normal.z >= threshold
```

rather than requiring:

```text
normal.z == 1
```

## Surface Height

Each valid floor face has an elevation:

```text
Z = face.center.z
```

or an equivalent representative height.

This value is later used to group geometry into different map levels.

## Multiple Floors

Maps may contain:

```text
Ground Floor
Upper Floor
Balcony
Basement
Bridge
Catwalk
```

The radar generator must therefore avoid blindly merging every floor into one layer.

The intended pipeline is:

```text
Floor faces
    ↓
Height analysis
    ↓
Level grouping
    ↓
Per-level geometry
    ↓
Radar representation
```

## Future Classification

Future versions may incorporate additional information:

* player-accessibility estimation
* brush contents
* material properties
* displacement geometry
* func_detail
* visgroups
* entity relationships
* manually defined radar paths

The goal is to progressively improve the distinction between actual playable space and geometry that merely happens to face upward.

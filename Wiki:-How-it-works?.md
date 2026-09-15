# How It Works?

Radar Generation: Source takes a Counter-Strike: Source VMF and processes its map information to create a radar representation.

The general concept is:

```text
              VMF
               │
               ▼
        ┌───────────────┐
        │ VMF Analysis  │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ Map Geometry  │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ Geometry      │
        │ Processing    │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ Level /       │
        │ Surface Data  │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ Radar         │
        │ Generation    │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ Radar Texture │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ Source        │
        │ Material      │
        └───────────────┘
```

## 1. VMF Input

The VMF contains the map's structural information created by Hammer.

The generator uses this information as the starting point for processing.

## 2. Geometry Analysis

The map geometry is analyzed to determine the structures that should contribute to the radar.

The goal is to represent the playable map rather than simply reproduce raw VMF data.

## 3. Vertical Structure

The geometry can contain different elevations.

The generator therefore needs to distinguish different vertical areas so that multi-level maps can be represented correctly.

## 4. Radar Projection

Once usable geometry has been determined, it can be represented from a top-down perspective.

This produces the 2D geometry required for a radar texture.

## 5. Texture Generation

The processed radar geometry is converted into the final radar texture.

## 6. Source Material

The generated radar assets can then be used by Counter-Strike: Source through the appropriate radar material configuration.

# Radar-Generation-Source

**Radar-Generation-Source** is an open-source development project for generating accurate **Counter-Strike: Source radar textures directly from Valve Map Format (`.vmf`) map geometry**.

The project is designed around a simple principle:

> **Use the actual 3D geometry of the Source map to reconstruct a reliable 2D radar representation.**

Unlike approaches that simply draw Hammer brush outlines or disconnected 2D segments, Radar-Generation-Source is intended to understand the underlying three-dimensional brush geometry, reconstruct individual brush faces, identify usable floor surfaces, combine overlapping geometry, and project the resulting map structure into a radar.

## Goals

The project aims to provide:

* Direct `.vmf` parsing
* Reconstruction of Source brush geometry
* 3D vertex reconstruction
* Plane/face reconstruction
* Correct face winding
* Top-facing floor detection
* Multi-level map support
* Polygon-based radar generation
* Geometry union and cleanup
* Bombsite preservation
* Spawn and special-entity recognition
* Source-compatible radar output
* OpenGL-assisted visualization and debugging
* Optional Hammer/visgroup hints for radar-specific geometry

## Development Philosophy

Radar-Generation-Source does not attempt to reproduce Hammer's 2D representation.

Instead, the application works toward reconstructing the actual geometry represented by the VMF.

The intended pipeline is:

```text
VMF
 │
 ▼
VMF Parser
 │
 ▼
Brushes / Brush Sides
 │
 ▼
3D Plane Reconstruction
 │
 ▼
3D Face Reconstruction
 │
 ▼
Floor Surface Detection
 │
 ▼
Multi-Level Geometry
 │
 ▼
2D Projection
 │
 ▼
Polygon Union / Cleanup
 │
 ▼
Radar Geometry
 │
 ▼
Radar Texture + Material
```

## Current Development Stage

The project is currently focused on the **Face3D Reconstruction** stage.

This stage follows raw vertex/plane reconstruction and is responsible for turning the mathematical representation of VMF brush sides into actual ordered polygonal faces.

The reconstructed faces will subsequently be used to determine which surfaces represent playable floors and should contribute to the radar.

## Repository

The source repository is hosted on GitHub:

https://github.com/justine357inv-hub/Radar-Generation-Source

## Status

Radar-Generation-Source is an active development project.

The geometry pipeline is being developed incrementally so that each stage can be validated independently before being used by later stages.


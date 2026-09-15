# Project Overview

## What is Radar-Generation-Source?

Radar-Generation-Source is a Counter-Strike: Source map-analysis and radar-generation tool.

Its primary input is a Valve Map Format (`.vmf`) file produced by Hammer.

The application analyzes the VMF and attempts to reconstruct enough of the map's actual geometry to generate a high-quality top-down radar.

The repository currently describes the project as a tool that parses VMF geometry and generates accurate, multi-level radar textures and Source-compatible radar materials.

## Why VMF Geometry?

A VMF contains significantly more information than a simple 2D map outline.

A Source brush is defined by multiple planes. Those planes intersect to form the actual three-dimensional brush.

For example:

```text
Brush
 ├── Side 0
 ├── Side 1
 ├── Side 2
 ├── Side 3
 ├── Side 4
 └── Side 5
```

Each side contains plane information from which the corresponding polygon can be reconstructed.

The radar generator therefore needs to understand:

```text
Plane
  ↓
Brush Face
  ↓
3D Polygon
  ↓
Floor Surface
  ↓
2D Radar Polygon
```

## Design Objective

The ultimate objective is not merely to render the VMF.

The objective is to create a radar representation that understands the map similarly to how a human recognizes it:

* playable floors
* walls
* rooms
* corridors
* stairs
* platforms
* bombsites
* elevation changes
* multiple floors
* important map structures

## Accuracy Over Simplicity

The project intentionally favors geometric reconstruction over simplistic rendering.

A naïve implementation might:

```text
Read brush
↓
Project vertices
↓
Draw lines
```

This can produce:

* disconnected segments
* overlapping geometry
* internal brush edges
* incorrect floors
* missing surfaces
* blocky paths

The intended implementation instead performs:

```text
VMF
↓
Brush reconstruction
↓
Face reconstruction
↓
Surface classification
↓
Polygon processing
↓
Union
↓
Radar
```

This provides a much stronger foundation for high-quality radar generation.

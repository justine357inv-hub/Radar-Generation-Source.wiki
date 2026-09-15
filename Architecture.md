# Architecture

Radar-Generation-Source is organized as a geometry-processing pipeline.

## High-Level Architecture

```text
                    ┌──────────────────┐
                    │      VMF File    │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │   VMF Parser     │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Brush / Plane    │
                    │ Reconstruction   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │    Face3D        │
                    │ Reconstruction   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Surface          │
                    │ Classification   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Multi-Level      │
                    │ Grouping         │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ 2D Projection    │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Polygon Union    │
                    │ & Cleanup        │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Radar Geometry   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Radar Texture /  │
                    │ Material Output  │
                    └──────────────────┘
```

## Rendering Layer

The OpenGL renderer is primarily a development and visualization component.

It allows reconstructed geometry to be inspected before final radar generation.

This is particularly useful for debugging:

* vertices
* faces
* normals
* floor detection
* levels
* polygon boundaries
* entity geometry

## Separation of Responsibilities

The project should maintain a distinction between:

### Parser

Understands VMF syntax.

### Geometry Engine

Understands 3D geometry.

### Classifier

Determines what reconstructed geometry represents.

### Projection Engine

Converts 3D geometry into radar-space geometry.

### Radar Renderer

Produces the final radar image/material.

Keeping these systems separate makes it possible to debug each stage independently.

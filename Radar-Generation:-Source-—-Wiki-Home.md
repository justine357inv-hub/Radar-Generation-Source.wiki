# Radar Generation: Source

**Radar Generation: Source** is a Counter-Strike: Source mapping tool designed to generate radar textures from Valve Map Format (`.vmf`) map geometry.

The project focuses on analyzing the geometry contained within a CS:S VMF and producing accurate radar representations, including support for maps with multiple vertical levels.

## Overview

Counter-Strike: Source maps contain their geometry in Valve Map Format files created by Hammer.

Radar Generation: Source uses this map data as the foundation for radar generation rather than requiring the mapper to manually create the radar image.

The project is intended to transform:

```text
Counter-Strike: Source VMF
        ↓
Map Geometry
        ↓
Geometry Analysis
        ↓
Radar Generation
        ↓
Radar Texture
        ↓
Source Radar Material
```

## Main Goals

The project is focused on:

* Parsing Counter-Strike: Source VMF geometry
* Analyzing map structure
* Generating accurate radar representations
* Supporting multiple map elevations
* Producing radar textures
* Producing Source-compatible radar materials
* Reducing the amount of manual radar work required by mappers

## Counter-Strike: Source

The project is specifically intended for **Counter-Strike: Source** mapping workflows.

It is designed around the geometry and radar requirements of the Source engine rather than being a generic image-generation tool.

## Multi-Level Maps

One of the important goals of Radar Generation: Source is handling maps containing multiple levels of playable geometry.

Examples include:

* Upper floors
* Lower floors
* Underground areas
* Bridges
* Catwalks
* Platforms
* Multi-story interiors

The radar-generation process therefore needs to account for vertical map structure instead of treating the entire VMF as a single flat surface.

## Intended Workflow

A typical workflow is:

1. Create or open a Counter-Strike: Source map in Hammer.
2. Compile or prepare the VMF.
3. Provide the VMF to Radar Generation: Source.
4. Analyze the map geometry.
5. Generate the radar representation.
6. Generate the required radar texture/material files.
7. Place the generated files into the appropriate Counter-Strike: Source materials directory.
8. Test the radar in-game.
9. Make corrections to the map or radar generation process when necessary.

## Project Status

Radar Generation: Source is an active development project.

The GitHub repository contains the source code and project documentation, while the GameBanana page serves as the public modding-tool distribution/reference page.

## Links

**GitHub Repository:**
https://github.com/justine357inv-hub/Radar-Generation-Source

**GameBanana:**
https://gamebanana.com/tools/24122

# Features

Radar Generation: Source is designed specifically around the requirements of generating Counter-Strike: Source map radars.

## VMF-Based Generation

The tool uses Valve Map Format (`.vmf`) data as its source.

This allows the radar-generation process to work from the actual map geometry rather than relying entirely on manually created images.

## Geometry-Based Radar

Map geometry is used as the foundation for the generated radar.

This allows the tool to work toward representing:

* Rooms
* Corridors
* Buildings
* Open areas
* Walls
* Structures
* Vertical map sections

## Multi-Level Radar

The project is designed to support maps containing multiple vertical areas.

This is particularly useful for maps where a simple single-plane radar would not accurately represent the playable environment.

## Radar Textures

The project generates radar textures intended for use by Counter-Strike: Source.

The generated texture represents the analyzed map geometry in a top-down radar format.

## Source-Compatible Materials

In addition to radar textures, the project is intended to generate the corresponding Source-compatible radar material information required for the radar to function correctly in-game.

## Mapping-Oriented Workflow

The project is designed as a tool for Counter-Strike: Source mappers rather than as a general-purpose 3D renderer.

Its purpose is to reduce manual radar-generation work and make the resulting radar more closely reflect the actual map.

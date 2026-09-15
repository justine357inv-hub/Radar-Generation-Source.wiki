# Troubleshooting

## Radar Does Not Match the Map

If the generated radar does not correctly represent the map, first verify the source VMF.

Check for:

* Missing geometry
* Unwanted geometry
* Incorrect map elevations
* Areas that should not appear on the radar
* Geometry that was not correctly interpreted

## Multi-Level Areas Are Incorrect

Maps containing multiple floors can be more difficult to represent than simple single-level maps.

Check whether the affected areas have significant differences in elevation and whether the geometry is being interpreted as separate levels.

## Radar Appears Empty

If the resulting radar contains little or no useful geometry:

1. Verify that the VMF contains the expected map geometry.
2. Verify that the correct VMF was selected.
3. Check the generated output.
4. Check the Counter-Strike: Source radar/material paths.
5. Test the generated assets on the intended map.

## Radar Texture Is Generated but Does Not Appear In-Game

Check:

* Material paths
* Texture names
* VMT configuration
* VTF placement
* Map radar configuration
* Counter-Strike: Source material search paths

Make sure the generated files are installed in the correct location.

## Reporting a Bug

When reporting a problem, include:

* Counter-Strike: Source version
* Map name
* VMF information
* Radar Generation: Source version/commit
* Description of the problem
* Expected result
* Actual result
* Screenshots when useful

Providing the problematic VMF or a minimal reproducible map can make geometry-related issues much easier to investigate.

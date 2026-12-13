<h1 align="center">Fontforge - Open-Source Font Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3fb950?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Fontforge - font editor, type design software, outline editor, font scripting</i></p>

<p align="center"><img src="./assets/cover.png" alt="Fontforge on Windows, reference page banner" width="100%"></p>

<h2 align="center">Grab the Installer</h2>

<p align="center">
  <a href="https://amvolkov2005.github.io/fontforge/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fontforge

FontForge is an open-source font editor maintained by the FontForge project. It creates and modifies glyph outlines, builds OpenType and TrueType fonts, and supports scripting for batch workflows. Official Windows builds are available.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.5 GHz | Quad-core 2.5 GHz |
| RAM | 2 GB | 8 GB |
| GPU | Any (no acceleration needed) | DirectX 11 capable |
| Storage | 300 MB free | 1 GB free (working files) |
| Fonts | Valid Python 3 for scripting | Python 3.10 or later |

## Recipes

### Recipe 1: Create a new glyph from scratch

Draw a single character and add it to a working font file.

1. Open FontForge and choose File > New, then double-click an empty cell in the font view.
2. Select the Draw Freehand tool and sketch the outline, or pick the Pen tool for straight segments and curves.
3. Use Element > Add Extrema, then choose Metrics > Center in Width.
4. Close the glyph window and press File > Save to write the .sfd file.

**Gotcha:** Glyphs left with open contours will fail validation on export, so check Element > Find Problems before saving.

### Recipe 2: Import outlines from an SVG file

Bring vector artwork into a glyph without redrawing it by hand.

1. In the glyph window, choose File > Import and select your .svg file.
2. Confirm the SVG import dialog settings for coordinate scaling.
3. Drag the imported path into position with the Pointer tool, then run Element > Correct Direction.
4. Use Element > Add Extrema to clean up the outline, then save.
​
**Gotcha:** SVGs with clipped groups or embedded raster images will import blank, so flatten and convert strokes to paths first.

### Recipe 3: Generate a TrueType font from the font view
​
Export your finished design as a usable .ttf file.

1. Fill in File > Font Info, setting family name, style, and the em size on the General tab.
2. Verify each glyph passes Element > Validate in the font view.
3. Choose File > Generate Fonts and select TrueType in the format list.
4. Pick an output filename, tick the validation checkbox, and press Generate.

**Gotcha:** Missing glyphs referenced in the encoding will throw an error at generation, so resolve them before exporting.

### Recipe 4: Batch-rename glyphs with a Python script

Reorganize your glyph naming to match a naming convention.

1. Open Tools > Execute Script and switch the language selector to Python.
2. Enter a loop over font.glyphs that rewrites each glyph name from its unicode value.
3. Run the script, then inspect the font view for renamed cells.
4. Save the .sfd before continuing so you can revert if needed.

**Gotcha:** Renaming a glyph breaks any kerning or references tied to the old name, so re-run lookups after renaming.

### Recipe 5: Adjust kerning pairs in the metrics view

Fix spacing between problem character pairs.

1. Open Window > New Metrics Window and load a sample string into the text field.
2. Click a character pair and drag the vertical divisor line to change the advance.
3. Use the kern value box to apply a specific offset, then press the checkmark button to commit.
4. Repeat for the remaining pairs and save.

**Gotcha:** Changes in the metrics window apply to the glyph currently selected, so confirm the active glyph before editing values.

### Recipe 6: Convert an existing font between formats

Turn a legacy PostScript or OpenType file into an editable project.

1. Choose File > Open and select the .otf or .pfb file.
2. Accept the font naming and encoding prompts from the import dialog.
3. Run Element > Find Problems to catch outline errors introduced by conversion.
4. Choose File > Save As and write the file out as .sfd for future editing.

**Gotcha:** Converting a font whose em size differs from the default can distort metrics, so set the correct em size in Font Info first.

## FAQ

### How do I validate all glyphs at once before exporting?

Use Element > Validate in the font view to check every glyph, or select all and run Element > Find Problems, then fix the flagged outlines before you generate.

### Can FontForge run Python scripts from the command line?

Yes, run fontforge with the -script flag and pass a .py file to execute batch operations such as renaming glyphs or generating fonts without opening the GUI.

### Why does my exported font show wrong spacing in Windows?

Likely an incorrect em size or unset metrics in Font Info. Set the correct units per em and re-center glyphs before generating the font again.

### How do I add ligature or alternate glyph substitutions?

Open Element > Font Info, go to the Lookups tab, and create a GSUB lookup with the substitution type you need, then assign the relevant glyphs.

## Notes

FontForge is an open-source project distributed under the GNU GPL. Windows builds are provided by the FontForge project. Python is a separate project under its own license. All trademarks belong to their respective owners.

<!-- m:43d76b447c -->


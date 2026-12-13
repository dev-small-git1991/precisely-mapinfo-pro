<h1 align="center">Precisely Mapinfo Pro - Desktop GIS Mapping Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2563eb?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Precisely Mapinfo Pro - desktop GIS, spatial analysis, thematic mapping, map publishing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Precisely Mapinfo Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">One-Click Setup</h2>

<p align="center">
  <a href="https://dev-small-git1991.github.io/precisely-mapinfo-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Precisely Mapinfo Pro

Precisely Mapinfo Pro is a Windows desktop geographic information system from Precisely (formerly Pitney Bowes) for editing, analyzing, and visualizing spatial data. It works with TAB, native MapInfo tables, plus common GIS and CAD formats, and supports thematic mapping, SQL queries, and map layout output.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | 2.0 GHz dual-core x64 | 3.0 GHz quad-core x64 or better |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 compatible, 256 MB VRAM | Dedicated GPU, 2 GB VRAM, WDDM 2.0 |
| Storage | 10 GB free on SSD | 25 GB free on NVMe SSD |
| Data access | Local drive or mapped network share | Direct file access to spatial data server |

## Recipes

### Recipe 1: Open a TAB file and register its projection

Load an existing MapInfo table and confirm its coordinate system before editing.

1. Choose File > Open, set Files of type to MapInfo TAB, and select your .tab file.
2. In the Open dialog, pick Table or Mapper view from the Preferred View list.
3. Choose Table > Maintenance > Table Info and read the Projection field.
4. If it reads Non-Earth or blank, choose Map > Options > Map Window and set the projection manually.

**Gotcha:** A table saved as Non-Earth has no coordinate system, so reprojection and distance tools return nonsense until you assign the correct projection.
​
### Recipe 2: Join an Excel spreadsheet to a boundary layer

Attach attribute data from a spreadsheet to polygons for later thematic mapping.

1. Open the boundary TAB as a Map window.
2. Choose Query > SQL Select and add a join condition on a shared key column.
3. In the SQL Select dialog, pick Table A, Table B, and the correct join type (inner, left).
4. Tick Browse results and click OK to inspect the joined rows.

**Gotcha:** Excel files must be opened as a MapInfo table first (File > Open, Files of type Excel), and the key column must have matched data types on both sides or the join silently drops rows.

### Recipe 3: Build a thematic map by region

Color-code regions by a numeric column to reveal a pattern on the map.

1. Open the polygon table in a Map window.
2. Choose Map > Create Thematic Map, then Ranges or Graduated style.
3. Select your table and value field, set the number of ranges, and pick a color palette.
4. Click OK, then use Map > Legend to place the legend on the layout.

**Gotcha:** Ranges recalculate against the current query subset, so a filtered table produces a different color ramp than the full dataset.

### Recipe 4: Run a buffer and select points inside it

Find all point features within a set distance of a road or facility.

1. Open both the point table and the source line or point layer in one Map window.
2. Choose Objects > Buffer, pick the source object, and enter a radius in map units.
3. Select the buffer region, then choose Query > Select to pick points Object within the region.
4. Save the selection with Query > Save Selection to a new table.

**Gotcha:** Buffer distance uses the map window projection units, so confirm you are in a projected coordinate system, not lat-long, before entering a distance.

### Recipe 5: Geocode addresses from a table

Plot customer or asset addresses as points using the MapInfo geocoder.

1. Open the table with address columns, then choose Table > Geocode.
2. In the Geocode dialog map each field (Address, Zip, City) to its locator field.
3. Choose your geocoding server or Locator setting and click Geocode.
4. Review the Geocode Results, then browse the new point table.

**Gotcha:** Failed matches stay unmatched unless you lower the Minimum Match Score, but lowering it too far produces wrong placements, so review rejects row by row.

### Recipe 6: Export a map to PDF for a layout

Produce a print-ready PDF with legend, title, and scale bar.

1. Open the Map window and set the correct view and zoom level.
2. Choose Window > Layout to build the layout frame, then drag in legend and scale bar.
3. Add a title with the text tool and check the print scale shown in the layout.
4. Choose File > Save Window As, set Save as type to PDF, and click Save.

**Gotcha:** Raster layers and transparency may render differently in PDF than on screen, so check the exported file before sending it out.

## FAQ

### Which table formats can Mapinfo Pro edit directly?

Native TAB tables are fully editable, and many other formats (SHP, DXF, GeoJSON, Excel) can be opened directly or converted to TAB. Read-only opens appear for some imported formats, so convert to TAB before editing.

### How do I reproject a table to a different coordinate system?

Use Table > Maintenance > Table Info or the Reproject tool under Map, selecting the target coordinate system from the projection picker. Save a copy if you want to keep the original projection.

### Can I automate Mapinfo Pro with scripts?

Yes. MapBasic scripts and the built-in MapBasic window let you automate table operations, map creation, and exports, and scripts can be run from the menu or command line.
​
### Why does my exported PDF show text shifted from the layout preview?

Font substitution in the PDF writer often causes shifted labels. Embed fonts or switch to widely available fonts in the layout before export, then re-check the file.

## Notes

Precisely Mapinfo Pro is a commercial product of Precisely. MapInfo, MapBasic, and TAB are associated trademarks. Refer to Precisely documentation and licensing terms for current capabilities, supported file formats, and update details.

<!-- m:717f3c1363 -->


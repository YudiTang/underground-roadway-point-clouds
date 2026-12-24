# Point cloud sections of two underground mine roadways

Data for the paper "Site-transferable discontinuity identification of surrounding rock mass in underground excavations via label-efficient rendered-view learning".

| File | Case in the paper | Length | Points | Rock | Excavation | Scanner |
|---|---|---|---|---|---|---|
| `CaseA_section_10m.laz` | Case A (section of tile 1) | 10 m | 3,829,155 | Gneiss | Drill and blast | SHARE SLAM S100, handheld |
| `CaseC_section_10m.laz` | Case C | 10 m | 5,686,948 | Andesite | Drill and blast | SHARE SLAM S100, handheld |

- Format: LAZ (LAS 1.2, point format 0), readable in CloudCompare, PDAL and laspy.
- Units: metres. Z is up.
- Coordinates are local: each section was shifted to its own origin.
- Only X, Y and Z are provided. Colour, intensity and time were removed.
- The points were not thinned.

Case B in the paper is the public dataset of Deng et al. (2026) and is not included here.

## License

The data are released under the [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/) (CC BY-NC 4.0). They may be used, shared and adapted for non-commercial purposes with attribution. Please cite the paper above.

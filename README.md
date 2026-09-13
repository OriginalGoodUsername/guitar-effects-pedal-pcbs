# Guitar Effects Pedal PCBs

KiCad files from three through-hole guitar pedal builds: Boss DS-1, Big Muff Pi, and EHX LPB-1. The build work covered layout, soldering, and debugging, with attention to gain stages, clipping, and biasing.

## Files available

| Pedal | Included | Missing from this local copy |
| --- | --- | --- |
| [Boss DS-1](boss-ds1/) | KiCad schematic and project | Finished PCB layout and Gerbers; the local board file was empty |
| [Big Muff Pi](big-muff-pi/) | KiCad schematic, routed PCB, project, legacy symbol cache, Gerbers and drills | Build photos and recorded electrical checks |
| [EHX LPB-1](ehx-lpb-1/) | KiCad schematic, routed PCB, project, Gerbers and drills | Build photos and recorded electrical checks |

Open the `.kicad_pro` file for each pedal in KiCad. The LPB files retain their original `test` filename so the project, schematic, and board still share a basename. Local preferences, lock files, duplicate ZIP exports, and unrelated Java source are omitted.

## Build and design provenance

These builds use established pedal circuits; the original circuit designs are not mine. My project notes record three assembled, working pedals. The files here are the versions available on this computer and are not a complete manufacturing record for all three builds.

The Big Muff schematic matches the `Distortion/bigmuff/Distortion-01-BMP.kicad_sch` file from [bubbajfett/kicad-guitar-pedals](https://github.com/bubbajfett/kicad-guitar-pedals) byte for byte. That source is credited here and its CC0 license is retained in `big-muff-pi/LICENSE`. The local board differs from the downloaded board; this repository does not imply the entire design originated here.

The local DS-1 and LPB files do not identify a specific external schematic source. A separate downloaded DS-1 project was not used to fill the missing board. Boss and Electro-Harmonix product names identify the circuits being studied.

## Validation and next additions

The local file inventory was checked: the included Big Muff and LPB boards contain footprints and routed segments. No fresh DRC/ERC or manufacturing validation was run for this release. Existing Gerbers are included as found; their correspondence to the latest board revision has not been rechecked.

Add the finished DS-1 layout and Gerbers, photographs of all three assembled pedals, and any measurements or audio demonstrations under `media/`.

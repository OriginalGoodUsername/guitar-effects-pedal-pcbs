# Guitar Effects Pedal PCBs

Three through-hole guitar pedals based on established circuits: Boss DS-1, Big Muff Pi and EHX LPB-1. I laid out the PCBs in KiCad, soldered the builds and debugged them with attention to gain staging, clipping and biasing. All three pedals worked after assembly and debugging.

**Project by Vraj Patel · September to November 2025** · Write-up and in-browser amp demo: [originalgoodusername.github.io/projects/pedal-pcbs/](https://originalgoodusername.github.io/projects/pedal-pcbs/)

| Bare boards | Populated boards |
| --- | --- |
| ![Three bare pedal PCBs on a cutting mat](media/1000010249.jpg) | ![Populated pedal boards with wired potentiometers](media/1000010250.jpg) |

## Revision

DS-1 rev B: D4 reverse-polarity diode corrected (was reversed in rev A; boards built from rev A must fit D4 with the cathode band toward +9V).

The rev B schematic and PCB place D4's cathode on +9 V and its anode on ground. The DS-1 fabrication files in this repository include that correction.

## Features

- Three complete KiCad projects: schematic, routed PCB and project file for each pedal.
- Gerber and drill files ready for fabrication for all three boards.
- KiCad 3D views of each layout.
- Three assembled, working pedals.

## Hardware

| Pedal | Key parts in the schematic |
|---|---|
| EHX LPB-1 | One 2N5088 gain stage; 430 kΩ / 43 kΩ base bias, 10 kΩ collector, 390 Ω emitter; two 100 nF coupling capacitors; A100K level pot |
| Big Muff Pi | Four 2N5088 transistors; four 1N4148 clipping diodes; three 100 kΩ pots |
| Boss DS-1 | TL072 dual op-amp; three 2N3904 transistors; 1N4148 clipping diodes; 1N4004; DPDT switch; barrel power jack |

## Architecture

Each pedal is one board with its jacks and pots wired off-board:

- **LPB-1:** a single-transistor clean boost.
- **Big Muff Pi:** cascaded transistor gain stages with diode clipping and a tone stage. <!-- I-22 -->
- **DS-1:** an op-amp and transistor distortion with diode clipping and tone control. <!-- I-22 -->

## Files and build

Open each `.kicad_pro` file in KiCad. Its matching schematic and PCB layout are in the same folder; the fabrication folders contain Gerber and drill files.

| Pedal | KiCad project | Fabrication files |
| --- | --- | --- |
| Boss DS-1 | [Boss DS-1.kicad_pro](boss-ds1/Boss%20DS-1.kicad_pro) | [gerber](boss-ds1/gerber/) |
| Big Muff Pi | [Distortion-01-BMP.kicad_pro](big-muff-pi/Distortion-01-BMP.kicad_pro) | [gerbers](big-muff-pi/gerbers/) |
| EHX LPB-1 | [LPB.kicad_pro](ehx-lpb-1/LPB.kicad_pro) | [gerbers](ehx-lpb-1/gerbers/) |

To fabricate a board, send the files in its Gerber folder (copper, mask, silkscreen, edge cuts plus drill files) to a PCB maker. No DRC or ERC report is included in this repository, so run both in KiCad before ordering.

KiCad 3D views of the layouts:

| Boss DS-1 | Big Muff Pi | EHX LPB-1 |
| --- | --- | --- |
| ![Boss DS-1 KiCad 3D view](media/BossDS1_3DView.png) | ![Big Muff Pi KiCad 3D view](media/BMP_3DView.png) | ![EHX LPB-1 KiCad 3D view](media/LBP_3DView.png) |

## Status

All three pedals are built and working. Recorded electrical measurements and audio demos are not in the repository yet.

## Design provenance and credits

These builds use established pedal circuits; the original circuit designs are not mine. My work is the PCB layouts, the physical builds and the debugging.

- **Big Muff Pi:** the schematic comes from `Distortion/bigmuff/Distortion-01-BMP.kicad_sch` in [bubbajfett/kicad-guitar-pedals](https://github.com/bubbajfett/kicad-guitar-pedals). That source is credited here and its CC0 licence is retained in [big-muff-pi/LICENSE](big-muff-pi/LICENSE). My board differs from the board in that repository; this repository does not imply the entire design originated here.
- **Boss DS-1 and EHX LPB-1:** these files do not identify a specific external schematic source. Boss and Electro-Harmonix product names identify the circuits being studied.

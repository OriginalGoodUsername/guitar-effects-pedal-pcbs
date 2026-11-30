# Guitar Effects Pedal PCBs

I laid out, soldered and debugged three through-hole guitar pedals based on established circuits: Boss DS-1, Big Muff Pi and EHX LPB-1. My work covered the KiCad PCB layouts and physical builds, with attention to gain staging, clipping and biasing. All three pedals worked after assembly and debugging.

| Bare boards | Populated boards |
| --- | --- |
| ![Three bare pedal PCBs on a cutting mat](media/1000010249.jpg) | ![Populated pedal boards with wired potentiometers](media/1000010250.jpg) |

Open each `.kicad_pro` file in KiCad. Its matching schematic and PCB layout are in the same folder; the fabrication folders contain Gerber and drill files.

| Pedal | KiCad project | Fabrication files |
| --- | --- | --- |
| Boss DS-1 | [Boss DS-1.kicad_pro](boss-ds1/Boss%20DS-1.kicad_pro) | [gerber](boss-ds1/gerber/) |
| Big Muff Pi | [Distortion-01-BMP.kicad_pro](big-muff-pi/Distortion-01-BMP.kicad_pro) | [gerbers](big-muff-pi/gerbers/) |
| EHX LPB-1 | [LPB.kicad_pro](ehx-lpb-1/LPB.kicad_pro) | [gerbers](ehx-lpb-1/gerbers/) |

KiCad 3D views of the layouts:

| Boss DS-1 | Big Muff Pi | EHX LPB-1 |
| --- | --- | --- |
| ![Boss DS-1 KiCad 3D view](media/BossDS1_3DView.png) | ![Big Muff Pi KiCad 3D view](media/BMP_3DView.png) | ![EHX LPB-1 KiCad 3D view](media/LBP_3DView.png) |

## Revision

DS-1 rev B: D4 reverse-polarity diode corrected (was reversed in rev A; boards built from rev A must fit D4 with the cathode band toward +9V).

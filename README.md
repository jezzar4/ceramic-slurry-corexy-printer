# Ceramic Slurry 3D Printer

B.Tech project, Agricultural and Food Engineering, IIT Kharagpur.
Guide: Prof. Gourav Bhowmick. Co-guidance: Prof. Siddharth Tamang (Mechanical Engineering).

## What this is

A design for a low-cost Core-XY 3D printer that prints ceramic slurry (clay). The cartridge is fixed to the top of the frame and feeds the nozzle through a tube, so only a small screw extruder moves with the print head.

## Status

This repository holds a design, not a finished machine.

- Done: frame and motion system designed in CAD, Z axis designed, costed bill of materials, firmware and slicer settings specified.
- CAD: 7 custom parts, 5 complete, 2 in progress (the screw extruder and its mount).
- Not built or tested: the cartridge, the plunger drive and the screw extruder. Their figures are calculations and assumptions, not measurements.

## Design summary

- Frame: 2020 aluminium T-slot, 450 x 450 x 700 mm.
- Motion: Core-XY with fixed top gantry and motors. The bed moves only in Z. Bed size 300 x 300 mm, Z travel 400 mm.
- Resolution: 0.0125 mm per microstep in X and Y (80 steps/mm), 0.0025 mm in Z (400 steps/mm).
- Feed: bought 2 L cartridge pushed by a NEMA17 belt and lead-screw plunger, connected by a PU tube to a screw extruder at the nozzle.
- Plunger: single-start T8 screw, 2 mm lead, about 1030 N, which is 0.16 to 0.27 MPa over 70 to 90 mm bores. Push is kept to about half the screw buckling limit.
- Screw extruder: M8 screw in a 1/4 inch BSP brass tee, about 31 mm3 per revolution, about 243 rpm for a 2 mm nozzle at 20 mm/s (50 percent efficiency assumed).
- Clay: Clay Station Natural Terracotta powder, water to clay ratio 0.65 by mass to start (range 0.57 to 0.69).
- Electronics: BTT Octopus Pro with TMC2209 drivers, 24 V supply of 200 to 300 W (about 81 W peak estimated).
- Firmware and slicer: Marlin 2.1.x and UltiMaker Cura with a clay profile.
- Cost: Rs 38,383 for the main parts list, plus about Rs 2,000 for clay. The cartridge, plunger drive and extruder parts are not yet priced.

## Assumptions

These values are assumed and need checking on a real machine: extruder efficiency (0.5), motor coil resistance, wall shear stress of the clay in the tube, and extruder E-steps (about 248 steps/mm to start, to be corrected by weighing extruded clay).

## Repository contents

- report: final project report (PDF)
- presentation: final presentation (PDF)
- cad: SolidWorks files and STEP exports
- bom: bill of materials
- firmware: Marlin configuration (if included)
- docs: Cura clay profile and operating steps

## Credits and sources

- The carriages, idler mounts and motor mounts are adapted from open designs (HyperCube Evolution and fusebox3) and fitted to this frame, its rails and its two belt heights. Check the original licences before reusing them.
- The Z bearing mount, the screw extruder and the extruder mounting plate are my own design.
- The screw extruder is adapted from the Stone Flower extruder prototype.
- Learning references: the FabLab Barcelona pasta-print project (github.com/fablabbcn/pasta-print-3d) and corexy.com/theory.html, plus two video series on 3D printing and ceramic printing listed in the report.

## Licence

Add a licence here once you choose one.

## Author

Rajvardhan Padghan

# terraPen A2, native SolidCraft model

The whole machine modelled in [SolidCraft](https://github.com/tangency-labs/solidcraft), an open source CAD program. No Fusion file is needed.

- `TP-100 terraPen A2 assembly.sc`: the assembly. It links to `parts/` and `bought/`, so keep the folders together.
- `parts/`: 35 terraPen parts. Each holds its sketches, features and drawing.
- `bought/`: bought parts, screws, belts, energy chain, electronics and leads, rebuilt from the sizes in `terraPenA2.step` or from standard sizes.
- `tools/`: printed assembly aids, each with an STL:
  - TP-161 Pulley alignment gauge: sets the pulley heights
  - TP-162 Rail alignment jig: centres an MGN9 rail on a 2020 extrusion
  - TP-163 Outside corner jig and TP-164 Inside corner jig: hold a corner square while its cube screws are tightened. Rebuilt from Ed's STLs. The rib ends of TP-163 are cut at 45 degrees so it slides off afterwards
  - TP-165 Leg jig: lines a leg up with its corner cube. Rebuilt from Ed's STL

  TP-161, TP-162 and the new version of TP-163 have not been printed yet.
- `drawings/`: PDFs. A3 for parts, A1 for the assembly.
- `step/`: the same parts as STEP, for any other CAD program.

Made with SolidCraft 0.77.0.

## Moving the axes

The assembly has three sliding joints, limited to the travel the parts allow:

| Joint | From the modelled position | Total |
|---|---|---|
| Y axis (gantry) | -174 to +281 mm | 455 mm |
| X axis (carriage) | -96 to +510 mm | 606 mm |
| Z axis (pen holder) | -11.9 to +7.3 mm | 19 mm |

This is how far the printed parts can slide before they touch, not the plotting area. Drive a joint to move one axis, or play the motion study "Travel and circle".

The belts and energy chains follow. SolidCraft moves rigid parts, so each belt run and chain run is made of short overlapping pieces that spread out and close up, like a telescope. The joints called "X axis follower" and "Y axis follower" do this. Leave them alone and drive the three axis joints. The pulleys and idlers don't turn, and the pen lift spring doesn't stretch.

The overlapping pieces are left out of the parts list. BP-79 (belt) and BP-60 (energy chain) stand in for them, with a length to buy.

## How closely each part matches

Each part was compared with the file it was rebuilt from. "Difference" is the volume of material that does not line up, as a share of the part.

| Number | Part | Rebuilt from | Difference |
|---|---|---|---|
| TP-101 | X motor bottom | `X_Motor_Bottom.stl` | 0.13% |
| TP-102 | X motor top | `X_Motor_Top.stl` | 0.07% |
| TP-103 | Y motor bottom | `Y_Motor_Bottom.stl` | 0.26% |
| TP-104 | Y motor top | `Y_Motor_Top.stl` | 0.5% |
| TP-105 | X idler bottom | `X_Idler_Bottom_clamped.stl` | 0.17% |
| TP-106 | X idler top | `X_Idler_Top_clamped.stl` | 0.18% |
| TP-107 | Y idler bottom | `Y_Idler_Bottom_clamped.stl` | 0.34% |
| TP-108 | Y idler top | `Y_Idler_Top._clamped.stl` | 0.17% |
| TP-111 | Gantry left bottom | `Xx_Carraiage_Bottom.stl` | 0.13% |
| TP-112 | Gantry left top | `Xx_Carriage_Top.stl` | 0.2% |
| TP-113 | Gantry right bottom | `Xy_Carriage_Bottom.stl` | 0.26% |
| TP-114 | Gantry right top | `Xy_Carriage_Top.stl` | 0.15% |
| TP-115 | Chain support | `terraPenA2.step` | 0.23% |
| TP-116 | Y endstop mount | `Y_Endstop_Mount.stl` | 0.86% |
| TP-117 | Y endstop arm | `terraPenA2.step` | 0.0% |
| TP-121 | Tool carriage | `stepper_tool_carriage.stl` | 0.35% |
| TP-122 | Z lift plate | `terraPenA2.step` | 0.11% |
| TP-123 | Pen holder | `stepper_pen_mount.stl` | 0.39% |
| TP-124 | Pen holder belt clamp | `terraPenA2.step` | 0.71% |
| TP-125 | Z belt pulley | `terraPenA2.step` | 0.03% |
| TP-126 | Pen latch | `Servo_Pen_Clip_Latch.stl` | 0.96% |
| TP-127 | Pen latch link | `Pen_Clip_Link.stl` | 0.26% |
| TP-128 | Bung 11 mm | `TPU Bungs/11mm Tapered Bung.stl` | 0.05% |
| TP-129 | Bung 12 mm aperture | `TPU Bungs/12mm Aperture Bung.stl` | 0.2% |
| TP-130 | Pen holder front | `Servo_Pen_Holder_Front.stl` | 1.61% |
| TP-131 | Belt clamp plate | `Belt_Clamp_Plate.stl` | 0.02% |
| TP-132 | Belt clamp teeth | `Belt_Clamp_Teeth.stl` | 0.05% |
| TP-133 | Tensioner housing | `Tensioner_Housing.stl` | 1.76% |
| TP-134 | Tensioner bit | `2xTensioner_bit.stl` | 0.13% |
| TP-141 | Electronics enclosure | `terraPenA2.step` | 0.26% |
| TP-142 | Electronics cover | `terraPenA2.step` | 0.0% |
| TP-143 | Power box | `terraPenA2.step` | 0.02% |
| TP-144 | Power box back | `terraPenA2.step` | 0.14% |
| TP-145 | Cable cap | `Cable Cap for Extrusion.stl` | 0.0% |
| TP-151 | Bed | `terraPenA2.step`, widened to 783 mm to match `tP_Bed_Profile_Revised.dxf` | - |

## Simplified or missing

- The three-lobed screw holes are plain 2.5 mm round holes. Test one before printing a full set.
- The 0.3 mm edge chamfers are left out.
- The controller, Z add-on, drivers, endstops, power switch, power socket, energy chain, spring, bungs, caps and inserts are simple outlines. Threads are plain holes. Check them against real ones.
- The belts have no teeth.
- Leads show where each cable runs, not its exact length. Plugs, cable ties and the cut-outs in the trunking are left out, so leads pass through the trunking walls.
- The trunking layout is worked out from the build guide.
- Belt clamp and tensioner positions are worked out from the parts, not from the original CAD. The two tensioner screws are drawn as M3 x 12. Check the length against a real one.
- The standoffs are drawn at 18 and 16 mm, as in the bill of materials. In this model they stop about 8 mm short of the tray cover. Check against a real machine.
- At the left end of the X travel the X chain is all curl, with no straight length left at the carriage. The real one just makes it round too.
- The X beam-break tab is not modelled.
- The four rail screws per rail and three of the four chain supports are spaced evenly. The original CAD doesn't fix those positions.
- The energy chain nut is near the back right leg, 520 mm from the front of its extrusion. That distance is an estimate.
- The tool carriage has no holes for its energy chain end. The assembly shows the screws where the holes need to go.
- The pen holder front and latch use the `Servo_` print files, because those put all three screw heads on top. `Pen_Holder_Front.stl` and `Pen_Clip_Latch.stl` are the mirrored versions.
- The rubber foot has a shallower recess than the original CAD, so that an M3 x 16 screw reaches the nut.
- The Y rails use the standard 20 mm hole spacing. The original CAD had 27 mm.
- The legs are 50 mm, as built. `terraPenA2.step` still shows 55 mm.
- The spare 12 mm bung sits in front of the machine.
- NEMA17 bodies are assumed to be 40 mm long.
- The Y rails sit 1 mm into the extrusion, as they did in the original CAD.

## Before making parts from the drawings

The drawings were generated from the model and have not been checked by hand. Tolerances shown are the SolidCraft template defaults. Material is blank except for the TPU bungs.

## Licence

Copyright Edward Ward 2026.

This folder describes Open Hardware and is licensed under the CERN-OHL-S v2. You may redistribute and modify it and make products using it under the terms of the CERN-OHL-S v2 (see `LICENSE.txt`, or https://ohwr.org/cern_ohl_s_v2.txt).

It is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.

Source location: https://github.com/theworkisthework/terraPen-mechanical-design-files/tree/main/solidcraft

As per CERN-OHL-S v2 section 4, should you produce hardware based on this source, you must where practicable maintain the source location visible on the product or its documentation.

The licence covers this `solidcraft` folder only, not the rest of the repository. It does not cover TP-129 Bung 12 mm aperture, which was rebuilt from a design by Mark Benson.

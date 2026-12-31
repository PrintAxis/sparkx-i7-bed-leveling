# Creality SparkX i7: manual bed leveling

[Version française](README.fr.md) · [Web version](https://printaxis.github.io/sparkx-i7-bed-leveling/) · [Check my mesh](https://printaxis.github.io/sparkx-i7-bed-leveling/#calc) · [Watch the video (30 s)](docs/video/bed-leveling-en.mp4)

[![Watch the video (30 s)](docs/img/cover-en.jpg)](docs/video/bed-leveling-en.mp4)

The SparkX i7 has 4 screws on the sides of the bed, with springs. They hold each corner of the bed at its height, and you can change it by hand. I couldn’t find any official Creality documentation about it, so here’s a guide.

## Is this for you?

- The first layer sticks on one side and not the other
- Prints always lift in the same corner
- Your bed mesh in Fluidd shows more than 0.4 mm between the highest and lowest point

Auto-leveling makes up for some of it in software, but it doesn’t straighten the bed. The flatter the bed is to start with, the less it has to correct.

## A real result

My own SparkX i7, measured in Fluidd before and after adjusting the screws, with paper first and then a 0.10 mm gauge. The gap between the highest and lowest point is almost three times smaller. The front left corner is still a little low: another round would help.

| Before: 1.15 mm | After: 0.42 mm |
|---|---|
| ![Fluidd bed mesh](docs/img/real-before.jpg) | ![Fluidd bed mesh](docs/img/real-after.jpg) |

## Where the screws are

2 on the left, 2 on the right, on the sides of the bed. One per corner.

![The 4 screws on the sides of the bed](docs/img/screws-en.jpg)

## How it works

When the screw is tight, the corner is held in place. Loosen it and the corner doesn’t move by itself: you raise or lower it by hand. The nozzle, 0.10 mm above the bed, tells you when it’s at the right height. Then you tighten the screw.

![Animation: loosen, raise the corner until the gauge rubs, tighten](docs/img/how-it-works-en.gif)

## Before you start

> [!WARNING]
> This is not an official Creality procedure. You do it at your own risk.

- Loosen **one screw at a time**, never all 4.
- Loosen the screw and push the corner down a little **before** lowering the nozzle, or it can hit a corner that sits too high.
- Keep your hands away from the bed while the nozzle is moving.
- Clean, cold nozzle and an empty, clean bed.
- Keep the emergency stop within reach. If anything feels forced, stop, raise the nozzle and check.

## Step by step

You need the wrench that comes in the box with the i7, a sheet of paper, a 0.10 mm feeler gauge if you have one, and access to Fluidd at `http://YOUR_PRINTER_IP:4408`.

1. In Fluidd, run **Home All** then **Calibrate**. Keep a screenshot of the mesh to compare later.

2. In the console, home the printer, clear the mesh and raise the nozzle.

   ```gcode
   G28
   BED_MESH_CLEAR
   G1 Z10 F600
   ```

3. Move to the first corner, front left.

   ```gcode
   G1 X30 Y30 F6000
   ```

4. Loosen the screw of that corner. Push the corner down a little by hand, then take your hand away.

5. Lower the nozzle to 0.10 mm.

   ```gcode
   G1 Z0.1 F120
   ```

6. Slide the sheet of paper under the nozzle and raise the corner by hand until the paper rubs lightly. Then do it again with the 0.10 mm gauge: it’s more precise.

7. Hold the corner, tighten the screw without forcing it, and check that the gauge still rubs. Then raise the nozzle **before moving**.

   ```gcode
   G1 Z10 F600
   ```

8. Do steps 3 to 7 again for the other corners, crosswise.

   | Order | Corner | Command |
   |---|---|---|
   | 1 | Front left | `G1 X30 Y30 F6000` |
   | 2 | Back right | `G1 X230 Y230 F6000` |
   | 3 | Back left | `G1 X30 Y230 F6000` |
   | 4 | Front right | `G1 X230 Y30 F6000` |

   ![Order of the corners](docs/img/order-en.jpg)

9. Run **Home All** then **Calibrate** again and compare. A second round often helps, because the corners affect each other.

## Reading the mesh

| Gap between highest and lowest | What it means |
|---|---|
| 0.2 to 0.3 mm | Really good |
| Up to 0.4 mm | Fine |
| More than 0.4 mm | Do another round |

These targets come from the community, not from Creality. The values in the pictures are examples.

![Mesh before](docs/img/mesh-before-en.jpg)

![Mesh after](docs/img/mesh-after-en.jpg)

## Check your mesh

Enter your values and see which corner to adjust, and by how much. Nothing leaves your browser.

[Check my mesh](https://printaxis.github.io/sparkx-i7-bed-leveling/#calc)

## Macros for Fluidd

These macros move the nozzle to each corner for you: one button per corner, one to lower the nozzle. They refuse to run if the nozzle is hot or a print is running.

> [!NOTE]
> Tested on my i7. Since then, the nozzle stops at 0.10 mm instead of 0, to leave room for the gauge. Keep the emergency stop within reach on the first run.

[Download bed_corners.cfg](docs/bed_corners.cfg)

1. Upload the file next to `printer.cfg` in Fluidd.
2. Add `[include bed_corners.cfg]` near the top of `printer.cfg`, then save and restart.
3. Run `BED_START`, then for each corner: its macro, loosen the screw and push the corner down a little, `BED_SET`, raise the corner until the gauge rubs, tighten. Finish with `BED_END`.

## Questions

**How much difference is normal?**

Between the highest and lowest point, 0.2 to 0.3 mm is really good and up to 0.4 mm is fine. These targets come from the community, not from Creality.

**Do I need a feeler gauge?**

No, a sheet of paper is enough to start. A 0.10 mm gauge is more precise for the final adjustment.

**Isn’t auto-leveling enough?**

It follows the shape of the bed while printing, but the bed stays tilted. If one corner is far off, it’s better to fix the tilt first.

**My corners are fine but the range is still high. Why?**

The bed is probably warped rather than tilted. The screws only move the corners, so they can’t flatten a bump in the middle.

**How often should I do it?**

Check the mesh from time to time, before a big print, and after moving the printer. Only touch the screws if the range has gone up.

**My bed is flat but prints still don’t stick.**

Look elsewhere: a greasy plate, the Z offset, or the bed temperature for your filament.

**Does it work on other Creality printers?**

This guide is only for the SparkX i7. Other models have a different bed.

**What about the warranty?**

I don’t know what Creality would say. If your printer is still under warranty, ask them first.

## Tried it?

Post your before and after mesh in the issues. If your machine behaves differently, tell me too, I’ll update the guide.

[Share your result](https://github.com/PrintAxis/sparkx-i7-bed-leveling/issues/new?template=mesh-result.yml)

## Credits

Guide made by [PrintAxis](https://printaxis.fr), a 3D printing workshop in Saint-Quentin, France.

## License

You can reuse the text, images and videos if you credit PrintAxis with a link to this page ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The 3D model in the pictures is simplified. This project is not affiliated with Creality.

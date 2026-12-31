# Creality SparkX i7: manual bed leveling

[Version française](README.fr.md) · [Web version](https://printaxis.github.io/sparkx-i7-bed-leveling/) · [Watch the video (1 min)](docs/video/bed-leveling-en.mp4)

[![Watch the video (1 min)](docs/img/cover-en.jpg)](docs/video/bed-leveling-en.mp4)

The SparkX i7 has 4 screws on the sides of the bed, with springs. They let you set the height of each corner by hand. I couldn’t find any official Creality documentation about it, so here’s a guide.

## Is this for you?

- The first layer sticks on one side and not the other
- Prints always lift in the same corner
- Your bed mesh in Fluidd shows more than 0.4 mm between the highest and lowest point

Auto-leveling makes up for some of it in software, but it doesn’t straighten the bed. The flatter the bed is to start with, the less it has to correct.

## Where the screws are

2 on the left, 2 on the right, on the sides of the bed. One per corner.

![The 4 screws on the sides of the bed](docs/img/screws-en.jpg)

## How it works

When the screw is tight, the corner is locked. When you loosen it, the spring pushes the corner up. So you loosen it, let the nozzle set the height, and tighten it back. It’s the same whether the corner is too low or too high.

![Animation: loosen, nozzle to Z0, tighten](docs/img/how-it-works-en.gif)

## Before you start

> [!WARNING]
> This is not an official Creality procedure. You do it at your own risk.

- Loosen **one screw at a time**, never all 4.
- Loosen the screw **before** lowering the nozzle, or it can hit a corner that sits too high.
- Clean, cold nozzle and an empty, clean bed.
- Keep the emergency stop within reach. If anything feels forced, stop, raise the nozzle and check.
- If a corner **doesn’t** move up when you loosen its screw, don’t go further: your machine may be built differently. Open an issue and tell me.

## Step by step

You need a tool that fits the screws and access to Fluidd at `http://YOUR_PRINTER_IP:4408`.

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

4. Loosen the screw of that corner, just enough to free it.

5. Slowly lower the nozzle. It sets the corner to the right height.

   ```gcode
   G1 Z0 F120
   ```

6. Tighten the screw without forcing it, then raise the nozzle **before moving**.

   ```gcode
   G1 Z10 F600
   ```

7. Do steps 3 to 6 again for the other corners, crosswise.

   | Order | Corner | Command |
   |---|---|---|
   | 1 | Front left | `G1 X30 Y30 F6000` |
   | 2 | Back right | `G1 X230 Y230 F6000` |
   | 3 | Back left | `G1 X30 Y230 F6000` |
   | 4 | Front right | `G1 X230 Y30 F6000` |

   ![Order of the corners](docs/img/order-en.jpg)

8. Run **Home All** then **Calibrate** again and compare. A second round often helps, because the corners affect each other.

## Reading the mesh

| Gap between highest and lowest | What it means |
|---|---|
| 0.2 to 0.3 mm | Really good |
| Up to 0.4 mm | Fine |
| More than 0.4 mm | Do another round |

These targets come from the community, not from Creality. The values in the pictures are examples.

![Mesh before](docs/img/mesh-before-en.jpg)

![Mesh after](docs/img/mesh-after-en.jpg)

## Tried it?

Post your before and after mesh in the issues. If your machine behaves differently, tell me too, I’ll update the guide.

## Credits

Guide made by [PrintAxis](https://printaxis.fr), a 3D printing workshop in Saint-Quentin, France.

Thanks to **ChrisDD96**, who shared a similar method and the mesh targets on the [Creality forum](https://forum.creality.com/t/mesh-bed-and-abl/53650).

## License

You can reuse the text, images and videos if you credit PrintAxis with a link to this page ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The 3D model in the pictures is simplified. This project is not affiliated with Creality.

# Generate and upload

## The generated code

**Arduino › Show Generated Code** (Ctrl+Shift+H) shows the `LEDs_AutoProg.h` of the current sheet, as the Excel tool writes it. **Copy** puts it on the clipboard.

![The generated LEDs_AutoProg.h](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/header.png)

You don't have to copy it yourself: uploading does that for you. The view is there to look inside, or to compare it with the Excel tool (see [Help with testing](Help-with-testing)).

## Uploading to the LED Arduino

1. Connect the LED Arduino with a USB cable.
2. Click **Upload** at the top right, or choose **Arduino › Upload…** (Ctrl+U).
3. Check the green line at the top: **arduino-cli … · MobaLedLib sketch found**. If it is red, see [Troubleshooting](Troubleshooting).
4. **Board:** choose your board. For a Nano that fails to upload, choose **Arduino Nano (old bootloader, most clones)**.
5. **Port:** choose the port of your Arduino. Plugged it in after opening the window? Click ↻ to search again.
6. Click **Compile & upload**.

![The upload window](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/upload.png)

The bar shows the three steps, **Generate**, **Compile** and **Upload**, and the black field shows the compiler's output as it runs. **Compile only** checks that everything compiles without uploading.

The app builds the `LEDs_AutoProg` sketch that comes with the MobaLedLib library, with your generated header in it, just as the Excel tool does.

If the sheet still has problems, the window lists them under *Fix these problems first* and does not upload.

> [!NOTE]
> With DCC or Selectrix, a second Arduino reads the track signal. It needs its own program once. This version of Studio does not upload that program yet: use the Excel tool or the Arduino IDE for it.

## The command line tool `mll`

For those who like a terminal: the [Releases](https://github.com/CuriousTimo/MobaLedLib-Studio/releases) page also has the `mll` tool.

```sh
mll generate "Adorf station.json" 0 LEDs_AutoProg.h   # header of sheet 0
mll generate mylayout.MLL_pgf 0 LEDs_AutoProg.h       # straight from an Excel export
mll convert mylayout.MLL_pgf mylayout.json            # Excel export to a Studio layout, and back
```

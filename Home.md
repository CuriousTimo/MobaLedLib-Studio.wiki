# MobaLedLib Studio manual

MobaLedLib Studio is a desktop app for Windows, macOS and Linux. It does the job of the Excel **Program Generator** of the [MobaLedLib](https://github.com/Hardi-St/MobaLedLib): you list the lights, signals and other effects of your layout, and the app writes the `LEDs_AutoProg.h` for your Arduino and uploads it. You don't need Excel or macros.

![MobaLedLib Studio with the example layout "Adorf station"](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/main.png)

> [!WARNING]
> **Beta, untested on real hardware.** The generated `LEDs_AutoProg.h` has not yet been compared with what the Excel tool writes. Try it out, but don't rely on it for your layout yet. Your test results are very welcome: see [Help with testing](Help-with-testing).

> [!NOTE]
> MobaLedLib Studio is an independent community project. It is not made or endorsed by the MobaLedLib authors.

## What you can do with it

- **Configure effects:** houses, gas lamps, signals, level crossings, welding lights and the other 285 effects of MobaLedLib 3.5.0, with forms for their settings.
- **Import your Excel layouts** (`.MLL_pgf`) and export back to Excel.
- **See the LED chain:** which LED numbers each effect gets and which plug of an MLL201 distributor it hangs on.
- **Simulate:** watch your LEDs and signals on screen in MobaLedLib's own engine, without an Arduino.
- **Upload** to the LED Arduino (Nano, ESP32, Pico).

## Contents

1. [Installation](Installation): the app, arduino-cli and the MobaLedLib libraries
2. [First steps](First-steps): a new layout, the example, importing from Excel
3. [The editor](The-editor): sheets, effects, addresses, the effect gallery
4. [Chain view](Chain-view): the LED chain per channel and the MLL201 distributors
5. [Simulator](Simulator): test your effects and signals on screen
6. [Generate and upload](Generate-and-upload): `LEDs_AutoProg.h` and the Arduino
7. [Coming from the Excel tool](Coming-from-Excel): what is the same, what is different, what is missing
8. [Troubleshooting](Troubleshooting)
9. [Help with testing](Help-with-testing)

The manual describes version **0.1.0-beta.4**. The app follows Program Generator **3.5.0** (MobaLedLib 3.5.0).

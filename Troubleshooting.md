# Troubleshooting

### "arduino-cli was not found."

Studio compiles, uploads and simulates with the official `arduino-cli`. Install Arduino IDE 2, which contains it, or arduino-cli itself (see [Installation](Installation#2-arduino-cli)). Then press ↻ (Refresh) in the upload window.

### "The MobaLedLib library is not installed."

Download the library bundle from **[MobaLedLib-Libraries](https://github.com/CuriousTimo/MobaLedLib-Libraries)** (the button **Get the library bundle** in the upload window takes you there). Copy its folders into the `libraries` folder of your sketchbook (`Documents/Arduino/libraries`) and press ↻ (Refresh). See [Installation](Installation#3-the-mobaledlib-libraries).

### Compiling fails with `using typedef-name 'using CRGB = struct fl::CRGB' after 'struct'`

A newer FastLED is installed, probably because the Arduino IDE updated it. MobaLedLib 3.5.0 needs FastLED 3.9.12 from the Jueff fork. Remove the FastLED folder from your `libraries` folder and copy the one from the [MobaLedLib-Libraries](https://github.com/CuriousTimo/MobaLedLib-Libraries) bundle in its place. Don't accept library updates in the Arduino IDE.

### "Multiple libraries were found"

There are two copies of a library, for example an old MobaLedLib next to the new one. Keep only the versions from the bundle.

### Compiling fails because the board is missing

Install the board package: `arduino-cli core install arduino:avr@1.8.6` for the Nano and the Uno, or in the Arduino IDE under **Tools › Board › Boards Manager…**.

### The port list says "No board found"

- Use a USB cable that carries data, not a charging-only cable.
- Clone Nanos often need a driver for their CH340 USB chip.
- Plugged in after opening the window? Press ↻.

### Uploading to a Nano hangs or fails with "not in sync"

Choose the board **Arduino Nano (old bootloader, most clones)**.

### The status bar shows "problem"

Click it: Studio jumps to the row and shows the message. Some features of the Excel tool are not built yet (see [Coming from the Excel tool](Coming-from-Excel#not-supported-yet)). A row that uses one of them is reported as a problem, so that no wrong header is written.

### macOS says the app "cannot be checked" or is from an "unidentified developer"

See [Installation](Installation#1-the-app).

### Still stuck?

Ask in the [Discussions](https://github.com/CuriousTimo/MobaLedLib-Studio/discussions) or open an [issue](https://github.com/CuriousTimo/MobaLedLib-Studio/issues). Please mention your system, the Studio version (*About MobaLedLib Studio* in the menu) and the exact message.

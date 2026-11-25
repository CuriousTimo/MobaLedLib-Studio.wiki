# Installation

You need three things:

| What | What for |
|---|---|
| **MobaLedLib Studio** | the app itself: editing, chain view, generating `LEDs_AutoProg.h` |
| **arduino-cli** (or Arduino IDE 2, which contains it) | compiling and uploading, and the [simulator](Simulator) |
| **The MobaLedLib libraries**, from [MobaLedLib-Libraries](https://github.com/CuriousTimo/MobaLedLib-Libraries) | the same, in the versions that work together |

To only edit layouts and look at the generated code, the app alone is enough.

## 1. The app

Download the installer for your computer from the [Releases](https://github.com/CuriousTimo/MobaLedLib-Studio/releases) page (under *Assets*):

| System | File |
|---|---|
| Windows | `MobaLedLib Studio_x.y.z_x64-setup.exe` |
| macOS, Apple Silicon (M1 and later) | `…_aarch64.dmg` |
| macOS, Intel | `…_x64.dmg` |
| Linux | `.deb`, `.rpm` or `.AppImage` |

The installers are not signed by a paid developer certificate, so your system warns the first time:

- **Windows:** SmartScreen says "Windows protected your PC". Click **More info**, then **Run anyway**.
- **macOS 15 (Sequoia) and later:** open the app once and close the warning. Then go to **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to "MobaLedLib Studio was blocked" and confirm with your password.
- **macOS 14 (Sonoma) and earlier:** right-click the app and choose **Open**.

## 2. arduino-cli

If you already use **Arduino IDE 2**, you are done: the app finds the arduino-cli inside it.

Otherwise install arduino-cli by following the [arduino-cli installation guide](https://arduino.github.io/arduino-cli/latest/installation/).

Then install the board package for your LED Arduino, in the version the Excel tool uses. For the Nano and the Uno:

```sh
arduino-cli core install arduino:avr@1.8.6
```

In the Arduino IDE you do the same under **Tools › Board › Boards Manager…** ("Arduino AVR Boards", version 1.8.6). The versions for the ESP32 and the Pico are in the [MobaLedLib-Libraries README](https://github.com/CuriousTimo/MobaLedLib-Libraries#boards).

## 3. The MobaLedLib libraries

MobaLedLib needs a set of other libraries, and only certain versions work together. MobaLedLib 3.5.0, for example, does **not** compile with a newer FastLED such as 3.10. That is why there is one bundle with all of them, in the versions of the Excel Program Generator 3.5.0:

**➜ [github.com/CuriousTimo/MobaLedLib-Libraries](https://github.com/CuriousTimo/MobaLedLib-Libraries)**

1. Download `MobaLedLib-Libraries-<version>.zip` from the [latest release](https://github.com/CuriousTimo/MobaLedLib-Libraries/releases/latest).
2. Remove older copies of these libraries from the `libraries` folder of your sketchbook.
3. Unpack the zip and copy the folders inside its `libraries` folder into the `libraries` folder of your sketchbook:
   - Windows: `Documents\Arduino\libraries`
   - macOS: `Documents/Arduino/libraries` in your home folder
   - Linux: `Arduino/libraries` in your home folder
4. Restart the Arduino IDE, if it is open.

> [!IMPORTANT]
> Don't let the Arduino IDE **update** these libraries when it offers to ("Updates available"). A newer FastLED breaks the build with an error such as `using typedef-name 'using CRGB = struct fl::CRGB' after 'struct'`. Install a new bundle from MobaLedLib-Libraries instead.

## Check

Open the app, open a layout and choose **Arduino › Upload…**. At the top of the window it should say, in green, **"arduino-cli … · MobaLedLib sketch found"**. If not, see [Troubleshooting](Troubleshooting).

![The upload window has found arduino-cli and MobaLedLib](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/upload.png)

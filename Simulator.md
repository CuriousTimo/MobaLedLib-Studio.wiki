# Simulator

The simulator shows what your LEDs will do, on screen, without an Arduino: houses that light room by room, flickering gas lamps, a level crossing, and signals that change aspect when you press a button. You can test a sheet at your desk before you upload it.

![The simulator with the signals of a station](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/sim-signals.png)

## How it works

The simulator does not imitate MobaLedLib: it **runs MobaLedLib 3.5.0 itself**. The library's engine is built into the app. Your sheet is turned into the same configuration that goes to the Arduino, and that configuration is compiled the way the Excel tool's simulator does it: with the Arduino AVR compiler of arduino-cli, in `CONFIG_ONLY` mode. So what you see is computed by the same code that will run on your Arduino.

## What you need

The simulator compiles your configuration, so it needs the same things as uploading (see [Installation](Installation)):

1. **arduino-cli**, or Arduino IDE 2;
2. the board package **Arduino AVR Boards 1.8.6** (`arduino-cli core install arduino:avr@1.8.6`);
3. the **MobaLedLib libraries** from [MobaLedLib-Libraries](https://github.com/CuriousTimo/MobaLedLib-Libraries).

You don't need an Arduino, a cable or LEDs.

## Starting

1. Open your layout and select the sheet you want to test.
2. Choose **Arduino › Simulate…**.
3. The window says *Compiling the configuration…* for a few seconds. Then the LEDs start.

The sheet must be free of problems: when the status bar says *problem*, fix that first.

To simulate a change in the table, close the window with **Done** and open **Simulate…** again.

## The window

![The simulator with the Adorf example](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/sim-adorf.png)

From top to bottom:

### 1. The LEDs, per channel

![The LED strip, per LED channel](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/sim-strip.png)

Every dot is one LED in chain order, grouped per **LED channel**: channel 0 is the main LED output, a second output gets its own line. The dots show the colour the LED has right now.

- **Hover over an LED** to see its channel, its number in the channel and the effect that uses it. The effect's button or signal is marked as well.
- **Dim LEDs are shown brighter** than they really are. Signals, for example, run at a low brightness in MobaLedLib. On screen that would look black, so every lit LED is shown clearly visible, in its own colour.
- A **WS2811 that drives single lamps** (for example the bulbs of a signal) is shown as **one dot in the colour of its brightest lit lamp**, not as a mix of red, green and blue. The tooltip lists which outputs are lit.

### 2. The signals

Each signal of the sheet is drawn with its lamps, lit live from the simulated LEDs. Below it is a **button per aspect**:

![Signals with a button per aspect](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/sim-signal-buttons.png)

Click a button and the signal changes aspect, as on the layout. A click is a short press on that aspect's input, the same as a DCC accessory command from your command station. The signal stays in the last aspect you pressed. The highlighted button shows the current aspect.

The buttons are named after the aspects:

| Button | Aspect | Signal system |
|---|---|---|
| **Hp 0** | Stop | H/V |
| **Hp 1** | Proceed | H/V |
| **Hp 2** | Proceed at reduced speed | H/V |
| **Ks 1** | Proceed | Ks |
| **Ks 2** | Expect stop (distant signal) | Ks |
| **Sh 0 / Sh 1** | Shunting prohibited / allowed | Sh |
| **+ Sh 1** | Shunting allowed shown on the main signal | |
| **+ Zs 1** | Substitute signal (pass at danger) | |
| **+ Zs 3 / Zs 3V** | Speed indicator / its announcement | |

Which buttons a signal has depends on the effect you chose for it in the table. For a signal that is set with a binary number (the `…_Bin` effects), the buttons send that number for you.

Optional lamps, such as the *Zusatzlicht* or *Sh 1* on a Ks signal, only light when the effect switches them on.

### 3. The other inputs

All other effects that have an address get an **on/off button**, for example **Station building · Off**. Click it to switch the effect on, like an On/Off command from the command station. Click again to switch it off.

Some effects take their time, as they do on the layout. A `House()` lights its rooms one by one at random moments, within the times of the [layout settings](The-editor#layout-settings). Gas lamps flicker before they burn steadily.

Effects without an address, for example the heartbeat LED on the main board, run from the start.

### Hovering shows what belongs together

- Hover over a **signal** or one of its **lamps**: its LEDs are marked in the strip.
- Hover over an **input button**: the LEDs of that effect are marked.
- Hover over an **LED**: its signal or input button is marked.

## Example: the entry signal of Adorf

1. Open the example [`Adorf station.json`](First-steps#b-open-the-example) and choose **Arduino › Simulate…**.
2. *Entry signal west* shows **Hp 0**: a red lamp. In the strip above, the signal's LEDs are lit red.
3. Click **Hp 1**. The red lamp goes out and the signal shows Proceed.
4. Click **Hp 2** for Proceed at reduced speed.
5. Click **Station building · Off**. The button now says *On*, and after a while the rooms of the station building start to light, one by one.
6. Hover over one of the lit LEDs in the strip to see which effect it belongs to.

## Limits

- `LED_to_Var()` is not simulated.
- The simulator has not yet been compared with the Excel tool's simulator, and nothing has been tested on real hardware. When you see a difference with your layout, please [open an issue](https://github.com/CuriousTimo/MobaLedLib-Studio/issues).
- When compiling fails, the window shows the compiler's message. See [Troubleshooting](Troubleshooting).

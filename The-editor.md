# The editor

The main window has four parts:

![The main window](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/main.png)

| Part | Where | What it does |
|---|---|---|
| **Sheets and groups** | left | The sheets of the layout (one per LED Arduino, as in Excel), and below them the **groups**: the values of the *Filter* column. Click a group to show only its effects. |
| **Effect table** | middle | One row per effect, as in the Excel sheet: on/off switch, description, address, effect, LEDs. |
| **Inspector** | right | Everything of the selected row: effect settings, trigger, wiring. |
| **LED bus** | bottom | The LEDs of channel 0 in a row. The LEDs of the selected effect are outlined. |

The **status bar** at the bottom says **Ready to upload** when everything is fine. Otherwise it shows the number of problems and the first one, for example *"1 problem — row 4: …"*. Click it to jump to that row. Warnings appear next to it in orange.

## The effect table

Each row has:

- **Activ:** the on/off switch. A switched-off row is left out of the Arduino program, and the LEDs after it move up, just like unchecking a row in Excel.
- **Description:** your own text, with the group (*Filter*) below it.
- **Address or name:** what switches the effect, for example *DCC 10 · Red*. A dash means the effect is always on.
- **Effect:** the name, and below it the MobaLedLib macro, for example `House(#LED, #InCh, 2, 5, …)`.
- **Output:** how many LEDs the effect uses and its first LED number, for example *5 LEDs · #1*. The app counts the LED numbers for you.
- **Distributor and connector number:** where the LEDs are plugged in (optional, see [Chain view](Chain-view)).

Type in the **Filter…** field above the table to search. **Table | Chain** switches to the [chain view](Chain-view).

## Adding an effect: example "gas lamps on the platform"

1. Click **+ Add effect** (or **Effect › Add Effect…**, Ctrl+Shift+N). The effect gallery opens.
2. Type `gas` in the search field, or click the category **Light**.
3. Click **Gas lamps**. On the right you see what it does. Click **Apply**.
4. In the inspector, fill in:
   - **Description:** `Platform gas lamps`
   - **Address or name:** `2`, type **On / Off**. DCC accessory address 2 now switches the lamps.
   - **Filter:** `Station`, so it shows up in the *Station* group.
   - Under the effect, the settings of *Gas lamps*: its lamps (`GAS_LIGHT` …).
5. The table now shows *4 LEDs · #6*: the lamps take LEDs 6 to 9.

![The effect gallery](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/gallery.png)

The gallery holds all 285 effects of MobaLedLib 3.5.0, sorted into **Light**, **Switching**, **Configuration**, **Dynamics**, **Sound** and **Extensions**. The descriptions come from the Excel tool. Choose their language at the top right: English, German, Dutch, French, Italian, Spanish or Danish. Only English and German are written by the MobaLedLib authors; the others are the Excel tool's machine translations.

To give an existing row another effect, use **Change…** in the inspector.

## The inspector

![A signal selected in the inspector](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/signal.png)

- **Effect:** the name, a short description and the effect's own settings. The forms come from the Excel tool's parameter descriptions, with lists, default values and limits. Houses and gas lights get a room list.
- **Trigger:**
  - **Address or name:** a DCC address (or a Selectrix, CAN or LocoNet address), or the name of a variable or switch. Leave it empty for an effect that is always on.
  - **Type:** **On / Off**, **Red**, **Green** or **Push**. These are the same input types as in Excel. A signal with three aspects uses three input channels, starting at the address you type. The line under the fields says how many input channels the effect uses.
  - **Start- val:** the value at power-up (the Excel column *Start- wert*).
  - **Filter:** the group.
- **Wiring:** distributor number and connector number (documentation only, as in Excel), and the **LED channel**: which LED output of the Arduino drives this effect (0 is the main output).
- **For experts: macro and counts:** the raw macro text, the LED count, the InCnt and the Loc InCh, as in the Excel columns. For anything the forms don't cover.

## Moving and copying rows

| Action | Menu | Shortcut |
|---|---|---|
| Duplicate a row | Effect › Duplicate | Ctrl+D |
| Move up / down | Effect › Move Up / Move Down | Alt+↑ / Alt+↓ |
| Delete | Effect › Delete Effect | |

On a Mac use ⌘ instead of Ctrl.

The order of the rows is the order of the LEDs in the chain. When you move a row, its LED numbers and those of the rows after it change.

## Sheets

One sheet is one LED Arduino. Click **+ New sheet** on the left to add one, and choose its command system. Every sheet gets its own `LEDs_AutoProg.h`.

## Layout settings

**File › Layout Settings…** (Ctrl+,) holds the settings of the Excel tool's *Config* page: the controller and board, the standard times of `House()`, the DCC address offset (4 for Roco and some others), SPI between the DCC and LED Arduino, the LED color test mode and the language.

![Layout settings](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/settings.png)

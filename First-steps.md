# First steps

When you start the app without a layout, you see the start screen. On the left are the layouts you opened recently. On the right you start a new one.

![The start screen](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/start.png)

There are three ways to begin.

## A. Start a new layout

1. Type a **name**, for example "Anlage Altstadt".
2. **How do you control your layout?** Choose your command system: **DCC**, **Selectrix**, **Märklin CAN Bus** or **LocoNet**. This decides what an address means, for example DCC accessory address 10.
3. **Which controller drives the LEDs?** Choose **Arduino Nano** (the usual MobaLedLib main board), **ESP32** or **Raspberry Pi Pico**.
4. Click **Create layout**.

You can change both choices later, under **File › Layout Settings…**.

## B. Open the example

The repository has an example layout, [`examples/Adorf station.json`](https://github.com/CuriousTimo/MobaLedLib-Studio/blob/main/examples/Adorf%20station.json): a station with its building, gas lamps, a goods shed, two entry signals, a level crossing, an inn and a welding light, 25 LEDs in all. Download it (the **Download raw file** button on GitHub) and open it with **File › Open…**, or drop it onto the window. The screenshots in this manual use it.

## C. Bring your Excel layout along

1. In the Excel Program Generator, press **Save data to file**. Excel writes a `.MLL_pgf` file.
2. In MobaLedLib Studio, choose **File › Import .MLL_pgf…**, or drop the `.MLL_pgf` file onto the window.

All sheets and effects come across. More on this in [Coming from the Excel tool](Coming-from-Excel).

## Saving

Studio saves layouts as `.json` files with **File › Save** (Ctrl+S, ⌘S on a Mac). These are plain text files that you can keep in a folder of your choice, mail around or put under version control. An orange **Unsaved changes** label next to the layout name shows what is not saved yet. The app asks before closing or opening another layout.

## Next

The [editor](The-editor) explains the main window.

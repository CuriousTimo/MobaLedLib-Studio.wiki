# Coming from the Excel tool

MobaLedLib Studio follows the Excel **Program Generator 3.5.0** to the letter. It uses the same effects, the same columns and the same checks, and it should write the same `LEDs_AutoProg.h`. If you know the Excel tool, you will recognise most of it.

## Taking your layout along

1. In Excel, press **Save data to file**. This writes a `.MLL_pgf` file.
2. In Studio, choose **File › Import .MLL_pgf…** (Ctrl+I), or drop the file onto the window.
3. Save it as a Studio layout with **File › Save As…**.

Studio reads `.MLL_pgf` files of format V1.0 and V2.0, in all 7 languages of the Excel tool.

To go back, choose **File › Export as .MLL_pgf…** (Ctrl+E) and load that file in Excel.

## The same, under another name

| Excel tool | MobaLedLib Studio |
|---|---|
| A sheet (DCC, Selectrix, CAN, LocoNet) | A sheet on the left, with its command system |
| The checkbox in column A | The **Activ** switch |
| Columns *Beschreibung*, *Adresse*, *Typ*, *Start-wert*, *Filter* | The table and the **inspector** on the right |
| The effect selection dialog | The **effect gallery** (*+ Add effect*, *Change…*) |
| The *Filter* column | **Groups** on the left |
| *Verteiler-* and *Stecker-Nummer* | **Wiring** in the inspector, and the [chain view](Chain-view) |
| The *Config* page | **File › Layout Settings…** |
| The simulator | **Arduino › Simulate…** ([Simulator](Simulator)) |
| The language selection | **Layout Settings › Change of language**, and the language menu in the gallery |

The column headers and some labels are the Excel tool's own texts, translated the way Excel does it. That is why English shows Excel's spellings such as "Activ" and "Start- val".

## Different from Excel

- Layouts are saved as readable `.json` files, not inside a workbook.
- Studio works on Windows, macOS and Linux without Excel or macros.
- The LED numbers, the problems and the warnings are updated while you type. A problem shows on its row.
- Uploading uses the official **arduino-cli** and the libraries from [MobaLedLib-Libraries](https://github.com/CuriousTimo/MobaLedLib-Libraries). The Excel tool installs its libraries itself.

## Not supported yet

Rows that use one of these features are reported as a problem, so that Studio never writes a wrong header:

- return messages (`RM …`) in the address column
- `Mainboard_LED()`, `include()`, the multiplexer, `LED_to_Var()`
- serial sound channels, DMX512, virtual LED channels
- `#define ENABLE_STORE_STATUS`, `Logic()` in the dialog (it can be typed in the expert fields)
- the ESP32 extensions (`EX.…`), the color table dialog and the Pattern Configurator
- uploading the program of the DCC / Selectrix / LocoNet Arduino
- test buttons on the sheet
- importing directly from the `.xlsm` (use *Save data to file*)

The up-to-date list is in the [README](https://github.com/CuriousTimo/MobaLedLib-Studio#not-supported-yet).

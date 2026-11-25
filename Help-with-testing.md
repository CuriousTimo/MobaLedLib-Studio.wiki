# Help with testing

Studio has not yet been compared with the Excel tool on real layouts. You can help a lot with ten minutes and a layout you already have:

1. In Excel, open your layout. Press **Save data to file** to get a `.MLL_pgf`, and keep the `LEDs_AutoProg.h` that Excel generated for the same sheet.
2. Import the `.MLL_pgf` in Studio and open **Arduino › Show Generated Code**. Or use the command line: `mll generate yourfile.MLL_pgf 0 studio.h`.
3. Compare both files, for example with [WinMerge](https://winmerge.org) or `diff`. Apart from the program name and the creation time in the first lines and in `START_MSG`, they should be identical.
4. Please [open an issue](https://github.com/CuriousTimo/MobaLedLib-Studio/issues) for any difference. Attach the `.MLL_pgf` and both headers if you can.

Also welcome:

- **Hardware tests:** upload a sheet and tell us whether the LEDs do what they did with the Excel tool.
- **Simulator:** does a signal or effect behave differently from the Excel simulator or your layout?
- Ideas and questions in the [Discussions](https://github.com/CuriousTimo/MobaLedLib-Studio/discussions).

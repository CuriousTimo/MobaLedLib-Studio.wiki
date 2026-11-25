# Chain view

WS2812 LEDs and WS2811 modules sit one after the other on one data wire: the **LED chain**. The order of the rows in the table is the order in the chain, and that decides each LED's number. The chain view shows this chain. Click **Chain** above the table to open it, and **Table** to go back.

> [!NOTE]
> The chain view only **shows** the table: it never changes rows, their order or their on/off switches. The table stays leading, as in the Excel tool, so the generated `LEDs_AutoProg.h` stays the same.

## The chain per LED channel

![Chain view of the Adorf example](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/chain.png)

For every LED channel (LED output of the Arduino) you see:

- the rows in chain order, each with its **LED numbers**, for example `#1–5` for the station building;
- the effect and its group;
- for a **signal**, a small drawing of the signal ([more below](#signals-in-the-chain)).

A switched-off row is shown as **off** and takes no LEDs. The numbers after it move up.

## Distributors (MLL201) and plugs

In Excel the columns **Distributor number** and **Connector number** are for documentation only: they note where an effect's LEDs are plugged in. Studio uses them to group the chain. Fill them in under **Wiring** in the inspector, for example distributor `1`, connector `2`.

Every distributor is drawn as an **MLL201 "Verteiler Pro"** with its 12 outputs:

![A distributor drawn as an MLL201](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/chain-dist.png)

- Outputs with rows on them are **marked in green**. Click an output to select its first row.
- Unused outputs are dimmed and their **DIP switch** is outlined. On the MLL201 an unused output is bridged by closing its DIP switch, otherwise the chain stops there.
- Below the board each plug follows, in chain order, with its rows.

The view also tells you when something doesn't add up:

| Message | Meaning |
|---|---|
| *Connector number "13" … is not an output of the Universal Verteiler Pro (201) (1–12)* | The MLL201 has outputs 1 to 12 only. |
| *also elsewhere in the chain* | The same distributor and plug come back later in the channel, with other rows in between. The data wire passes a plug only once, so the rows of one plug belong together in the table. |

## Signals in the chain

![Signals in the chain](https://github.com/CuriousTimo/MobaLedLib-Studio/wiki/images/chain-dist2.png)

A row whose effect is one of the DB light signals of the Excel tool (H/V, Ks, Sh signals) is drawn as that signal. Hover over a lamp to see which LED and which output light it. A signal on a WS2811 with single outputs shows `C1-6`: it uses outputs 1 to 6 of the WS2811 modules from that LED number on.

All signals are drawn to one scale: a shunting signal is small next to a main signal, just like on the layout.

## Coming next

A map view, where you place the modules on a grid and see the wires between them, is planned ([issue #25](https://github.com/CuriousTimo/MobaLedLib-Studio/issues/25)).

# Mini TV owner's guide

A tiny TV that shuffles its own shows. No internet is needed to watch.

## The dial

| Dial Location | What happens |
|---|---|
| Clicked off / 12 o'clock | Off, when it isn't plugged in |
| Turned on / 12 to 3 o'clock | The TV guide |
| Turned up / Past 3 o'clock | Plays, and sets the volume |

When plugged in, the TV stays on even with the dial clicked off, but **the battery only charges with the dial clicked on**.

## The TV guide

The guide scrolls by itself. Tap a row to open it: a show, **Mix** if there is more than one show, **Pong** or **Setup**. If you start a show with the dial turned down, it plays quietly until you turn the dial up.

The guide goes dark after 10 minutes when plugged in, or 2 minutes on battery. Tap the screen to bring it back.

## While a show is playing

| Tap | What happens |
|---|---|
| Top of the screen | Previous episode |
| Bottom of the screen | Next episode |
| Hold the middle for 2 to 4 seconds | Back to the guide |

Every episode plays once before any repeats.

In **Pong**, the dial moves your paddle. Tap the top or bottom to change the volume, or the middle to go back to the guide.

## Battery and charging

- A full charge plays for about 15 hours.
- To charge, plug it in and leave the dial clicked on. A full charge takes most of a day, and you can watch while it charges.
- Use the cable it came with and a USB-A charger. A cable with USB-C at both ends won't work.
- The guide shows the battery as **Good**, **Fair** (about 6 hours left) or **Low** (about 2 hours left).
- When the battery runs out, the TV says **Battery low** and turns itself off. Plug it in with the dial clicked on, and it starts again within a minute.
- Click the dial off when you put it away.

## Wi-Fi (optional)

The TV doesn't need Wi-Fi to play. It is only for software updates, which are coming later.

1. In the guide, tap **Setup**, then **Wi-Fi**.
2. Scan the code on the TV with your phone's camera and join the TV's network. Your phone may say it has no internet. Stay connected.
3. A page opens on your phone. If it doesn't, open your phone's browser and go to `4.3.2.1`.
4. Choose your home Wi-Fi, type its password and tap **Connect**.

The TV works with 2.4 GHz Wi-Fi, which most home routers have. To remove your Wi-Fi from the TV, open the same page and tap **Forget**.

## If something isn't right

| Problem | Try this |
|---|---|
| The screen is dark | Tap it, or turn the dial up. If that doesn't help, plug it in with the dial clicked on and wait a minute |
| It is stuck | Unplug it, click the dial off, wait a few seconds and click it on |
| No sound | Turn the dial up |
| "No episodes found" | Turn it off, push the memory card in until it clicks, and turn it on |
| The dial doesn't reach full volume, or won't turn all the way down | **Setup**, **More**, **Dial**, with the TV plugged in |

## Replacement parts

The case is 3D printed, and the files are in the [parts](parts) folder. You're welcome to print them for your TV. Click a file to look at it in 3D, or use its download button. Left and right are as you face the screen.

| Part | File | One TV needs |
|---|---|---|
| Front, with the screen frame and speaker holes | [front-panel.stl](parts/front-panel.stl) | 1 |
| Middle | [shell.stl](parts/shell.stl) | 1 |
| Back | [back.stl](parts/back.stl) | 1 |
| Front legs, the longer pair | [leg-front-left.stl](parts/leg-front-left.stl), [leg-front-right.stl](parts/leg-front-right.stl) | 1 of each |
| Back legs | [leg-back-left.stl](parts/leg-back-left.stl), [leg-back-right.stl](parts/leg-back-right.stl) | 1 of each |
| Spacers under the circuit board's screws | [board-spacer.stl](parts/board-spacer.stl) | 2 |
| Pins at the board's other end | [board-pin.stl](parts/board-pin.stl) | 2 |
| Spacer under the speaker's screw | [speaker-spacer.stl](parts/speaker-spacer.stl) | 1 |

**Printing:** the files are in millimeters and already the right way up. The originals are PLA with a 0.4 mm nozzle, 0.2 mm layers and 15% infill. The back prints without supports.

**Screws:** the parts are held with M2 screws in small brass inserts that are pressed in with a soldering iron. Most holes take inserts 2 mm long; the two for the amplifier, inside the back, take 4 mm ones. A new part needs new inserts.

| Joint | Screws |
|---|---|
| Middle to front | 4, M2 x 6 |
| Back to middle | 4, M2 x 6 |
| Front legs | 2, M2 x 6 |
| Back legs | 2, M2 x 8, from inside the back |

**Before you open the TV**, unplug it and click the dial off. The rechargeable battery sits inside the back, wired to the rest, so lift the back off gently. Never pierce, bend or heat the battery, and don't press inserts into a back that has the battery in it.

## Credits

Built on [ESP32-MiniTV-Player](https://github.com/DynaMight1124/ESP32-MiniTV-Player) by DynaMight1124. Lettering is [Archivo Narrow](https://github.com/Omnibus-Type/ArchivoNarrow) (SIL Open Font License).

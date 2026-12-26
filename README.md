# Game Boy Zero Link Board

An open-source USB-to-Game Boy link cable adapter built around the RP2040-Zero. All three versions support the same link connectors. Choose a board based on where you want the buttons.

## Choose a version

| AM1 · Original | AM2 · External buttons | AM3 · Onboard buttons |
|:---:|:---:|:---:|
| [![AM1 front, original compact board](docs/board-front-3d.png)](docs/board-front-3d.png) | [![AM2 front, wire pads above and below the module](docs/am2-front.png)](docs/am2-front.png) | [![AM3 front, three switches along the top edge](AM3/docs/am3-front.png)](AM3/docs/am3-front.png) |
| **47.45 × 27 mm** | **47.45 × 27 mm** | **47.45 × 38 mm** |
| A compact link adapter with no extra button pads. | Wire up buttons in a case or control panel using 11 GPIO pads and five grounds. Same footprint as AM1. | Three tactile switches above the module, plus all AM2 wire pads. |
| [AM1 Gerbers](game-boy-zero-link-board-am1-gerbers.zip) | [AM2 Gerbers](game-boy-zero-link-board-am2-gerbers.zip) | [AM3 Gerbers](AM3/game-boy-zero-link-board-am3-gerbers.zip) |
| [KiCad source](https://github.com/PaulMDemers/game-boy-zero-link-board/tree/e5d2220ffa56525b55140fd1acc3c48c867f449c) · [Schematic](https://github.com/PaulMDemers/game-boy-zero-link-board/blob/e5d2220ffa56525b55140fd1acc3c48c867f449c/docs/schematic.pdf) | [KiCad project](game-boy-zero-link-board.kicad_pro) · [Schematic](docs/schematic.pdf) | [KiCad project](AM3/game-boy-zero-link-board-am3.kicad_pro) · [Schematic](AM3/docs/schematic.pdf) |

Dimensions include the link fingers. Select any render to see it at full size. The repository root contains AM2. The [AM3 folder](AM3/README.md) contains the extended board and its assembly notes. The AM1 source links point to the original revision.

## Button wiring

### AM3 onboard switches

With USB-C on the left, the three switches run along the top edge from left to right. Each button connects its GPIO to ground when pressed.

| Left | Middle | Right |
|---|---|---|
| SW1 · GP4 · J4 pin 4 | SW2 · GP5 · J4 pin 5 | SW3 · GP6 · J4 pin 6 |

Enable the internal pull-ups and keep these pins configured as inputs. A press reads low. External buttons on the same pads work in parallel with the onboard switches. Button actions and debouncing depend on your firmware.

### AM2 and AM3 wire pads

With the RP2040-Zero facing you and USB on the left, read each row from left to right. Numbers on the board are GPIO numbers. All five **G** holes share ground.

| Wire pads | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| J4, upper | G | G | G | GP4 | GP5 | GP6 | GP7 | GP8 |
| J5, lower | G | G | GP29 | GP28 | GP27 | GP26 | GP15 | GP14 |

Solder wires directly into the 1.0 mm plated holes on 2.54 mm centers. No headers are required for J4 or J5. For three normally open buttons, for example, use GP4, GP5 and GP6 and the three G holes beside them. Connect each switch between one GPIO and ground. Configure those inputs with internal pull-ups in firmware so a press reads low. Button actions and debouncing are up to the firmware.

GP0–GP3 serve the link interface on all three versions. GP9–GP13 remain at the connector-facing end of U1 without additional wire pads.

## Link connections

Choose the connection that fits your cable.

- **J1** — GBA/GBC PCB edge connector
- **J2** — DMG PCB edge connector
- **J3** — Combined DMG/GBA/GBC/IDC footprint

GBVCC from pin 1 of the link cable powers the Game Boy side of the logic level converter, so that side follows the voltage supplied by the console.

## Components

| Reference | Part Number | Description |
|-|-|-|
| U1 | [RP2040-Zero](https://www.waveshare.com/wiki/RP2040-Zero) | Waveshare RP2040-Zero |
| U1* | [RP2040-Zero](https://www.aliexpress.com/item/1005005994987953.html) | AliExpress RP2040-Zero |
| U2 | [BOB-12009](https://www.sparkfun.com/products/12009) | Sparkfun Bi-Directional Logic Level Converter, clones are compatible |
| U2* | [BOB-12009](https://www.aliexpress.com/item/1005006068381598.html) |  AliExpress Bi-Directional Logic Level Converter|
| J1/J2 | [DMG-GBC-cable](https://www.aliexpress.com/item/1005004110251579.html) | AliExpress link cable suitable for DMG and GBC|
| J3 | [GBA_link](https://www.aliexpress.com/item/1005006181192248.html) | AliExpress GBA link port |
| SW1–SW3 | AM3 only · 3 × normally open tactile switches | Through-hole, 6 × 6 mm body, 4.3 mm tall, 6.5 × 4.5 mm lead spacing |

The starred rows list alternative suppliers. Equivalent parts with matching footprints can also be used.

## Ordering and assembly

1. Upload the Gerber ZIP for your [chosen version](#choose-a-version). Select a two-layer **1.2 mm** board. ENIG is recommended. Choose any solder mask and silkscreen colours.
2. For AM3, fit the three switches on the front as shown in the [assembly guide](AM3/README.md).
3. Solder headers to the RP2040-Zero and level shifter. A breadboard can help keep the headers straight.
4. Solder the RP2040-Zero to the front and the level shifter to the back. Trim excess pin length.
5. For external buttons on AM2 or AM3, solder the wires to J4 or J5.
6. Flash [compatible firmware](#compatibility), connect USB-C to your computer and plug the link cable into your Game Boy.

## Compatibility

The following firmware projects support the link adapter. Check your firmware for button support and GPIO assignments before using the AM2 or AM3 controls.

- https://github.com/stacksmashing/gb-link-firmware
- https://github.com/stacksmashing/gb-link-printer
- https://github.com/Lorenzooone/PokemonGB_Online_Trades
- https://github.com/dj505/GBPrinterEmu
- https://github.com/Squaresweets/GBPrinter-discord-bot
- https://github.com/KuestenKeks/pc-to-gb-printer
- https://github.com/PaulMDemers/poke-link

With some modification, it should be compatible with other firmware as well, such as:
- https://github.com/untoxa/pico-gb-printer

## References

This project is a fork of [agtbaskara’s Game Boy Pico Link Board](https://github.com/agtbaskara/game-boy-pico-link-board) and builds on [stacksmashing’s Game Boy link adapter](https://www.youtube.com/watch?v=KtHu693wE9o).

- Waveshare RP2040-Zero Footprint: https://files.waveshare.com/upload/f/f7/RP2040_Zero_stp.zip
- Logic Level Converter (BOB-12009) Footprint: https://www.snapeda.com/parts/BOB-12009/SparkFun%20Electronics/view-part/
- Gameboy Link Connector Footprint: https://github.com/Palmr/gb-link-cable
- Gameboy Link Port Footprint: https://github.com/Gekkio/gb-hardware
- 1.2mm PCB Thickness, based on: https://hackaday.io/project/12932-game-link-online/log/43999-received-the-breakout-boards
- Print your own DMG link cable plug: https://www.thingiverse.com/thing:4685189

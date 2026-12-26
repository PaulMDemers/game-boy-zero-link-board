# AM3 · Three onboard buttons

![AM3 front with USB on the left](docs/am3-front.png)

Open [AM3 in KiCad](game-boy-zero-link-board-am3.kicad_pro) with this directory beside the repository's shared `libraries` directory. [AM2](../README.md) remains the compact wire-only version.

AM3 adds 11 mm to the top edge with USB-C on the left. The outline spans 47.45 × 38 mm including the link fingers. The USB cable path, link connectors, mounting holes and both rows of wire pads retain their AM2 positions.

## Assembly and firmware

Fit three normally open momentary tactile switches on the front. The footprint is KiCad `Button_Switch_THT:SW_PUSH_6mm_H4.3mm`, with a 6 × 6 mm body, 4.3 mm height and four leads on a 6.5 × 4.5 mm pattern. Check the contact pairs on substitute switches. The two leads in each horizontal row should be common, with the upper row connected to ground.

| Position | Reference | Input | Shared wire pad |
|---|---|---|---|
| Left | SW1 | GP4 | J4 pin 4 |
| Middle | SW2 | GP5 | J4 pin 5 |
| Right | SW3 | GP6 | J4 pin 6 |

Enable internal pull-ups on these inputs. A press reads low. Debounce and assign actions in firmware. External switches wired to the corresponding J4 pads act in parallel. Keep these pins configured as inputs while the switches are fitted.

## Fabrication and checks

Use the [AM3 Gerber and drill archive](game-boy-zero-link-board-am3-gerbers.zip) for a **1.2 mm, two-layer** board. See the [schematic](docs/schematic.pdf) for wiring.

KiCad 10.0.9 reported zero configured DRC violations, unconnected pads or schematic parity issues. ERC reported zero errors and the existing J3 library-symbol mismatch warning. A separate thermal relief check reproduced AM2's six J3 findings. All 12 added plated holes match the switch footprints. No physical prototype has been tested.

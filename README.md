# sagewire

Interactive: https://harshabose.github.io/sagewire/

Avionics wiring and system architecture documentation for **Sage**, a 4+1 VTOL UAV.

This repository holds the wiring definitions (connections, cable specifications, bill of materials) and the system architecture diagram for Sage's avionics. The harness is written as YAML, one file per system, and rendered with WireViz into diagrams, a consolidated bill of materials and a wire list.

## Status

Work in progress. The harness is defined from the battery to the actuators, sensors and radios. Detailed design is still open in these areas:

- **High-current runs:** connectors, lugs and cable gauge from the battery to the PDB, through the motor booms, and from the ESCs to the motors.
- **ESCs:** voltage margin on a fully charged 12S pack, and capacitor count.
- **Voltage drop:** the radio, servo and LED supplies on the longer runs.
- **5G modems:** modem choice, antennas, and whether to power them from the Jetson or a dedicated BEC (see `harness/alternatives/`).
- **Connectors and CAN bus:** final pin maps, part numbers and termination, to be confirmed on the real parts.
- **Cable lengths:** placeholders until the layout analysis is done. The DShot rate follows from them.
- **Bench checks:** BEC output voltages, to be set and measured before the first power-up.

Each open item is tracked as a `TODO:` comment in the harness files. `grep -rn TODO harness/` lists them all.

## Detailed wiring (WireViz)

One YAML file per system in `harness/`. Render one with:

```
wireviz -f hpst -o build harness\power_system.yaml
```

Or use the helper, which renders everything (or just the named harnesses) into `build/`:

```
python scripts/render.py
python scripts/render.py power rf --open
```

### Actuators

The actuators are split into seven files:

| Part | Files | Contents |
|---|---|---|
| Motors, one per wing | `actuators_left_motors_system.yaml`, `actuators_right_motors_system.yaml` | Power chain, ESCs, motors, capacitors |
| Wing side, one per wing | `actuators_left_wing_system.yaml`, `actuators_right_wing_system.yaml` | DB-25 plug, servos, LEDs, ESC signal pads |
| Fuselage side, one per wing | `actuators_left_fuselage_system.yaml`, `actuators_right_fuselage_system.yaml` | DB-25 socket, UBEC ports, Cube AUX and MAIN, CAN splitter ports |
| Forward thrust | `actuators_frw_system.yaml` | Forward-thrust motor |

### Cellular

The cellular system is split into two files:

- `cellular_system.yaml`: Jetson power, camera and Cube TELEM2 link.
- `cellular_dongles_system.yaml`: the two 5G dongles on the Jetson USB jacks, powered from the Jetson for now.

### Alternatives

`harness/alternatives/` holds other designs for part of a harness, for comparison. Today that is `cellular_dongles_bec5v_system.yaml`, with the dongles powered from the 5 V UBEC.

Alternatives are rendered to `build/alternatives/` and listed under "Alternatives" on the Pages index, but they are not in the consolidated BOM or the wire list. Name an alternative after the file it replaces. If one is chosen, move it over the main file.

## Reports and GitHub Pages

`index.html` lists the BOM and the wire list first, then each harness.

```
python scripts/render.py                                  # harness pages and per-harness BOMs into build/
python scripts/make_bom.py                                # consolidated BOM: build/bom.html and build/sage_avionics_bom.csv
.venv/Scripts/python scripts/make_wire_list.py            # wire list: build/wire_list.html (and docs/wire_list.md)
python scripts/publish_pages.py --push                    # publish build/ to the gh-pages branch
```

- `make_bom.py` merges the BOM of every harness. Parts with the same description, manufacturer and MPN are added together.
- `make_wire_list.py` builds the wire list from all the harnesses. It needs PyYAML, so run it with the project venv. The wire comments are written in the script itself, so add a line there for each new cable.

## Requirements

- WireViz, with Graphviz on the PATH.
- PyYAML, for the wire list.

In pin lists, quote labels that YAML would read as booleans (`"NO"`, `"ON"`, `"Y"`).

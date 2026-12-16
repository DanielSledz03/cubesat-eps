# SilesiaSat-1 EPS

The Electrical Power System (EPS) is the power-management board design for the SilesiaSat-1 1U CubeSat laboratory demonstrator. It combines solar and service-input paths, battery charging and protection, current sensing, and switched 3.3 V distribution. An STM32L452CET6 supervises the design, with separate debug and CAN interfaces.

| Design block | Implementation in the schematic |
| --- | --- |
| Input and charging | Solar input, BQ24074 charging, and battery protection |
| Regulation and measurement | TPS63802 buck-boost regulation and INA226 current sensing |
| Load management | Separate `OBC_3V3_SW` and `CAMERA_3V3_SW` switches and a controlled `SOLAR_CTRL_3V3` rail |
| Control | STM32, CAN, SWD and UART debug |

Open the [KiCad project](hardware/kicad/eps_board_v2.kicad_pro). The [root schematic](hardware/kicad/eps_board_v2.kicad_sch) opens nine sheets, including the root. The [four-layer PCB](hardware/kicad/eps_board_v2.kicad_pcb) preserves the placement and partial routing. The [BOM](documentation/bom.csv) was exported from the schematic.

## Interfaces and design status

The J14 solar connector carries the solar power bus, ground, a switched 3.3 V rail and CAN. The StackBus exposes separate OBC and camera rails. The [integration notes](https://github.com/DanielSledz03/cubesat-obc/blob/main/documentation/system-interfaces.md) record the connector numbers and the pinout differences that must be resolved before stacking EPS and COMMS.

KiCad 10.0.6 opened the project and exported the BOM and netlist. ERC reported 2 errors and 22 warnings. PCB DRC reported 255 unconnected items along with clearance, silkscreen and other findings. This revision is a laboratory design snapshot with incomplete routing. Assembly and bench performance of this revision are unverified.

## Related repositories

- [OBC](https://github.com/DanielSledz03/cubesat-obc) develops and verifies the mission controller, imaging and bench ground station.
- [COMMS](https://github.com/DanielSledz03/cubesat-comms) contains the LoRa communications card schematic.
- [Solar PCB](https://github.com/DanielSledz03/cubesat-solar-pcb) contains the solar conversion and measurement design that interfaces with EPS J14.

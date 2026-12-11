# Exoskeleton Motor Controller

Jasmeh Singh's cost-reduced brushless motor controller design for a lower-limb exoskeleton research prototype. The design work covers an STSPIN32G4-based three-phase drive, custom schematic and PCB layout, current sensing, CAN communication, and prototype protection interfaces.

**Status: engineering prototype. Not approved for ordering or powered use.** This snapshot does not include deployable field-oriented-control firmware, establish a current or torque rating, or demonstrate safety on a person.

## Open the design

Use KiCad 10.0.5 with its standard symbol and footprint libraries installed. Open [MotorCostdown.kicad_pro](hardware/MotorCostdown.kicad_pro). The schematic, routed board, custom design rules, and project-local libraries are in the same folder. Keep these files and folders together. The local capacitor STEP file is a clearance placeholder, not a manufacturer model.

## Validation

On December 10, 2026 (Pacific time), KiCad 10.0.5 reported **0 schematic ERC violations, 0 PCB rule violations and 0 unconnected items**. The separate schematic-to-PCB parity check reported **18 warnings**: 17 U1 pads and one U5 pad have no-connect nets in the schematic that are not assigned on the PCB. Parity is not a clean pass. No physical testing was performed.

Still open: target firmware integration, switching and thermal measurements, and validation of stop and fault behavior. Procurement files, intermediate revisions, vendor archives and fabrication outputs are not included here.

## Credits

Project design: Jasmeh Singh. Standard KiCad symbols and footprints, including those embedded in the project files, come from the [KiCad libraries](https://www.kicad.org/libraries/), which have their own [license and exception](https://www.kicad.org/libraries/license/). Component names identify parts in the design; they do not indicate vendor endorsement.

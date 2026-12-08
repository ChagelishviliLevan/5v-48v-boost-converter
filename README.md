# 5 V to 48 V Boost Converter Study

A KiCad implementation of a DC boost converter for a 48 V phantom-power rail. The design uses an MC34063AP, a fused input, and two output connectors. J2 connects to the main boost rail. J3 adds a 33 µH inductor and a 220 µF capacitor for ripple filtering.

> **Design status.** The feedback divider targets approximately 50 V, while the MC34063AP’s internal switch has a 40 V absolute maximum. The switching stage needs review before this revision is built or powered. [MC34063A datasheet, maximum ratings](https://www.onsemi.com/download/data-sheet/pdf/mc34063a-d.pdf#page=2)

## 3D view

![KiCad 3D Viewer screenshot of the assembled 5 V to 48 V boost converter PCB](https://github.com/user-attachments/assets/bdaad620-7d36-43b4-8229-adaf3b3d23ad)

## PCB layout

![KiCad PCB layout for the 5 V to 48 V boost converter](https://github.com/user-attachments/assets/5e4f0793-5276-4be9-a3d2-1bbd2ec5616d)

## Schematic

![KiCad schematic for the 5 V to 48 V boost converter](https://github.com/user-attachments/assets/f104642b-f371-4745-8bef-4a4df168026b)

## Open in KiCad

Open the project with KiCad and its standard footprint libraries installed. The included project-local symbol library supplies the regulator symbol and its parent definition. [KiCad project](5V-48V.kicad_pro)

| File | Contents |
| --- | --- |
| [Schematic](5V-48V.kicad_sch) | Fused input, boost regulator, feedback divider, and output filter |
| [PCB layout](5V-48V.kicad_pcb) | Routed two-layer board |
| [Local symbols](this_proj_Library.kicad_sym) and [library table](sym-lib-table) | MC33063AP and MC34063AP definitions used by the project |

## Credits

- Reference circuit by Petre Petrov, published in *Electronics For You*. [5 V DC to 48 V DC converter for phantom power supplies](https://www.electronicsforu.com/electronics-projects/5v-48v-dc-converter-phantom-power-supplies)
- The local regulator symbols derive from the KiCad contributors’ `Regulator_Switching` library and retain the project’s pin placement changes. [KiCad symbol license](LICENSES/KiCad-symbols.md)

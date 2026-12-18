# Project Asclepius — Open-Source Desktop RCM Mechanism (v2.0)

Open-source Remote Center-of-Motion (RCM) surgical mechanism prototype featuring 3D CAD models, electrical reference designs, firmware, and build documentation.

![Project Asclepius v2.0 Preview](picture_001.png)

> **⚠️ High-Voltage / AC Safety Notice**
> The `Circuit-ac-reference/` folder is strictly for **non-executable reference only**. Working with 240V AC mains carries lethal shock, arc-flash, and fire hazards. Do not attempt DIY mains wiring—any real-world AC installation or testing must be performed and certified by a qualified, licensed electrician.

## Repository Structure

| Folder | Description |
| :--- | :--- |
| **`Cad/`** | Native SOLIDWORKS 3D parts and assembly files |
| **`Detail_drawing/`** | 2D engineering drawings and dimensional references |
| **`circuit-ltspice-kicad/`** | Low-voltage schematics, PCB layouts, and LTspice simulations |
| **`Circuit-ac-reference/`** | Non-executable AC mains reference notes (see safety notice above) |
| **`Firmware/`** | Microcontroller source code and motion-control configuration |
| **`Report/`** | Design reports, notes, and test documentation |
| **`Logs/`** | Optional raw test data and logs |

## Version Notes

- **v2.0 (Current):** Active development branch and default view on GitHub.
- **v1.x (Archived):** Earlier prototype snapshots kept locally / on the legacy `main` branch.

## License

This project is open-source under the MIT License.

<div align="center">

# Acoustic Localization of Drones in 2D Space

**Wired Multi-Channel Microphone Array System for TDOA Triangulation**

![Status](https://img.shields.io/badge/In_Development-00a6ff?style=for-the-badge)
\
![KiCad](https://img.shields.io/badge/KiCad-000000?style=for-the-badge&logo=kicad&logoColor=white)
![Autodesk](https://img.shields.io/badge/Autodesk-000000?style=for-the-badge&logo=autodesk&logoColor=white)
![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-000000?style=for-the-badge&logo=latex&logoColor=white)

</div>

## Motivation & Research Question

Small unmanned aerial vehicles (UAVs / drones) are often difficult to detect with conventional cameras or radar systems in darkness, fog, or NLOS (non-line-of-sight) environments, or in situations where passive detection without emitting easily detectable radio/radar signals is required. However, most drone rotors generate a distinctive acoustic signature.

**Research Question:**

> _"To what extent can a drone's 2D position be accurately determined using one or more custom-designed microphone-array PCBs via Time Difference of Arrival (TDOA) measurements, and what physical and signal-processing factors limit localization accuracy?"_

_(This project was inspired by a lecture from [Prof. Dr.-Ing. Götz Caspar Kappen](https://www.fh-muenster.de/de/eti/ueber-uns/personen/kappen/) from the Department of Electrical Engineering and Computer Science on acoustic localization at the FH Münster University of Applied Sciences Open Day.)_

## Conflict of Interest & Funding

The author declares no conflicts of interest. This project was developed independently as part of a high school research thesis (Facharbeit) without commercial sponsorship or external funding.

## License

This project uses a multi-licensing approach:

- **Software & Firmware** (`firmware/`, `software/`): [MIT License](LICENSE)
- **Hardware & CAD** (`hardware/`): [CERN-OHL-P v2](hardware/LICENSE-HARDWARE)
- **Documentation & Paper** (`docs/`): [CC BY 4.0](docs/LICENSE-DOCS)

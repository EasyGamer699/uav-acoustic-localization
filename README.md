![Status](https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge)
![Software License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Hardware License](https://img.shields.io/badge/Hardware%20License-CERN--OHL--P%20v2-orange?style=for-the-badge)
![Docs License](https://img.shields.io/badge/Docs%20License-CC%20BY%204.0-lightgrey?style=for-the-badge)

![KiCad](https://img.shields.io/badge/ECAD-KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white)
![Fusion 360](https://img.shields.io/badge/MCAD-Fusion%20360-FF6B00?style=flat-square&logo=autodesk&logoColor=white)
![Python](https://img.shields.io/badge/Signal%20Processing-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LaTeX](https://img.shields.io/badge/Paper-LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

# Acoustic Localization of Drones in Two-Dimensional Space

**Design, Implementation, and Evaluation of a Wired Multi-Channel Microphone Array System for TDOA Triangulation**

## Motivation & Research Question

Small unmanned aerial vehicles (UAVs / drones) are often difficult to detect with conventional cameras or radar systems in darkness, fog, or NLOS (non-line-of-sight) environments, or in situations where passive detection without emitting easily detectable radio/radar signals is required. However, most drone rotors generate a distinctive acoustic signature.

**Research Question:**

> _"To what extent can the 2D position of a drone be accurately determined using a star-wired system of three custom-designed microphone array PCBs via Time Difference of Arrival (TDOA) measurements, and which physical and signal-processing factors limit localization accuracy?"_

_(This project was inspired by a lecture from [Prof. Dr.-Ing. Götz Caspar Kappen](https://www.fh-muenster.de/de/eti/ueber-uns/personen/kappen/) from the Department of Electrical Engineering and Computer Science on acoustic localization at the FH Münster University of Applied Sciences Open Day.)_

## License

This project uses a multi-licensing approach:

- **Software & Firmware** (`firmware/`, `software/`): [MIT License](LICENSE)
- **Hardware & CAD** (`hardware/`): [CERN-OHL-P v2](hardware/LICENSE-HARDWARE)
- **Documentation & Paper** (`docs/`): [CC BY 4.0](docs/LICENSE-DOCS)

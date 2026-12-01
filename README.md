# Purely Analog Audio Voice-Over System

![Altium Designer](https://img.shields.io/badge/PCB-Altium%20Designer%20(4--Layer)-A5915F?style=flat-square)
![LTspice](https://img.shields.io/badge/Simulation-LTspice-2E7D32?style=flat-square)
![SolidWorks](https://img.shields.io/badge/Enclosure-SolidWorks%20%26%203D%20Printed-D32F2F?style=flat-square)
![Purely Analog](https://img.shields.io/badge/Architecture-Purely%20Analog-6A1B9A?style=flat-square)

Designed for Public Address (PA) applications, this purely analog 4-layer PCB audio voice-over system plays background music until the announcer presses a Push-To-Talk (PTT) button. Activating the switch smoothly suppresses the music and routes the amplified microphone signal to the speaker output, while releasing it restores background music playback—achieved entirely without microcontrollers or dedicated audio-switching ICs.

![Final Assembled Enclosure](images/enclosure_p2.jpg)

---

## Key Features & System Architecture

* **Low-Noise Pre-Amplifiers:** `NE5532`-based non-inverting music and microphone pre-amplifiers with DC-locked unity gain and active low-pass filtering (`15.9 kHz` roll-off).
* **Active Echo Suppression:** Phase-canceling differential stage (`NE5532`) that samples the speaker output (`SPEAKER_IN`) and subtracts acoustic bleed from the microphone path to prevent feedback howling.
* **Click-Free Priority Switching:** `2N3904` BJT control logic with a `100 ms` RC slew-rate ramp driving a series-shunt N-channel JFET (`2N5457` / `MMBF5457`) multiplexer for pop-free cross-fading.
* **Sziklai Class-AB Power Amplifier:** High-current compound Sziklai output stage (`NE5532` + `BC547`/`BC557` + `BD139`/`BD140`) with global feedback and Zobel compensation driving a 4 Ω / 8 Ω loudspeaker.
* **10-Segment LED VU Meter:** Active precision half-wave envelope follower (`NE5532` + `1N4148`) driving a 10-stage `LM324` comparator ladder and multicolor LED bar graph.
* **Power & Protection:** Dual power input via USB-C PD (`CH224K`) or `12 V` DC barrel jack, protected by an `SMAJ15A` TVS surge clamp, `AOD4185` high-side P-MOSFET reverse-polarity protection, and a buffered `+6 V` virtual ground (`VGND`).

---

## Circuit Schematic

![Complete System Schematic](images/schematic2.png)

---

## Fabricated PCB

| Top View and Bottom View |
| :---: | :---: |
| ![PCB Top View](images/pcb_p1.jpg) | ![PCB Bottom View](images/pcb_p2.jpg) |

---

## 2D 4-Layer PCB Layout

The board is implemented on a 4-layer stack-up (`Signal – GND – PWR – Signal`) to minimize ground loops, isolate high-current speaker return paths, and maintain a low analog noise floor.

| Layer 1: Top Signal Layer | Layer 2: Internal Ground (GND) Plane |
| :---: | :---: |
| ![Top Signal Layer](images/top.jpg) | ![Internal Ground Plane](images/GND.jpg) |

| Layer 3: Internal Power (PWR) Plane | Layer 4: Bottom Signal Layer |
| :---: | :---: |
| ![Internal Power Plane](images/PWR.jpg) | ![Bottom Signal Layer](images/bottom.jpg) |

---

## Final Enclosure & Hardware

| SolidWorks Two-Part Enclosure CAD | Fabricated & Assembled Unit |
| :---: | :---: |
| ![SolidWorks 3D Enclosure CAD](images/enclosure1.jpg) | ![Assembled 3D Printed Enclosure](images/enclosure_p.jpg) |

---

## Repository Structure

```text
├── hardware/
│   ├── altium/              # Altium Designer project (.PrjPcb, .SchDoc, .PcbDoc)
│   ├── fabrication/         # Gerber files, drill files, BOM, Pick-and-Place
│   └── schematics_pdf/      # Exported PDF schematics
├── simulation/
│   ├── ltspice/             # LTspice .asc files and component models
│   └── waveforms/           # Transient simulation plots (Music & Voice-Over modes)
├── enclosure/
│   ├── solidworks/          # SolidWorks .SLDPRT and .SLDASM CAD files
│   └── stl/                 # 3D-printable .stl files
├── docs/
│   ├── report_latex/        # LaTeX source files and figures
│   └── final_report.pdf     # Compiled project report
└── images/                  # Enclosure photos, schematics, and 2D/3D PCB renders
```

---

## Team Members — Team IoTrix

Developed by undergraduate students of the **Department of Electronic and Telecommunication Engineering (ENTC), University of Moratuwa**.

| Name | Primary Contributions | Links |
| :--- | :--- | :--- |
| **Kaluarachchi K. A. P. R.** | Analog circuit design, component selection, 4-layer PCB layout & routing | [GitHub](https://github.com/username) · [LinkedIn](https://linkedin.com/in/username) |
| **Sasmitha K. A. P.** | Initial circuit topology design, schematic capture, component selection | [GitHub](https://github.com/pasindusasmitha84) · [LinkedIn](https://linkedin.com/in/username) |
| **Kothalawala D. H.** | Theoretical analysis, filter/biasing calculations, SolidWorks enclosure design | [GitHub](https://github.com/username) · [LinkedIn](https://linkedin.com/in/username) |
| **Ranaweera R. K. M. D. T.** | End-to-end LTspice transient simulation, SolidWorks enclosure co-design | [GitHub](https://github.com/Dulshi04) · [LinkedIn](https://linkedin.com/in/username) |

*All team members contributed collaboratively to system ideation, breadboard prototyping, SMD/through-hole soldering, hardware debugging, acoustic testing, and technical documentation.*
# Arduino LiDAR Theremin Prototype

University multidisciplinary project report about the design of a digital musical instrument inspired by the Theremin. The prototype uses distance sensors to convert hand movements into control signals for sound parameters such as pitch and volume.

This repository is a cleaned portfolio version containing the compiled report and the LaTeX source used to document the project.

## Project Overview

The project explores the full design of an electronic instrument, from component selection and circuit design to software behavior, enclosure prototyping, and project-management analysis.

The prototype is based on:

- Arduino microcontroller logic.
- Two LiDAR distance sensors for hand-position detection.
- I2C communication and sensor address management.
- DAC output control for analog signal generation.
- LCD screen and rotary encoder for user interaction.
- 3D-printed and laser-cut enclosure design.

## What The Prototype Does

- Measures the user's hand distance with LiDAR sensors.
- Converts distance values into control signals.
- Uses DAC outputs to drive external audio/synthesizer behavior.
- Provides a menu-based interface through an LCD and rotary encoder.
- Integrates the electronics into a physical enclosure designed for usability.

## Technical Highlights

- Arduino/C++ programming principles: `setup()`, `loop()`, constants, global objects, and custom functions.
- I2C bus usage with multiple components.
- LiDAR initialization with separate sensor addresses to avoid I2C conflicts.
- Signal conversion through internal and external DAC outputs.
- Hardware prototyping with breadboard, protoboard, soldering, and enclosure integration.
- Mechanical design decisions involving PLA, MDF, 3D printing, and laser cutting.

## Repository Contents

```text
arduino-lidar-theremin-prototype/
├── docs/
│   └── report.pdf
├── report-source/
│   ├── main.tex
│   ├── sourceDEF.bib
│   ├── ULBreport.cls
│   ├── common/
│   ├── Pictures/
│   └── Table des matières/
├── README.md
└── .gitignore
```

## Report

The compiled report is available at `docs/report.pdf`.

The LaTeX source is available in `report-source/`. To rebuild the report, compile `report-source/main.tex` with a LaTeX distribution.

## Skills Demonstrated

- Embedded systems reasoning.
- Sensor integration and hardware communication.
- Prototype documentation.
- Technical writing in LaTeX.
- Team-based engineering project workflow.

## Notes

This repository focuses on the report and documentation of the prototype. LaTeX build artifacts, temporary files, and archives are excluded.

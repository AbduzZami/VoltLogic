# VoltLogic

A browser-based electrical circuit simulator in a single HTML file — no install, no build step.

Open `index.html` in a browser, or enable GitHub Pages (Settings → Pages → Deploy from branch → `main` / root) to host it.

## Features
- Sources (DC/AC voltage and current), resistors, capacitors, inductors, potentiometers
- Diode, Zener, Schottky and LED; switches, push buttons, fuses
- Voltmeter, ammeter and a 4-channel triggered oscilloscope
- Logic gates: AND, OR, NOT, NAND, NOR, XOR, XNOR
- Text, arrow and ± annotations; automatic or manual part names (E1, R1, …)
- Rectangle select, copy/paste, undo/redo, pan and zoom
- Export JSON or PNG (1x–20x); global font settings

Simulation uses Modified Nodal Analysis with Backward-Euler time stepping.

Prompted by [Abduz Zami](https://abduzzami.netlify.app/), developed by [Claude](https://claude.ai).

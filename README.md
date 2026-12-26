# Project ISL

Interactive engineering simulations and a browser-based ground control station for drone, boat, CanSat, and CubeSat experiments.

## Contents

### Drone and boat control notebook

[`Assignment_code.ipynb`](Assignment_code.ipynb) contains interactive assignments for:

- **PID attitude control:** Tune `Kp`, `Ki`, and `Kd` to control a drone altitude and observe the effect of wind disturbance.
- **Guidance and path tracking:** Tune guidance and damping gains to guide an autonomous boat along a sinusoidal path.

The notebook uses IPython widgets, Matplotlib, NumPy, and Matplotlib animations.

### CanSat/CubeSat ground control station

[`index.html`](index.html) is a self-contained browser dashboard for visualizing and managing CanSat or CubeSat telemetry. It includes:

- Live altitude, descent-rate, pressure, temperature, and battery graphs
- GPS tracking with an interactive Leaflet map
- A 3D orientation visualization
- A four-digit fault monitor
- Mission-control commands
- Built-in simulated telemetry
- CSV and graph export
- Camera-stream support
- Web Serial API support for compatible microcontrollers

The external map, charting, and 3D libraries are loaded from CDNs, so an internet connection is required for those features.

### Project reports

The reports are available in [`report/`](report/):

- [`project1.pdf`](report/project1.pdf)
- [`project2.pdf`](report/project2.pdf)
- [`project3.pdf`](report/project3.pdf)

## Requirements

### Python notebook

- Python 3
- Jupyter Notebook or JupyterLab
- `numpy`
- `matplotlib`
- `ipywidgets`
- `IPython`

Install the Python dependencies:

```bash
python -m pip install jupyterlab numpy matplotlib ipywidgets
```

### Ground control station

Open [`index.html`](index.html) directly in Google Chrome or Microsoft Edge, or serve the repository locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Getting started

### Run the notebook

```bash
jupyter lab
```

Open `Assignment_code.ipynb`, select a Python 3 kernel, and run the cells in order.

### Run the ground control station

1. Start from `localhost` or a local HTTPS server.
2. Open `index.html` in the browser.
3. Select **Start Simulation** to generate and display telemetry.
4. Use **Connect Hardware** to select a serial device. The station opens the selected port at `9600` baud.
5. Allow camera access when prompted to enable the live camera stream.

## Hardware notes

The Web Serial API requires Google Chrome or Microsoft Edge and a secure context. Hardware input is received from the serial port at `9600` baud and currently logged to the browser console. A microcontroller should send comma-separated telemetry values through the serial stream; update `connectSerial()` in `index.html` to parse and process the payload format used by your hardware.

## Repository structure

```text
project_ISL/
├── Assignment_code.ipynb  # Interactive drone and boat simulations
├── index.html             # CanSat/CubeSat ground control station
├── report/
│   ├── project1.pdf
│   ├── project2.pdf
│   └── project3.pdf
└── README.md
```

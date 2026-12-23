# Project ISL

Interactive engineering simulations and a browser-based ground control station for drone and satellite control experiments.

## Contents

### Drone and boat control notebook

`Assignment_code.ipynb` includes two interactive assignments:

- **PID attitude control:** Tune `Kp`, `Ki`, and `Kd` to control a drone altitude and observe the effect of wind disturbance.
- **Guidance and path tracking:** Tune guidance and damping gains to guide an autonomous boat along a sinusoidal path.

The notebook uses IPython widgets, Matplotlib, NumPy, and Matplotlib animations.

### CanSat/CubeSat ground control station

`cansatsoftware.html` provides a single-page telemetry dashboard with:

- Live altitude, descent, pressure, temperature, and battery graphs
- GPS tracking on an interactive map
- A 3D orientation view
- Fault-monitor indicators and mission controls
- Built-in simulated telemetry
- CSV and graph export
- Camera-stream support
- Web Serial API support for a microcontroller connection

The external map, charting, and 3D libraries are loaded from CDNs, so an internet connection is required.

### Reports

- `project1report.pdf`
- `project2report.pdf`
- `project3report.pdf`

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

Enable Jupyter widgets if prompted:

```bash
jupyter lab
```

Open `Assignment_code.ipynb`, start a Python 3 kernel, and run the cells in order.

### Ground control station

Open `cansatsoftware.html` in **Google Chrome** or **Microsoft Edge**.

For the full experience:

1. Start from `localhost` or a local HTTPS server:

   ```bash
   python -m http.server 8000
   ```

2. Visit `http://localhost:8000/cansatsoftware.html`.
3. Select **Start Simulation** to use generated telemetry.
4. Use **Connect Hardware** to select a serial device. The station opens the selected port at `9600` baud.
5. Allow camera access when prompted to enable the live camera stream.

Web Serial requires a supported browser and a secure context. Hardware data is read over serial and currently logged to the browser console.

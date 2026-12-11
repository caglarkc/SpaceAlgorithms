# SpaceAlgorithms

A collection of Python Jupyter notebooks and asteroid orbital datasets for solving Kepler's equation, propagating minor-planet positions in 3D ecliptic coordinates, and visualizing Solar System ephemerides.

## Features

- **Keplerian Orbit Solver & Epoch Propagation (`ai_planet/data_filet.ipynb`)**:
  - Solves Kepler's equation ($M = E - e \sin E$) using Newton-Raphson iteration.
  - Converts perifocal coordinates $(x', y')$ into 3D heliocentric ecliptic coordinates $(x, y, z)$ in Astronomical Units (AU).
  - Propagates mean anomaly $M$ using daily mean motion $n$ to target dates (e.g., `20260101`) across 10,000 asteroid records.
- **Ephemeris & Solar System Visualization (`ai_planet/animated_planets.ipynb`)**:
  - Queries Earth-relative Right Ascension (RA), Declination (DEC), and distance for the Sun and eight Solar System planets using `skyfield` (`de421.bsp`).
  - Generates 2D RA/DEC sky plots and 3D spatial views of the Solar System alongside nearby star systems (Alpha Centauri, Barnard's Star, Luyten's Star, Proxima Centauri).
  - Documents and parses Minor Planet Center (`MPCORB.DAT`) orbital element columns.
- **Orbital Datasets**:
  - Includes a 499-entry `MPCORB.DAT` sample and 10,000-row CSV datasets covering raw orbital elements, epoch positions, propagated coordinates, and predicted-vs-true coordinate comparisons.

## Tech Stack

- **Language & Environment**: Python 3, Jupyter Notebook
- **Libraries**: `numpy`, `pandas`, `matplotlib`, `skyfield` (JPL `de421.bsp` ephemeris), and Python standard library (`math`, `csv`, `datetime`, `os`)

## Project Structure

```text
SpaceAlgorithms/
├── .gitattributes
└── ai_planet/
    ├── animated_planets.ipynb       # Skyfield ephemeris plots, 2D/3D visualizations, and MPCORB field notes
    ├── data_filet.ipynb             # Kepler solver, ecliptic coordinate transforms, and CSV batch pipeline
    ├── MPCORB.DAT                   # Sample Minor Planet Center orbital catalog (499 records)
    ├── first_10k.csv                # 10,000 orbital element rows (m, peri, node, incl, e, n, a, date)
    ├── 10k_epoch.csv                # Orbital elements with computed epoch (x, y, z) coordinates in AU
    ├── 10k_20260101.csv             # Propagated (x, y, z) coordinates at target date 20260101
    └── comparison_results_fixed.csv # Predicted vs. true 3D coordinates (x_pred..z_true)
```

## Getting Started

1. Clone the repository and navigate to the `ai_planet` directory:
   ```bash
   git clone https://github.com/caglarkc/SpaceAlgorithms.git
   cd SpaceAlgorithms/ai_planet
   ```

2. Install the required Python packages:
   ```bash
   pip install jupyter numpy pandas matplotlib skyfield
   ```

3. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

### Notes on Running the Notebooks

- **`animated_planets.ipynb`**: Cell 2 (`MPCORB.DAT` reader) uses a local Windows file path (`file_path`); update it to `"MPCORB.DAT"` to read the bundled sample file. The Skyfield cells automatically download `de421.bsp` on first execution.
- **`data_filet.ipynb`**: Cells 1–2 reference `data_file/data.csv` and `data_file/output_positions.csv` (not tracked in the repository). Cells 3–6 run directly against the included `first_10k.csv` dataset and standalone orbital element values.

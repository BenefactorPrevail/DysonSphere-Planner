# DysonSphere‑Planner

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-d97706?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0284c7?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0d9488?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-b45309?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

DysonSphere‑Planner is a comprehensive, open‑source tool for designing, visualising, and analysing large‑scale orbital megastructures. Whether you are an astrophysics researcher, a game developer, or an enthusiast exploring the limits of energy capture, this repository gives you everything you need to model a Dyson sphere, calculate power budgets, optimise orbital configurations, and export detailed reports. The project is written in Python 3.11+, uses NumPy and Matplotlib for heavy numerical work, and relies on a lightweight web‑based front‑end powered by Streamlit for interactive exploration.

> **Why DysonSphere‑Planner?**
> The concept of a Dyson sphere has fascinated scientists and science‑fiction writers for decades. Existing tools are either highly specialised (e.g., NASA’s Solar Orbiter simulation suite) or lack the flexibility to model custom geometries and energy flows. DysonSphere‑Planner fills that gap by combining a robust physics engine, an intuitive UI, and a flexible plugin architecture that lets you extend the core with your own calculations or visualisations.

---

## Overview

At its core, DysonSphere‑Planner implements a modular architecture that separates *physics*, *data*, and *presentation* layers. The physics engine handles all calculations related to orbital mechanics, radiative transfer, and power generation. The data layer stores user‑defined parameters in JSON/YAML files, allowing you to version‑control and share designs. The presentation layer is a Streamlit application that renders interactive plots, 3‑D models (via PyVista), and downloadable PDFs.

The main workflow is:

1. **Define a design** – create a configuration file that specifies the number of shells, their radii, materials, and orbital parameters.
2. **Run the engine** – the CLI or the web interface triggers the physics engine to compute orbital stability, power budgets, thermal loads, and structural stresses.
3. **Analyse results** – the UI displays real‑time plots, heatmaps, and a 3‑D rendering of the sphere, and allows you to tweak parameters on the fly.
4. **Export** – you can generate a PDF report, a CSV data dump, or a 3‑D model in STL/OBJ format for further processing in CAD tools.

The tool is built with reproducibility in mind: every simulation can be re‑run exactly the same way using the same configuration file, and the results are stored in a hidden `.dys` directory for audit trails.

---

## Key Features

- **Multi‑Shell Support** – model concentric spheres, toroidal rings, or hybrid configurations.
- **Material Library** – a curated list of candidate materials (e.g., graphene, carbon‑nanotube composites, titanium alloys) with thermal, mechanical, and optical properties.
- **Orbital Mechanics Engine** – integrates Keplerian dynamics, solar radiation pressure, and perturbations from planetary bodies.
- **Power Budget Calculator** – estimates solar flux, conversion efficiency, and total power output for each shell.
- **Thermal Analysis** – solves 1‑D heat transfer equations to predict surface temperature distributions.
- **Structural Stress Analysis** – uses simplified thin‑shell theory to compute tensile stresses under solar radiation pressure.
- **Interactive Visualisation** – 3‑D rendering with PyVista, heatmaps, and time‑series plots.
- **Plugin Architecture** – add new modules (e.g., economic cost models, AI optimisation, alternative energy sources) without modifying core code.
- **CLI & Web UI** – choose the interface that best fits your workflow; the CLI is great for batch processing, while the web UI is perfect for exploratory design.
- **Export Formats** – PDF reports, CSV data, STL/OBJ 3‑D models, and JSON configuration snapshots.
- **Unit‑Test Suite** – 90 %+ coverage with PyTest ensures reliability across versions.
- **Documentation & Tutorials** – comprehensive guides, example notebooks, and a growing community wiki.

---

## Configuration

All simulation parameters are stored in a single YAML file (default name `design.yaml`). The file is divided into four main sections:

1. **General** – metadata and global settings.
2. **Shells** – list of concentric shells with their properties.
3. **Materials** – optional overrides for material properties.
4. **Simulation** – runtime options (time step, duration, solver precision).

Below is a minimal example that you can copy into `design.yaml`:

```yaml
general:
 name: "Prototype Dyson Sphere"
 description: "A baseline 10‑shell design around a G2V star."
 author: "Alexandra Lee"
 version: "1.0"

shells:
 - id: 1
    radius: 0.5  # AU
    thickness: 100  # meters
    material: "graphene"
    efficiency: 0.85
 - id: 2
    radius: 1.0
    thickness: 200
    material: "titanium"
    efficiency: 0.80
 # add more shells as needed

materials:
 graphene:
    density: 2260  # kg/m^3
    thermal_conductivity: 5000  # W/m/K
    tensile_strength: 130000  # MPa
    solar_absorbance: 0.1
    emissivity: 0.05
 titanium:
    density: 4500
    thermal_conductivity: 22
    tensile_strength: 900
    solar_absorbance: 0.3
    emissivity: 0.15

simulation:
 time_step: 3600 # seconds
 duration: 86400 # seconds (1 day)
 solver_precision: 1e-6
 output_directory: "./results"
```

### Parameter Descriptions

| Section | Parameter | Type | Description |
|---------|-----------|------|-------------|
| `general` | `name` | string | A friendly name for the design. |
| | `description` | string | One‑sentence summary. |
| | `author` | string | Your name or organization. |
| | `version` | string | Semantic versioning for the configuration. |
| `shells` | `id` | integer | Unique identifier. |
| | `radius` | float | Distance from the star center in astronomical units (AU). |
| | `thickness` | integer | Physical thickness in meters. |
| | `material` | string | Key to the `materials` section. |
| | `efficiency` | float | Solar‑to‑electric conversion efficiency (0‑1). |
| `materials` | `density` | float | kg/m³ |
| | `thermal_conductivity` | float | W/m/K |
| | `tensile_strength` | float | MPa |
| | `solar_absorbance` | float | Absorbed fraction of incident solar flux. |
| | `emissivity` | float | Thermal emissivity (0‑1). |
| `simulation` | `time_step` | integer | Integration step in seconds. |
| | `duration` | integer | Total simulation time in seconds. |
| | `solver_precision` | float | Convergence tolerance. |
| | `output_directory` | string | Path for result files. |

> **Tip:** The `materials` section can be omitted if you use the defaults shipped with the package. You can also override specific properties for a single shell by adding a `material_overrides` key under that shell.

---

## Usage

DysonSphere‑Planner can be run from the command line or through the web interface. Below are step‑by‑step instructions for both workflows.

### 1. Install the Package

```bash
# Create a clean virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate # Windows: .venv\Scripts\activate

# Install the package and its dependencies
pip install git+https://github.com/your-org/DysonSphere-Planner.git
```

### 2. Prepare a Design File

Create a `design.yaml` file in your project folder using the template above. Feel free to tweak the values to explore different scenarios.

### 3. Run the CLI

```bash
# Basic simulation
dysplan simulate design.yaml

# View progress in the terminal
# Results will be stored in ./results by default
```

You can also specify an alternative output directory:

```bash
dysplan simulate design.yaml --output ./my_results
```

### 4. Launch the Web UI

```bash
dysplan ui
```

This will open a local Streamlit server (default: `http://localhost:8501`). The UI offers the following panels:

- **Configuration** – upload a YAML file, edit values in‑place, and preview the JSON snapshot.
- **Simulation Control** – start, pause, and restart simulations; adjust time step on the fly.
- **Results Viewer** – interactive 3‑D plot, heat‑maps of temperature, power curves, and structural stress plots.
- **Export** – download PDF, CSV, or 3‑D model files.

### 5. Batch Processing

If you need to run many configurations, the CLI supports looping over a directory:

```bash
dysplan batch ./configs/*.yaml --output ./batch_results
```

The `batch` command will create a sub‑folder for each configuration and store its results separately.

---

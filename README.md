# SHM OMA Mini Demo

A compact Python demonstrator for **Structural Health Monitoring (SHM)** using a reduced-order structural dynamics model.

The demo shows the complete SHM logic:

```text
Healthy tower-like dynamic model
        ↓
Simulated output-only vibration data
        ↓
FDD-style Operational Modal Analysis
        ↓
Frequency-shift based degradation detection
        ↓
Stiffness-parameter model updating
        ↓
Simple virtual sensing using modal expansion
```

## Why this project exists

This is a small portfolio project for roles involving:

- Structural dynamics
- Operational modal analysis
- Structural health monitoring
- Digital twins
- Finite-element / reduced-order model updating
- Python-based engineering tool development

The model is intentionally simple: a 3-degree-of-freedom tower-like shear model.  
Each degree of freedom represents a sensor level:

```text
DOF 1: lower tower
DOF 2: mid tower
DOF 3: top tower / nacelle level
```

## Technical methods included

- Mass-stiffness-damping structural model
- Generalized eigenvalue analysis
- Synthetic ambient vibration response
- Welch / cross-spectral density estimation
- FDD-style singular value decomposition of the spectral density matrix
- Peak picking for modal frequency identification
- Modal Assurance Criterion
- Frequency-based stiffness updating
- Simple virtual sensing by modal expansion

## Run

```bash
pip install -r requirements.txt
python oma_shm_demo.py
```

The script creates figures and CSV result tables in:

```text
figures/
outputs/
```

## Main outputs

- `figures/fdd_singular_values.png`
- `figures/mode_shapes.png`
- `figures/virtual_sensing.png`
- `outputs/modal_results.csv`
- `outputs/model_updating_summary.csv`

## Resume bullet

```latex
\resumeItem{Built a compact Python SHM demonstrator using synthetic vibration data, FDD-style operational modal analysis, MAC-based mode comparison, frequency-shift tracking, and stiffness-parameter updating for digital-twin-style condition assessment.}
```

## Honest scope

This is not a full offshore wind turbine model.  
It is a focused technical demonstrator of the core workflow used in SHM and digital-twin model updating.

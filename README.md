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

* Structural dynamics
* Operational modal analysis
* Structural health monitoring
* Digital twins
* Finite-element / reduced-order model updating
* Python-based engineering tool development

The model is intentionally simple: a 3-degree-of-freedom tower-like shear model.  
Each degree of freedom represents a sensor level:

```text
DOF 1: lower tower
DOF 2: mid tower
DOF 3: top tower / nacelle level
```

## Technical methods included

* Mass-stiffness-damping structural model
* Generalized eigenvalue analysis
* Synthetic ambient vibration response
* Welch / cross-spectral density estimation
* FDD-style singular value decomposition of the spectral density matrix
* Peak picking for modal frequency identification
* Modal Assurance Criterion
* Frequency-based stiffness updating
* Simple virtual sensing by modal expansion

## Run

```bash
pip install -r requirements.txt
python oma\_shm\_demo.py
```

The script creates figures and CSV result tables in:

```text
figures/
outputs/
```

## Main outputs

* `figures/fdd\_singular\_values.png`
* `figures/mode\_shapes.png`
* `figures/virtual\_sensing.png`
* `outputs/modal\_results.csv`
* `outputs/model\_updating\_summary.csv`

## 


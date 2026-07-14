# Electrostatics Experiment: Millikan Oil Drop Simulation & Analysis

This repository contains a Python-based data simulation and analysis workflow for the **Millikan Oil Drop Experiment** (Electrostatics). The project processes simulated or experimental droplet rise/fall time trials, calculates individual droplet charges, estimates the fundamental elementary charge ($e$), and generates publication-quality visualizations.

## Features

* **Droplet Analysis:** Calculates droplet radii ($a$) and individual charges ($q$) using viscosity, density, gravity, and electric field parameters.
* **Elementary Charge Estimation:** Identifies and isolates successive charge differences ($\Delta q$) to estimate the value of $e$.
* **Dual-Axis Visualization:** Generates dual $y$-axis plots matching academic reference styles, mapping absolute charges ($|q|$) and successive charge differences ($\Delta q$) against the experimental index.

## Sample Visualizations

The script generates a dual-axis plot to clearly demonstrate charge quantization:
- **Left axis (Blue):** Sorted absolute charge values $|q|$.
- **Right axis (Orange/Red):** Successive charge differences $\Delta q$, highlighting the discrete step-sizes of the quantized charges.

## Physical Constants & Formulae

The physical parameters used in this simulation include:
* **Air Viscosity ($\eta$):** $1.859 \times 10^{-5} \text{ kg/m}\cdot\text{s}$
* **Oil Density ($\rho_{\text{oil}}$):** $917.3 \text{ kg/m}^3$
* **Air Density ($\rho_{\text{air}}$):** $1.17 \text{ kg/m}^3$
* **Plate Distance ($d$):** $11.09 \text{ mm}$
* **Electric Field ($E$):** $-322.1 \text{ kV/m}$ (downward)

The droplet radius ($a$) and charge ($q$) are determined using:
$$a = \sqrt{\frac{9 \eta d}{2 (\rho_{\text{oil}} - \rho_{\text{air}}) g t_g}}$$

$$q = \left(\frac{6 \pi \eta a d}{E}\right) \left(\frac{1}{t_g} + \frac{1}{t_e}\right)$$

Where $t_g$ is the fall time under gravity and $t_e$ is the rise time under the electric field.

## Setup & Usage

### Prerequisites
Make sure you have Python installed along with the following libraries:
```bash
pip install numpy matplotlib

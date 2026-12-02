# Chemical-Reactor-Simulation-Optimisation
## Project Overview
A MATLAB-based chemical engineering project investigating the performance and optimisation of a Continuous Stirred-Tank Reactor (CSTR) operating under steady-state conditions with first-order irreversible reaction kinetics.

The project combines mathematical modelling, reaction kinetics, parametric analysis, constrained optimisation and sensitivity analysis.

## Project Objectives

- Develop a mathematical model of an ideal CSTR.
- Investigate the effect of residence time on conversion.
- Analyse temeperature-dependent reaction kinetics.
- Identify operating conditions achieving at least 90% conversion.
- Investigate sensitivity to kinetic parameters.
- Implement mathematical verification checks.

  ## Reactor Model

  The reaction considered is:

  A → B

The model assumes ideal mixing, steady-state operation, constant fluid properties and first-order irreversible reaction kinetics.

### Initial Reactor Parameters

| Parameter | Value |
|---|---:|
| Reactor volume | 100 L |
| Volumetric flow rate | 10 L/min |
| Inlet concentration | 2 mol/L |
| Reference rate constant | 0.3 min⁻¹ |
| Activation energy | 50 kJ/mol |
| Reference temperature | 300 K |

### Governing Equations

Residence time:

$$\tau = \frac{V}{Q}$$

CSTR conversion:

$$X = \frac{k\tau}{1+k\tau}$$

Temperature-dependent reaction rate constant:

$$k(T)=k_{ref}\exp\left[\frac{E_a}{R}\left(\frac{1}{T_{ref}}-\frac{1}{T}\right)\right]$$

## Initial Simulation Results

| Parameter | Result |
|---|---:|
| Residence time | 10 min |
| Reactant conversion | 75% |
| Outlet concentration | 0.50 mol/L |

## Results and Visualisations

### 1. Effect of Residence Time

![Residence Time Conversion](residence_time_conversion.png)

Increasing residence time improves reactant conversion, although diminishing returns occur at longer residence times.

### 2. Effect of Temperature

![Temperature Conversion](temperature_conversion.png)

Increasing temperature increases the reaction rate constant according to the Arrhenius equation, resulting in higher conversion.

### 3. Reactor Optimisation

![Reactor Optimisation](reactor_optimisation.png)

A grid-search optimisation evaluates 5,959 combinations of temperature and residence time to identify operating conditions satisfying a minimum conversion requirement of 90%.

The illustrative objective function is:

$$J=2\tau+0.05(T-280)^2$$

The objective balances residence time and temperature penalties. Its coefficients are assumed for demonstration purposes and do not represent actual industrial costs.

### 4. Sensitivity Analysis

![Activation Energy Sensitivity](activation_energy_sensitivity.png)

Sensitivity analysis investigates how variations in activation energy influence reactor conversion across a range of operating temperatures.

The model also includes calculations investigating variations in the reference reaction rate constant.

## Model Verification

Mathematical verification checks are included to assess:

- Agreement with analytical calculations.
- Physically meaningful conversion limits.
- Satisfaction of optimisation constraints.
- Numerical consistency.

Experimental validation is outside the scope of this project.

## Tools and Skills

- MATLAB
- Chemical reaction engineering
- Mathematical modelling
- Arrhenius kinetics
- Constrained optimisation
- Sensitivity analysis
- Numerical verification
- Engineering data visualisation
- Technical documentation

## How to Run

1. Download the MATLAB script.
2. Open the file in MATLAB or MATLAB Online.
3. Run the simulation.
4. Review the calculated results and generated figures.

## Limitations and Future Improvements

The model assumes ideal, isothermal and steady-state operation.

Potential future developments include:

- Dynamic reactor modelling.
- Non-isothermal reactor simulation.
- Energy balances and heat transfer.
- Experimental validation.
- Comparison with plug flow reactors.
- Detailed economic optimisation.

## Author

Jones Jose

Chemical Engineering Student  
Queen's University Belfast
## Licence

This project is available under the MIT License.

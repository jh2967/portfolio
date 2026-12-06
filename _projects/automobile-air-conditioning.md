---
layout: project
title: Automobile Air-Conditioning Refrigerant Conversion
description: Thermodynamic analysis of converting an R-134a automotive refrigeration cycle to R-1234yf.
permalink: /projects/automobile-air-conditioning/
technologies: [Thermodynamics, Refrigeration Cycles, Engineering Analysis]
featured: true
image: "https://jh2967.github.io/portfolio/assets/images/Automobile%20AC%20Project/flow-diagram.jpg"
imagealt: Vapor-compression refrigeration cycle diagram
---

## Project Overview

### Objective

This project investigates the conversion of an automotive vapor-compression air-conditioning system from R-134a to R-1234yf refrigerant. The objective is to maintain the original system's cooling capacity and operating temperatures while evaluating how the refrigerant change affects operating pressures, compressor requirements, energy consumption, and overall system efficiency.

The analysis uses refrigerant-specific thermodynamic property tables, steady-flow energy balances, and compressor isentropic efficiency to evaluate the redesigned system.

### System Description

The air-conditioning system consists of four primary components:

1. **Compressor (1 → 2):** Raises the refrigerant pressure and temperature through mechanical work input.
2. **Condenser (2 → 3):** Rejects heat to the surroundings, producing saturated liquid refrigerant.
3. **Expansion Valve (3 → 4):** Reduces the refrigerant pressure through an isenthalpic throttling process.
4. **Evaporator (4 → 1):** Absorbs heat from the vehicle interior, vaporizing the refrigerant before it returns to the compressor.

The system is evaluated using the same evaporator and condenser temperatures for both refrigerants to isolate the thermodynamic effects of the conversion.

### Design Requirements

| Parameter | Design Value |
|---|---|
| Required cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5°C |
| Condenser saturation temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet condition | Saturated vapor |
| Condenser outlet condition | Saturated liquid |
| Expansion process | Isenthalpic |

### Modeling Assumptions

- Steady-state operation throughout the refrigeration cycle.
- Negligible pressure losses in heat exchangers and connecting lines.
- Zero suction superheat at the compressor inlet.
- Zero liquid subcooling at the condenser outlet.
- Negligible kinetic and potential energy changes.
- Identical compressor isentropic efficiencies for both refrigerants.
- Refrigerant properties obtained from the supplied R-134a and R-1234yf thermodynamic tables.

### Refrigeration Cycle Diagram

The following schematic illustrates the four principal components, refrigerant flow direction, heat-transfer interactions, and compressor work input.

![Automotive Refrigeration Cycle]({{ '/assets/images/Automobile%20AC%20Project/flow-diagram.jpg' | relative_url }})

The state numbering is used consistently throughout the calculations and performance comparisons.


## Thermodynamic State Analysis

### Operating Pressures

Using the R-1234yf saturated-temperature table:

- Evaporator: P₁ = P₄ = 3.73075 bar at 5°C
- Condenser: P₂ = P₃ = 13.023 bar at 50°C

**Compressor pressure ratio:**

$$
r_p = \frac{P_2}{P_1} = \frac{13.023}{3.73075} = 3.491
$$

The R-134a baseline pressure ratio is 3.637, representing approximately a 4.0% reduction.

### Thermodynamic State Properties

| State | Description | Pressure (bar) | Temperature | Enthalpy (kJ/kg) |
|---|---|---:|---|---:|
| 1 | Saturated vapor | 3.73075 | 5°C | 366.52 |
| 2s | Isentropic compressor outlet, two-phase mixture | 13.023 | 50°C | 388.59 |
| 2 | Actual compressor outlet, superheated vapor | 13.023 | Superheated | 395.95 |
| 3 | Saturated liquid | 13.023 | 50°C | 269.85 |
| 4 | Two-phase mixture | 3.73075 | 5°C | 269.85 |

Additional properties at State 1:

- Entropy: s₁ = 1.5987 kJ/(kg·K)
- Specific volume: v₁ = 0.048235 m³/kg

### Expansion Valve (State 4)

The expansion process is isenthalpic:

$$
h_4 = h_3 = 269.85 \text{ kJ/kg}
$$

Using saturated properties at 5°C:

$$
x_4 = \frac{h_4-h_f}{h_g-h_f}
$$

$$
x_4 = \frac{269.85-218.8857}{366.52-218.8857}
= 0.3452
$$

The refrigerant exits the expansion valve as a mixture containing **34.52% vapor by mass**.

### Isentropic Compressor Outlet (State 2s)

For isentropic compression:

$$
s_{2s} = s_1 = 1.5987 \ \mathrm{kJ/(kg \cdot K)}
$$

At 50°C, the saturation-table properties are:

- s_f = 1.2312 kJ/(kg·K)
- s_g = 1.6092 kJ/(kg·K)
- h_f = 269.85 kJ/kg
- h_g = 391.98 kJ/kg

Since s_f < s₂s < s_g, the ideal outlet is inside the saturation dome.

$$
x_{2s} = \frac{1.5987-1.2312}{1.6092-1.2312}
= 0.9722
$$

$$
h_{2s} = h_f+x_{2s}(h_g-h_f)
$$

$$
h_{2s}=269.85+0.9722(391.98-269.85)
=388.59\text{ kJ/kg}
$$

### Actual Compressor Outlet (State 2)

Using the specified 75% isentropic efficiency:

$$
\eta_c = \frac{h_{2s}-h_1}{h_2-h_1}
$$

$$
h_2 = 366.52+\frac{388.59-366.52}{0.75}
$$

$$
\boxed{h_2 = 395.95\text{ kJ/kg}}
$$

The actual outlet enthalpy is greater than the isentropic outlet enthalpy due to compressor irreversibilities.

All saturation properties used above are available directly at the specified temperatures; no temperature interpolation was required.


## System Performance

The redesigned system must provide the same 6.50 kW cooling capacity as the original R-134a system.

### Refrigeration Effect

The heat absorbed per kilogram of refrigerant is:

$$
q_e = h_1-h_4
$$

$$
q_e = 366.52-269.85 = \boxed{96.67\ \mathrm{kJ/kg}}
$$

### Refrigerant Mass Flow Rate

Using the required evaporator cooling capacity:

$$
\dot{m}=\frac{\dot{Q}_e}{q_e}
$$

$$
\dot{m}=\frac{6.50}{96.67}
=\boxed{0.06724\ \mathrm{kg/s}}
$$

### Compressor Power

The compressor power input is calculated from the steady-flow energy balance:

$$
\dot{W}_c=\dot{m}(h_2-h_1)
$$

$$
\dot{W}_c=0.06724(395.95-366.52)
=\boxed{1.979\ \mathrm{kW}}
$$

### Coefficient of Performance

The cooling COP is the ratio of cooling capacity to compressor power:

$$
COP_R=\frac{\dot{Q}_e}{\dot{W}_c}
$$

$$
COP_R=\frac{6.50}{1.979}
=\boxed{3.285}
$$

### Condenser Heat Rejection

From the overall cycle energy balance:

$$
\dot{Q}_c=\dot{Q}_e+\dot{W}_c
$$

$$
\dot{Q}_c=6.50+1.979
=\boxed{8.479\ \mathrm{kW}}
$$

### Compressor Inlet Volumetric Flow Rate

The inlet volumetric flow rate determines the required compressor displacement at a specified speed and volumetric efficiency.

$$
\dot{V}_1=\dot{m}v_1
$$

$$
\dot{V}_1=0.06724(0.048235)(3600)
=\boxed{11.68\ \mathrm{m^3/h}}
$$

### Performance Summary

| Performance Metric | R-1234yf Result |
|---|---:|
| Cooling capacity | 6.50 kW |
| Refrigeration effect | 96.67 kJ/kg |
| Refrigerant mass flow rate | 0.06724 kg/s |
| Compressor power input | 1.979 kW |
| Cooling COP | 3.285 |
| Condenser heat rejection | 8.479 kW |
| Compressor inlet volumetric flow | 11.68 m³/h |


## Refrigerant Comparison

### Performance Comparison

Both refrigerants are evaluated at identical operating temperatures and a cooling capacity of 6.50 kW.

| Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | -1.3% |
| Compressor pressure ratio | 3.64 | 3.49 | -4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Compressor power (kW) | 1.79 | 1.979 | +10.6% |
| Cooling COP | 3.63 | 3.285 | -9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.479 | +2.3% |
| Inlet volumetric flow (m³/h) | 10.19 | 11.68 | +14.6% |

### Percentage Change Calculation

Percentage changes are calculated relative to the original R-134a system:

$$
\%\Delta X=
\frac{X_{\mathrm{1234yf}}-X_{\mathrm{134a}}}
{X_{\mathrm{134a}}}\times100
$$

For example, the mass flow rate increases by:

$$
\%\Delta\dot{m}=
\frac{0.06724-0.05031}{0.05031}\times100
=\boxed{33.7\%}
$$

### Required Compressor Displacement

Assuming unchanged compressor speed and volumetric efficiency, required displacement is proportional to inlet volumetric flow rate.

$$
\frac{V_{d,\mathrm{1234yf}}}{V_{d,\mathrm{134a}}}
=
\frac{\dot{V}_{1,\mathrm{1234yf}}}
{\dot{V}_{1,\mathrm{134a}}}
$$

$$
\frac{V_{d,\mathrm{1234yf}}}{V_{d,\mathrm{134a}}}
=
\frac{11.68}{10.19}
=\boxed{1.146}
$$

The R-1234yf system therefore requires approximately **14.6% greater compressor displacement** to maintain the original cooling capacity under these assumptions.


## Engineering Discussion & Conclusions

### Compressor Requirements

R-1234yf has a 25.2% lower refrigeration effect than R-134a, requiring a 33.7% increase in refrigerant mass flow to maintain 6.50 kW of cooling.

The compressor inlet volumetric flow increases by 14.6%. Assuming constant operating speed and volumetric efficiency, a compressor with approximately 14.6% greater displacement is required.

Compressor power also increases by 10.6%, indicating greater mechanical power demand.

### Expansion Valve Requirements

Although the evaporator and condenser temperatures remain unchanged, R-1234yf operates at different saturation pressures and requires a higher mass flow rate.

The expansion valve must therefore be evaluated and potentially resized to deliver the required refrigerant flow while maintaining stable evaporator conditions.

### Efficiency and Heat Rejection

The calculated cooling COP decreases from 3.63 to 3.285, representing a 9.5% reduction in efficiency under the specified operating conditions.

Condenser heat rejection increases by 2.3%, suggesting that condenser capacity should be verified during the conversion.

### Conclusions

The analysis demonstrates that substituting R-1234yf for R-134a affects system performance even when cooling capacity and operating temperatures are held constant.

Key findings include:

- **33.7% increase** in required refrigerant mass flow.
- **14.6% increase** in required compressor displacement.
- **10.6% increase** in compressor power input.
- **9.5% decrease** in cooling COP.
- **2.3% increase** in condenser heat rejection.

A successful conversion requires consideration of compressor sizing, expansion valve capacity, and condenser performance rather than simply replacing the refrigerant.

These findings are based on an idealized steady-state thermodynamic model. Actual vehicle performance will also depend on component efficiencies, pressure losses, heat exchanger characteristics, and operating conditions.


## Supporting Documentation

### Hand Calculations

The original engineering calculations include refrigerant property lookups, thermodynamic state analysis, compressor efficiency, energy balances, and component sizing.

[View Hand Calculations (PDF)]({{ '/assets/images/Automobile%20AC%20Project/hand-calculations.pdf' | relative_url }})

### Refrigeration Cycle Diagram

The system schematic illustrates the four components of the vapor-compression refrigeration cycle and the associated heat and work transfers.

![Automotive Refrigeration Cycle]({{ '/assets/images/Automobile%20AC%20Project/flow-diagram.jpg' | relative_url }})



---
layout: project
title: Automobile Air-Conditioning Refrigerant Conversion
description: Thermodynamic analysis of converting an R-134a automotive refrigeration cycle to R-1234yf while maintaining cooling capacity.
permalink: /projects/automobile-air-conditioning/
technologies: [Thermodynamics, Refrigeration Cycles, Engineering Analysis]
featured: true
image: "https://jh2967.github.io/portfolio/assets/images/Automobile%20AC%20Project/flow-diagram.jpg"
imagealt: Four-component automotive vapor-compression refrigeration cycle schematic
---

## Project Overview

### Objective

Evaluate the conversion of an automotive vapor-compression refrigeration cycle from R-134a to R-1234yf while maintaining **6.50 kW of cooling** at the same evaporator and condenser saturation temperatures. The analysis compares operating pressures, refrigerant flow, compressor sizing, energy demand, and cycle efficiency.

### Refrigeration Cycle

![Automotive refrigeration cycle]({{ '/assets/images/Automobile%20AC%20Project/flow-diagram.jpg' | relative_url }})

The four components are the **compressor (1 → 2)**, **condenser (2 → 3)**, **expansion valve (3 → 4)**, and **evaporator (4 → 1)**.

### Design Requirements

| Parameter | Value |
|---|---:|
| Cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5 °C |
| Condenser saturation temperature | 50 °C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet | Saturated vapor |
| Condenser outlet | Saturated liquid |
| Expansion valve | Isenthalpic |

### Assumptions

Steady-state operation; negligible pressure losses and kinetic/potential energy changes; no suction superheat or liquid subcooling; identical compressor isentropic efficiency for both refrigerants. Properties are taken from the supplied refrigerant tables.

## Thermodynamic State Analysis

### Operating Pressures

From the R-1234yf saturation table at the specified temperatures:

- **Evaporator:** P₁ = P₄ = 3.73075 bar
- **Condenser:** P₂ = P₃ = 13.023 bar
- **Pressure ratio:** rₚ = P₂ / P₁ = 13.023 / 3.73075 = **3.491**

### State Properties

| State | Condition | Pressure (bar) | Temperature | Enthalpy (kJ/kg) |
|---|---|---:|---|---:|
| 1 | Saturated vapor | 3.73075 | 5 °C | 366.52 |
| 2s | Isentropic outlet; two-phase | 13.023 | 50 °C | 388.59 |
| 2 | Actual outlet; superheated vapor | 13.023 | Superheated | 395.95 |
| 3 | Saturated liquid | 13.023 | 50 °C | 269.85 |
| 4 | Two-phase mixture | 3.73075 | 5 °C | 269.85 |

At State 1, **s₁ = 1.5987 kJ/(kg·K)** and **v₁ = 0.048235 m³/kg**.

### Expansion Valve (State 4)

Throttling is isenthalpic:

> **h₄ = h₃ = 269.85 kJ/kg**
>
> Vapor quality: x₄ = (h₄ − hƒ) / (h𝓰 − hƒ)
>
> x₄ = (269.85 − 218.8857) / (366.52 − 218.8857) = **0.3452**

The valve outlet is approximately **34.5% vapor by mass**.

### Isentropic Compressor Outlet (State 2s)

For ideal isentropic compression, **s₂ₛ = s₁ = 1.5987 kJ/(kg·K)**. At 50 °C, the tabulated saturation values are sƒ = 1.2312, s𝓰 = 1.6092 kJ/(kg·K), hƒ = 269.85, and h𝓰 = 391.98 kJ/kg. Because sƒ < s₂ₛ < s𝓰, the ideal outlet is a saturated mixture.

> x₂ₛ = (1.5987 − 1.2312) / (1.6092 − 1.2312) = **0.9722**
>
> h₂ₛ = 269.85 + 0.9722 × (391.98 − 269.85) = **388.59 kJ/kg**

### Actual Compressor Outlet (State 2)

The compressor isentropic efficiency is η꜀ = (h₂ₛ − h₁) / (h₂ − h₁) = 0.75.

> h₂ = 366.52 + (388.59 − 366.52) / 0.75 = **395.95 kJ/kg**

The actual outlet enthalpy exceeds the ideal value because of compressor irreversibility. The specified saturation temperatures are directly tabulated, so no temperature interpolation was necessary.

## System Performance

### Refrigeration Effect

> qₑ = h₁ − h₄ = 366.52 − 269.85 = **96.67 kJ/kg**

### Refrigerant Mass Flow

> ṁ = Q̇ₑ / qₑ = 6.50 / 96.67 = **0.06724 kg/s**

### Compressor Power

> Ẇ꜀ = ṁ(h₂ − h₁) = 0.06724 × (395.95 − 366.52) = **1.979 kW**

### Cooling Coefficient of Performance

> COP = Q̇ₑ / Ẇ꜀ = 6.50 / 1.979 = **3.285**

### Condenser Heat Rejection

> Q̇꜀ = Q̇ₑ + Ẇ꜀ = 6.50 + 1.979 = **8.479 kW**

### Compressor Inlet Volumetric Flow

> V̇₁ = ṁv₁ × 3600 = 0.06724 × 0.048235 × 3600 = **11.68 m³/h**

### Performance Summary

| Metric | R-1234yf |
|---|---:|
| Cooling capacity | 6.50 kW |
| Refrigeration effect | 96.67 kJ/kg |
| Mass flow | 0.06724 kg/s |
| Compressor power | 1.979 kW |
| Cooling COP | 3.285 |
| Condenser heat rejection | 8.479 kW |
| Compressor inlet volumetric flow | 11.68 m³/h |

## Refrigerant Comparison

### Performance Comparison

| Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Compressor power (kW) | 1.79 | 1.979 | +10.6% |
| Cooling COP | 3.63 | 3.285 | −9.5% |
| Condenser duty (kW) | 8.29 | 8.479 | +2.3% |
| Inlet volumetric flow (m³/h) | 10.19 | 11.68 | +14.6% |

### Percentage Change

Percentage change is computed relative to the original R-134a system:

> % change = [(new − original) / original] × 100
>
> Mass flow change = [(0.06724 − 0.05031) / 0.05031] × 100 = **+33.7%**

### Compressor Displacement

At unchanged speed and volumetric efficiency, required compressor displacement scales with the inlet volumetric flow:

> Displacement ratio = 11.68 / 10.19 = **1.146**
>
> Required displacement increase ≈ **14.6%**

## Engineering Discussion & Conclusions

### Compressor and Expansion Valve

The R-1234yf refrigeration effect is 25.2% lower, requiring 33.7% more mass flow for the same cooling load. Its inlet volumetric flow is 14.6% higher, implying approximately **14.6% more compressor displacement** if speed and volumetric efficiency remain constant. The expansion valve must also be evaluated for the different operating pressures and higher required mass flow.

### Efficiency and Heat Rejection

Compressor power increases by 10.6%, while cooling COP declines by 9.5%. The condenser rejects 2.3% more heat, so its capacity should be checked for the revised operating conditions.

### Conclusion

A direct refrigerant substitution does not preserve identical component requirements. Meeting the original **6.50 kW** cooling demand with R-1234yf requires increased refrigerant throughput, additional compressor displacement, and attention to expansion-valve capacity and condenser performance. These results reflect an idealized steady-state model; real performance will also depend on pressure losses, heat-exchanger characteristics, and component efficiencies.

## Supporting Documentation

### Original Hand Calculations

[View original hand calculations (PDF)]({{ '/assets/images/Automobile%20AC%20Project/hand-calculations.pdf' | relative_url }})

### Analysis Methods

R-134a and R-1234yf property tables, saturation and quality calculations, compressor isentropic-efficiency analysis, steady-flow energy balances, and refrigerant flow comparisons.

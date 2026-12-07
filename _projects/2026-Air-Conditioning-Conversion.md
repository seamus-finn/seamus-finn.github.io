---
layout: default
title: "Automobile Air-Conditioning: Conversion from R-134a to R-1234yf"
description: "A thermodynamic comparison of two refrigerants providing the same automobile cooling capacity."
order: 3
technologies:
  - Thermodynamics
  - Refrigeration
  - Property Tables
---

# Automobile Air-Conditioning: Conversion from R-134a to R-1234yf

## Project Overview

For this MAE 2210 project, I analyzed the conversion of an automobile air-conditioning system from R-134a to R-1234yf. The replacement system had to maintain a cooling capacity of 6.50 kW, an evaporator saturation temperature of 5°C, and a condenser saturation temperature of 50°C.

The objective was to determine how changing refrigerants affects operating pressures, refrigerant flow, compressor requirements, and system performance.

## Method

I modeled a steady-state vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator.

The analysis assumed saturated vapor entering the compressor, saturated liquid leaving the condenser, an isenthalpic expansion valve, and a compressor isentropic efficiency of 75%. Pressure losses and changes in kinetic and potential energy were neglected.

Using the supplied R-1234yf property tables, I determined the refrigerant states and applied component energy balances. I then compared the calculated performance with the supplied R-134a baseline.

At the condenser pressure, the ideal isentropic compressor outlet fell inside the saturation dome. I therefore used saturated-mixture relations to determine its enthalpy. The actual compressor outlet was superheated vapor.

## Results

| Quantity | R-134a baseline | R-1234yf |
|---|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 |
| Evaporator pressure (bar absolute) | 3.626 | 3.73075 |
| Condenser pressure (bar absolute) | 13.189 | 13.023 |
| Compressor pressure ratio | 3.64 | 3.491 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 |
| Refrigerant mass flow (kg/s) | 0.05031 | 0.067239 |
| Compressor power (kW) | 1.79 | 1.9784 |
| Cooling COP | 3.63 | 3.2855 |
| Condenser heat rejection (kW) | 8.29 | 8.4784 |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.6758 |

## Engineering Conclusions

Maintaining the same cooling capacity with R-1234yf required approximately 33.65% greater refrigerant mass flow and 14.58% greater compressor inlet volumetric flow.

With compressor speed and volumetric efficiency held constant, the required compressor displacement increased by 14.58%. Compressor power increased by 10.53%, cooling COP decreased by 9.49%, and condenser heat rejection increased by 2.27%.

The expansion valve may require resizing or adjustment to accommodate the increased mass flow and changed operating conditions. These results show why changing refrigerants can require component changes even when cooling capacity and saturation temperatures remain fixed.

This comparison uses the simplified operating assumptions specified in the assignment. It does not establish compatibility for an actual vehicle conversion.

## Complete Analysis

[Download my handwritten calculations and state tables]({{ "/assets/R1234yf-analysis.pdf" | relative_url }})

## Course Materials

- MAE 2210 automobile air-conditioning conversion assignment
- Supplied R-1234yf property tables
- MAE 2210 lectures 36–38

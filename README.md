# Amine-Based CO₂ Capture Simulation (Aspen HYSYS + Python)

A closed-loop MEA CO₂ capture absorber–stripper process simulated in **Aspen HYSYS** (`Acid Gas - Chemical Solvents`) with heat integration, sensitivity analysis, and Python post-processing.

## Process Basis & Setup
- **Fluid Package:** `Acid Gas - Chemical Solvents`
- **Flue Gas Feed:** 100 kmol/h (12 mol% CO₂ / 12.0 kmol/h CO₂)
- **Heat Integration (`Lean–Rich HX`):** 10 kPa pressure drop on both sides; `Rich Amine Hot` fixed at 108 °C to avoid a cold-end pinch (2.69 °C at 111 °C)
- **Exchanger Performance (Day 3):** Cold-end $\Delta T_{\min}$ = **12.71 °C** (`Lean Amine Warm` = 63.59 °C, `Rich Amine Pumped` = 50.88 °C)

![Process Flow Diagram](pfd.png)

## Heat Integration & Operating Cost (OPEX) Check
Adding the `Lean–Rich HX` allowed deleting the pre-heater (`Q-Heat` → 0 GJ/h) and cut trim cooling water load substantially.

| Metric | Day 2 (No HX) | Day 3 (With HX) | Reduction |
| :--- | :---: | :---: | :---: |
| Total Heating Duty (`Q-Reb` + `Q-Heat`) | 3.369 GJ/h | 1.784 GJ/h | **47.0%** |
| Trim Cooler Duty (`Q-Cool`) | ~2.339 GJ/h | 0.641 GJ/h | **72.6%** |
| Annual Heating Cost ($7.50/GJ, 8,000 h/yr) | $202,140/yr | $107,040/yr | **$95,100/yr** |

![Heat Integration Savings](plot1_heat_integration.png)

## Sensitivity Analysis (Day 4)
| Case | Ovhd Vap Rate (kmol/h) | Lean Amine Flow (kmol/h) | Clean Gas CO₂ (kmol/h) | % Capture | Q-Reb (GJ/h) | Specific Q-Reb (GJ/t CO₂) | Q-Cool (GJ/h) | Min. Approach (°C) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline | 9.00 | 343.4 | 3.582 | 70.2% | 1.784 | 4.82 | 0.641 | 12.71 |
| Run 1 | 9.00 | 412.6 | 3.347 | 72.1% | 1.877 | 4.93 | 0.843 | 13.00 |
| Run 2 | 9.00 | 457.5 | 3.290 | 72.6% | 1.941 | 5.06 | 0.983 | 12.56 |
| Run A | 9.80 | 467.6 | 2.581 | 78.5% | 2.551 | 6.15 | 1.145 | 13.98 |

![Flow-Rate Plateau](plot2_flow_plateau.png)
![Capture vs Specific Reboiler Duty](plot3_capture_vs_qreb.png)

## Key Engineering Findings & Limitations
1. **Flow-Rate Plateau:** Increasing lean amine circulation from 343.4 to 457.5 kmol/h at a fixed stripper `Ovhd Vap Rate` of 9.00 kmol/h raised capture by only **+2.4 percentage points** (70.2% → 72.6%) while increasing `Q-Cool` by 53.4%. The loop became limited by overhead stripping capacity rather than solvent circulation.
2. **Energy Penalty of Regeneration:** Raising `Ovhd Vap Rate` to 9.80 kmol/h broke the plateau (reaching **78.5% capture**), but drove specific reboiler duty up from **4.82 to 6.15 GJ/t CO₂** (+27.6%).
3. **Closed-Loop Stability Limit:** Because the flowsheet omits a water make-up/purge block, pushing `Ovhd Vap Rate` further to 10.20 kmol/h caused runaway reflux (6,837 kmol/h, spiking `Q-Reb` to 314.9 GJ/h) and solver divergence. Adding a make-up/purge block is the next recommended step to reach 90% capture safely.
4. **Scope Note:** OPEX reflects steam/heating savings only; full CAPEX sizing, electricity, cooling water pricing, and solvent make-up costs were excluded.

## Files Included
- `Amine_CO2_Day3_HeatIntegration.hsc` — Converged Day 3 heat-integrated simulation
- `analysis.py` — Mass balance, OPEX, and plotting script
- `day4_summary.csv` — Processed sensitivity dataset

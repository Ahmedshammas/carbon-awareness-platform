# Carbon Footprint Awareness Platform

## Chosen Vertical
* Individual Lifestyle and Household Carbon Tracking.

## Approach & Logic
* **Emissions Formulas:** Converts household resource consumption and transit logs into equivalent $CO_2$ mass scores using standardized environmental coefficients ($0.411 \text{ kg } CO_2/\text{mile}$ for transport; $0.85 \text{ kg } CO_2/\text{kWh}$ for utilities).
* **Contextual Analysis:** Dynamically scores habits out of 100 points and segments the results into accessible consumer-facing climate tiers.

## How the Solution Works
1. Users enter their domestic electricity metrics and commute details through accessible web sliders.
2. The internal JavaScript engine recalculates totals on-the-fly without requiring server-side reloads.
3. A contextual fallback engine isolates the highest-impact source to render tailored mitigations.

## Assumptions Made
* Carbon conversion constants model generalized global baseline resource tracking data.

## Automated Testing Suite (QA)
* **Unit Verification:** Contains an automated self-executing test framework checking boundary thresholds, zero-state metrics, and logical data-type sanitization.
* **Execution:** Test passes occur automatically on program initialization, broadcasting live diagnostics to the console log and rendering validation badges to verify structural code reliability.
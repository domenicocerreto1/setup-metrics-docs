# Guide to Setup Metrics

This document explains the key metrics calculated in the Setup Comparator app, how they relate to vehicle behavior, and how changes in setup parameters influence them.

***

## Roll Stiffness Balance
This metric represents the distribution of roll stiffness between the front and rear axles of the vehicle.

- **Value range:** 0 to 1
- **Interpretation:**
  - Values near **1** indicate that the front axle is much stiffer than the rear, increasing understeer tendency (car resists turning).
  - Values near **0** indicate the rear axle is stiffer, increasing oversteer tendency (car tends to rotate more).
  - Values around **0.5** suggest a balanced roll stiffness distribution, which typically promotes neutral handling behavior.

**Influence from setup:** This metric depends primarily on the springs and anti-roll bars (`Wheel Rate` and `ARB`) on each axle. Adjusting these changes how much the vehicle resists body roll and affects cornering balance.

***

## Vertical Stiffness Balance
This metric measures how vertical suspension stiffness is distributed between front and rear suspensions.

- **Value range:** 0 to 1
- **Interpretation:**
  - Values above **0.5** mean stiffer front suspension, which can improve front-end grip but may reduce compliance.
  - Values below **0.5** mean stiffer rear suspension, affecting rear grip and stability.

**Influence from setup:** Mainly affected by the vertical wheel rates (spring stiffness) on front and rear corners.

***

## Aero Balance
This metric estimates the distribution of aerodynamic downforce between front and rear axles.

- **Value range:** 0 to 1
- **Interpretation:**
  - Values nearer to **1** indicate more front downforce, improving front grip but potentially causing understeer.
  - Values nearer to **0** mean more rear downforce, enhancing rear grip but possibly causing oversteer.

**Influence from setup:** Depends on aerodynamic devices such as front ride height, rear wing angle, splitter, and brake ducts.

***

## General Tips
- Extreme values in any metric (close to 0 or 1) may compromise vehicle balance and control, increasing the risk of understeer or oversteer.
- Aim for balanced metric values to promote neutral handling characteristics.
- Use this guide to interpret how your setup adjustments (springs, ARB, dampers, aero parts, brakes) influence the vehicle’s dynamic behavior.

***

For further details, consider consulting vehicle dynamics textbooks or simulation tools specific to your vehicle platform.


Feel free to suggest additions or clarifications to improve this guide!

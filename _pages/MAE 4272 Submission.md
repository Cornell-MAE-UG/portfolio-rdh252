---
layout: default
title: <Reggie Harris>
permalink: /mae4272portfoliosubmission/
---
## MAE 4272 Portfolio Submission
This project was completed for my Fluids and Heat Transfer Laboratory class (MAE 4272) and focused on designing a small wind turbine blade that captures as much power as possible from realistic, varying wind, modeled as a Weibull distribution centered near 5 m/s. The blade had to fit a test rig with hard limits: 6 in of blade length, under 2 in of axial depth, a 5 oz-in brake torque limit, a 2000 rpm speed cap and a fixed keyhole hub mount, while surviving repeated wind tunnel runs.

Instead of hand-picking a shape, our team built a MATLAB blade element momentum (BEM) optimizer that generated candidate blades across 10 airfoils, blade lengths from 2.5 to 6 in and a range of design wind speeds, sizing the chord and twist at 20 stations. Every candidate had to pass torque, axial depth, printability and bending stress checks, with stress held to half the 55 MPa flexural strength of the Accura 25 resin. The SD7037 airfoil won with a predicted average power of 2.5 W. We confirmed the stress margin with a Python finite element model, which showed a peak stress of 2.8 MPa, about a tenth of the limit, then built the blade in Fusion 360 and 3D printed it.

<p align="center">
  <img src="{{ "/assets/images/WindTurbineBlade.png" | relative_url }}" alt="Final blade CAD showing the keyhole root and the twist along the span" style="width:100%; max-width:560px; height:auto;">
</p>

We tested the blade on an electromagnetic particle brake rig, sweeping the brake load at 3, 5 and 6 m/s and logging torque, rotor speed and pitot wind speed to trace full power curves. The blade produced up to 3.3 W at 6 m/s with a peak power coefficient of 0.25. Integrating the measured results over the wind distribution gave an average power of about 1.3 W, roughly half the prediction, with peaks at 1900 to 2300 rpm instead of our 1300 rpm target. We traced the gap mainly to low Reynolds number flow at the narrow blade tip, below the range of our airfoil data. A second iteration would let the model choose the rotor speed and switch to a constant chord blade, which our earlier lab tests had favored.

<p align="center"> <img src="{{ "/assets/images/BladePowerCurve.png" | relative_url }}" alt="Measured power versus rotor speed at 3, 5 and 6 m/s" style="width:48%; max-width:420px; height:auto;"> <img src="{{ "/assets/images/BladeStress.jpg" | relative_url }}" alt="Finite element bending stress in the blade at 1800 rpm and 6.5 m/s" style="width:48%; max-width:420px; height:auto;"> </p>

I was responsible for leading the design optimization and design rationale, running the MATLAB BEM search across airfoils, blade lengths and design winds, and explaining the reasoning behind each design choice, including why the measured power fell short of the model.

[Download our final design report here]({{ "/assets/WindTurbineBlade.pdf" | relative_url }}) in PDF format.

---


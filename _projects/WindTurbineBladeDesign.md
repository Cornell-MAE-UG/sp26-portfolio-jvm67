---
title: "Wind Turbine Blade Design and Testing"
collection: projects
permalink: /projects/WindTurbineBladeDesign.md/
---

**MAE 4272 – Fluids and Heat Transfer Laboratory | Fall 2026**

## Project Overview

For this project, our team of four was tasked with designing and testing blades for a small-scale wind turbine to maximize power output under varying wind conditions. Using a given Weibull probability distribution, we determined a design wind speed of 5 m/s and selected a rotational speed of approximately 1880 rpm. Our main objectives were to maximize power output near these operating conditions and maintain high power output over a range of rotational speeds while taking geometric, structural, and equipment constraints into consideration.

## Design Process

Based on experimental results from previous labs, we selected a NACA 4412 airfoil and incorporated taper, twist, and camber into our blade design. The pitch angle was calculated at different locations along the blade to maintain an angle of attack of approximately 8 degrees, corresponding to a favorable lift-to-drag ratio. We developed a CAD model and performed torque and bending stress calculations to evaluate the design against the material and equipment limitations. The final blades had a span of 6 inches and were 3D printed using Accura 25.

<p align="center">
  <img src="{{ site.baseurl }}/assets/images/Cadtwist.webp" width="75%" alt="CAD model showing the twist of the wind turbine blade">
</p>

<p align="center">
  <em>Figure 1. CAD model showing the tapered and twisted blade geometry.</em>
</p>

## Experimental Testing and Results

We tested our blades in a wind tunnel at wind speeds of 3, 4, and 5 m/s by varying the load applied by a magnetic particle brake. We collected wind speed, brake current, and rotational speed measurements using LabVIEW and used the data to generate power curves. The turbine generated the most power at our design wind speed of 5 m/s, but peak power occurred below our intended rotational speed of 1880 rpm. During testing, we encountered issues with rapid acceleration due to the low rotational inertia of the blades, which required us to make adjustments to our experimental procedure.

<p align="center">
  <img src="{{ site.baseurl }}/assets/images/setup.png" width="65%" alt="Wind turbine experimental setup inside the wind tunnel">
</p>

<p align="center">
  <em>Figure 2. Experimental setup used to evaluate the performance of the wind turbine blades.</em>
</p>

<p align="center">
  <img src="{{ site.baseurl }}/assets/images/powerresults.webp" width="90%" alt="Experimental power curves at wind speeds of 3, 4, and 5 meters per second">
</p>

<p align="center">
  <em>Figure 3. Experimental power curves at wind speeds of 3, 4, and 5 m/s.</em>
</p>

## My Contribution

My main contributions to this project were developing the experimental procedure, outlining our design objectives, and helping determine the design wind speed. I evaluated results from previous labs to help determine how taper, twist, and camber could be incorporated into our blade design to maximize power output. I also worked with my team to review design decisions and make sure they aligned with our objectives and constraints. During the experiment, I helped conduct wind tunnel testing, collect data, and troubleshoot issues with the rapid acceleration of the blades.

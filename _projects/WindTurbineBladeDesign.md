---
title: "Wind Turbine Blade Design Project"
collection: projects
permalink: /projects/WindTurbineBladeDesign/
---

**MAE 4272 Wind Turbine Blade Design Project**

## Project Overview

The objective of this project was to develop and experimentally test a wind turbine blade design that maximized power output under varying wind conditions at a fixed rotational speed. Using the given Weibull wind speed distribution, we selected a design wind speed of 5 m/s and a rotational speed of approximately 1880 rpm. Our goal was to maximize power output near these operating conditions while maintaining high power output over a range of rotational speeds while also meeting geometric, structural, and equipment constraints.

## Design Process

Based on experimental results from previous labs, we selected a NACA 4412 airfoil and included taper, twist, and camber into our blade design. The pitch angle was calculated along the span of the blade to maintain an angle of attack of about 8 degrees, which we determined the airfoil would have a high lift to drag ratio. We evaluated our design using torque and bending stress calculations to make sure the design was within the material and equipment constraints and developed a CAD model of the blade. The final blades had a span of 6 inches and were 3D printed using Accura 25.

<p align="center">
  <img src="{{ site.baseurl }}/assets/images/Cadtwist.png" style="max-width: 100%; height: auto;" alt="CAD model showing the twist of the wind turbine blade">
</p>

<p align="center">
  <em>Figure 1. CAD model of the tapered and twisted blade geometry.</em>
</p>

## Experimental Testing and Results

We tested our blades in a wind tunnel at wind speeds of 3, 4, and 5 m/s by varying the load applied by a magnetic particle brake and collecting data using LabVIEW. We used the torque and rotational speed measurements to generate power curves and evaluate the performance of our design. The turbine generated the most power at 5 m/s, but peak power occurred slightly below our intended rotational speed at about 1600 rpm. During testing, we also encountered issues with rapid acceleration due to the low rotational inertia of the blades, which led us to adjust our experimental procedure slightly.

<p align="center">
  <img src="{{ site.baseurl }}/assets/images/setup.png" style="max-width: 100%; height: auto;" alt="Wind turbine experimental setup inside the wind tunnel">
</p>

<p align="center">
  <em>Figure 2. Experimental setup of the wind turbine blades.</em>
</p>

<p align="center">
  <img src="{{ site.baseurl }}/assets/images/powerresults.png" style="max-width: 100%; height: auto;" alt="Experimental power curves at wind speeds of 3, 4, and 5 meters per second">
</p>

<p align="center">
  <em>Figure 3. Experimental power curves at wind speeds of 3, 4, and 5 m/s.</em>
</p>

## My Contribution

My main contributions to this project were developing the experimental procedure, outlining our design objectives, and helping determine the operating conditions and geometry of the blade. I evaluated previous experimental results to help determine how taper, twist, and camber could be incorporated into our design to maximize power output. I also worked with my team throughout the design process to review design decisions and make sure they aligned with our objectives and constraints. During wind tunnel testing, I helped conduct the experiment, collect data, and troubleshoot issues with controlling the rotational speed of the turbine.

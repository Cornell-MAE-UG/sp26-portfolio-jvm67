---
title: "Torque Wrench Design"
description: "Mechanical design and finite element analysis of a torque wrench."
image: /sp26-portfolio-jvm67/assets/images/maxstressfull.png
permalink: /projects/torque-wrench/
---

1) Baseline Design Analysis:

The baseline torque wrench was modeled as a cantilever beam with a uniform rectangular cross section. The material properties and dimensions provided were used to calculate the maximum normal stress and deflection at the load.

Requirements:
Load Point Deflection: ≥ 1.00 in
Strength safety factor: ≥ 2.00
Crack growth safety factor: ≥ 2.00
Fatigue safety factor: ≥ 1.5

Baseline Parameters:
Parameter	Value
Material:	M42 Steel
Torque (T):	600 in-lbf
Length (L):	16 in
Width (h):	0.45 in
Thickness (b):	0.50 in
Young's modulus (E):	32 × 10⁶ psi
Poisson's ratio (nu):	0.29

Hand Calculations:	

P=T/L=600/16= 37.50 lbf

I=(bh^3)/12=(0.50(0.45)^3)/12= 0.003796875 in^4

σ_max=Tc/I=600(0.45/2)/0.003796875= 35.56 ksi

δ=(PL^3)/3EI=(37.5(16)^3)/3(32×10^6)(0.003796875)= 0.4214 in

MATLAB Results:

![Baseline MATLAB results]({{ '/sp26-portfolio-jvm67/assets/images/MATLAB.png' | relative_url }})

*Figure 1: MATLAB results for the baseline design.*

From the hand calculations and MATLAB results, the baseline design has a load point deflection of 0.421 in and a crack growth safety factor of 1.06, which are both below the requirements of 1.00 in and 2.00. The strength safety factor of 10.41 and fatigue safety factor of 4.22 both satisfy their minimum requirements of at least 2.00 and 1.50.

2) Results of base design FEM calculation:

The baseline CAD model was imported into ANSYS and evaluated using a static structural analysis. A fixed support was applied to the upper 0.4 inches of the square drive, and a lateral force of 37.50 lbf was applied at the load point to create the 600 in-lbf rated torque.

![Baseline normal stress]({{ '/sp26-portfolio-jvm67/assets/images/baselinestress.png' | relative_url }})

*Figure 2: Normal stress distribution of the baseline design.*

![Baseline stress close-up]({{ '/sp26-portfolio-jvm67/assets/images/closeupstress.png' | relative_url }})

*Figure 3: Stress concentration near the base of the square drive.*

![Baseline deformation]({{ '/sp26-portfolio-jvm67/assets/images/baselinedeform.png' | relative_url }})

*Figure 4: Total deformation of the baseline design.*

FEA Results:

Maximum normal stress:	130.770 ksi

Minimum normal stress:	−91.155 ksi

Load point deformation: 	0.46613 in

The maximum normal stress occurs near the base of the square drive, and the maximum deformation occurs at the end of the wrench where the load is applied.

Analysis:

The maximum normal stress from the FEM analysis was 130.77 ksi, compared to 35.56 ksi from the hand calculations. The FEM result was much higher due to the large stress concentration at the base of the square drive. The hand calculations assume a uniform rectangular cantilever beam and, unlike the FEM model, do not account for the drive geometry or localized stresses caused by the boundary conditions.

The deflection at the load point from the FEM analysis was 0.466 in, compared to 0.421 in from the hand calculations. They differ due to the simplified geometry and boundary conditions assumed in the hand calculations. The analytical model assumes a perfectly fixed cantilever beam, but the FEM model takes the deformation of the unconstrained portion of the square drive into consideration.

3) My Design:

CAD Geometry:

![Isometric CAD view]({{ '/sp26-portfolio-jvm67/assets/images/Isometric.png' | relative_url }})

*Figure 5: Isometric view of the improved torque wrench.*

![Top CAD view]({{ '/sp26-portfolio-jvm67/assets/images/Topview.png' | relative_url }})

*Figure 6: Top view showing the handle length and width.*

![Side CAD view]({{ '/sp26-portfolio-jvm67/assets/images/Sideview.png' | relative_url }})

*Figure 7: Side view showing the handle thickness and drive dimensions.*

![Detailed head geometry]({{ '/sp26-portfolio-jvm67/assets/images/Closetop.png' | relative_url }})

*Figure 8: Enlarged view of the head geometry and fillet radii.*


Material:

The material I selected for the improved design was AISI 4340 low alloy steel, oil quenched and tempered at 540°C. I selected this material because it has a higher fracture toughness and lower material cost than the M42 steel used in the baseline design. The material also has a slightly lower Young's modulus, which helps increase the deflection at the point load.

Material Properties (Granta EduPack database):
Young's modulus:	29.7–30.9 × 10⁶ psi
Poisson's ratio:	0.285–0.295
Yield strength:	140–173 ksi
Ultimate tensile strength:	152–188 ksi
Fracture toughness:	33.7–58.2 ksi√in
Fatigue strength: (10⁵ cycles, R = −1)	75–111 ksi
Density:	0.282–0.285 lb/in³

W=ρLbh


Loads and Boundary Conditions Applied:

![Loads and boundary conditions]({{ '/sp26-portfolio-jvm67/assets/images/Boundaryconditions.png' | relative_url }})

*Figure 9: Applied force and fixed support for the improved design.*

A fixed support was applied to the upper 0.4 in of the square drive, leaving the lower 0.1 in unconstrained. A 25 lbf lateral force was applied to the end face of the handle in the +X direction.

Contour Plot of Normal Stress from FEM:

![Full model normal stress]({{ '/sp26-portfolio-jvm67/assets/images/maxstressfull.png' | relative_url }})

*Figure 10: Normal stress distribution throughout the improved design.*

![Drive stress close-up]({{ '/sp26-portfolio-jvm67/assets/images/maxstressfullclose.png' | relative_url }})

*Figure 11: Localized stress concentration near the square drive.*

![Handle bending stress]({{ '/sp26-portfolio-jvm67/assets/images/maxstressbending.png' | relative_url }})

*Figure 12: Normal bending stress distribution along the handle.*

Results/Discussion:

![Handle bending stress close-up]({{ '/sp26-portfolio-jvm67/assets/images/maxstressbending%20close.png' | relative_url }})

*Figure 13: Maximum bending stress near the head-to-handle transition.*

![Improved design deformation]({{ '/sp26-portfolio-jvm67/assets/images/Deflection.png' | relative_url }})

*Figure 14: Total deformation of the improved torque wrench.*

The maximum normal stress throughout the entire FEM model was 74.164 ksi, which occurred near the square drive. The maximum normal bending stress along the handle was 43.201 ksi. The maximum bending stress along the handle was used to evaluate the mechanical design requirements instead of the localized peak stress near the square drive.

The analytical results obtained from MATLAB and the FEM results obtained from ANSYS are summarized below:

MATLAB:
Maximum normal stress anywhere: 37.43 ksi
Maximum handle bending stress: 37.43 ksi
Load-point deflection: 1.034 in	
Strength safety factor: 3.74
Crack growth safety factor: 2.43	
Fatigue safety factor: 2.00	

FEM:
Maximum normal stress anywhere: 74.164 ksi
Maximum handle bending stress: 43.201 ksi
Load-point deflection: 1.0534 in
Strength safety factor: 3.24
Crack growth safety factor:	2.10
Fatigue safety factor: 1.74

The maximum normal bending stress along the handle obtained from the FEM analysis was about 15.4% higher than the hand-calculated stress. This difference could be due to the simplified rectangular geometry assumed in the hand calculations, which does not account for the widened head, fillets or drive geometry. The FEM load-point deformation was about 1.9% higher than the analytical deflection.

The improved design has a load-point deformation of 1.0534 in, which passes the minimum requirement of 1.00 in. The strength safety factor of 3.24, crack growth safety factor of 2.10 and fatigue safety factor of 1.74 also pass their minimum requirements of 2.00, 2.00 and 1.50. The improved design meets all design requirements under the simplified handle bending assessment used for this assignment.

Cost/Weight:

The weight and material cost were estimated using the density and price found in the Granta EduPack. The high end of the range for density and material cost were used to get conservative estimates.

W=ρLbh
W=0.285(24)(0.475)(0.45) = 1.46lb
Material cost per pound = 0.889
Material cost = 1.46(0.889) = $1.30

Overall, the estimated material cost is much lower since the price of AISI 4340 steel is lower compared to M42 steel. AISI 4340 is recyclable and has a machining speed of 42 sfm, making it suitable for manufacturing. It also has acceptable resistance to fresh water corrosion.

4) Reflection:

1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

When evaluating the design for manufacturing or selling, I would consider manufacturing costs and the amount of material waste produced to make the torque wrench. I would also consider factors for handling the wrench such as safety, the size of the wrench, and comfort when using it.

2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

To fully design and manufacture a torque wrench like this, I would need to learn more about the engineering standards, machining equipment, material processes, and tolerance analysis that come into consideration. I would also need to understand the tool and labor costs associated with manufacturing such a torque wrench.

3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

To acquire requisite knowledge and skills to get this information, I would consult with other engineers that have experience in manufacturing and designing similar products. I would also use technical papers, industry standards, and textbooks to find information. 

4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

Lifelong learning is essential for engineers because technology is changing constantly and it is important to think about how to implement new ideas or designs to develop new technology. I envision myself approaching continuous learning throughout my career by working hands-on, learning from more experienced engineers, and researching engineering methods.








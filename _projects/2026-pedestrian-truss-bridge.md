---
layout: project
title: Pedestrian Truss Bridge Design
description: The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction.
featured: false   # change to true to always show this project on your home page
image: 
imagealt: 
---

# Lightweight Pedestrian Truss Bridge Design

---
layout: project
title: Pedestrian Truss Bridge Design
description: Design and optimization of a lightweight pedestrian truss bridge for a 12 m span, focusing on structural strength, stiffness, and material efficiency.
featured: false
image:
imagealt:
---

# Lightweight Pedestrian Truss Bridge Design

1. Project Overview
The objective of this project is to design a lightweight pedestrian truss bridge capable of safely spanning a 12 m gorge in Ithaca, New York. The design must support a total vertical pedestrian load of 30 kN while minimizing structural mass and satisfying strength and deflection requirements.

The project involves developing and evaluating truss configurations, analyzing internal member forces, selecting appropriate materials and cross-sectional geometries, and optimizing the final design.
2. Design Requirements
Parameter	Requirement
Bridge span	12 m
Truss height	2.0–3.0 m
Bridge width	2.0 m
Total vertical pedestrian load	30 kN
Minimum factor of safety	2.0
Maximum vertical deflection	25 mm
Support conditions	Pin and roller
Structural configuration	Planar, pin-jointed trussAdditional design considerations include structural rigidity, symmetry, straight members, idealized pin connections, and member self-weight.
3. Concept Development and Design Selection
3.1 Initial Truss Configurations
Three potential truss designs were considered: Pratt, Warren, and Howe trusses. Each configuration uses a different arrangement of diagonal and vertical members to transfer loads from the bridge deck to its supports.
- Pratt truss: Diagonal members primarily experience tension, while vertical members primarily experience compression under typical loading conditions.
- Warren truss: Uses a repeating triangular arrangement that can reduce the number of members required.
- Howe truss: Diagonal members primarily experience compression, while vertical members experience tension, opposite to the typical Pratt arrangement.

3.2 Preliminary Design Selection
The Warren truss was selected as the initial configuration for further analysis due to its relatively low member count, reduced material usage, and efficient diagonal load transfer.

The preliminary design consists of two identical four-panel Warren trusses spanning 12 m, with a truss height of 2.5 m and a bridge width of 2 m. Each longitudinal truss contains 15 members arranged in a repeating triangular configuration.

The lower chord consists of four 3 m members, while the upper chord consists of three 3 m members. Eight diagonal members connect the upper and lower joints to form a symmetrical triangular structure.

The bridge is supported by a pin at the left end and a roller at the right end. The two longitudinal trusses support the bridge deck and are connected by transverse floor beams. 
![Bridge Geometry](/assets/images/pedestrian-bridge/bridgegeometry.jpg)
The design is evaluated based on member forces, vertical deflection, and total structural mass.  

4. Loading Conditions and Support Reactions
4.1 Pedestrian Loading
The total pedestrian load of 30 kN is distributed equally between the two longitudinal trusses, resulting in a 15 kN vertical load per truss.

Assuming the pedestrian load is uniformly distributed along the 12 m bridge span, the equivalent distributed load on each truss is:

[
w=\frac{15\text{ kN}}{12\text{ m}}=1.25\text{ kN/m}
]
4.2 Joint Load Distribution
To perform the pin-jointed truss analysis, the distributed load is converted into equivalent concentrated loads at the lower chord joints.
![Equivalent Load](/assets/images/pedestrian-bridge/eqload.jpg)
Joint	Applied Load
Left end joint	1.875 kN
Interior joint 1	3.75 kN
Center joint	3.75 kN
Interior joint 2	3.75 kN
Right end joint	1.875 kN
The resulting concentrated loads sum to 15 kN per truss, preserving the original total pedestrian loading.

4.3 Support Reactions
Applying horizontal and vertical force equilibrium gives the following support reactions:

[
E_x=0
]

[
E_y=7.5\text{ kN},\qquad I_y=7.5\text{ kN}
]

The reactions are equal due to the symmetrical geometry and loading. 

5. Material Selection and Design Iterations
Three material and cross-section configurations were evaluated while keeping the bridge geometry constant.
5.1 Iteration 1: Solid Square Steel
The first iteration uses 20 × 20 mm solid A36 steel bars. Although this option provides a simple and strong structural section, its comparatively large cross-sectional area results in unnecessary material usage and increased weight.
5.2 Iteration 2: Square Hollow Steel
The second iteration replaces the solid bars with 20 × 20 × 2 mm square hollow sections made from A36 structural steel. The hollow configuration reduces the cross-sectional area from 400 mm² to approximately 144 mm², significantly reducing material usage while maintaining the stiffness associated with steel.
5.3 Iteration 3: Square Hollow Aluminum
The third iteration keeps the square hollow cross-section but uses 6061-T6 aluminum. Aluminum greatly reduces self-weight because of its lower density. However, its lower elastic modulus results in greater structural deflection under the same loading conditions.
5.4 Comparison of Design Iterations
Property	Iteration 1	Iteration 2	Iteration 3
Material	A36 steel	A36 steel	6061-T6 aluminum
Section	Solid square	Hollow square	Hollow square
Dimensions	20 × 20 mm	20 × 20 × 2 mm	20 × 20 × 2 mm
Area	400 mm²	144 mm²	144 mm²
Density	7850 kg/m³	7850 kg/m³	2700 kg/m³
Mass per meter	3.14 kg/m	1.13 kg/m	0.389 kg/m
Elastic modulus	200 GPa	200 GPa	69 GPaUpon further analysis, Iteration 2 was selected due to its balance between material efficiency, structural stiffness, and fabrication simplicity.

6. Structural Analysis
6.1 Member Force Analysis
The method of joints was used to determine the internal axial forces in the truss members under pedestrian loading.


The joint equilibrium calculations are shown below.
![Joint Calculations](/assets/images/pedestrian-bridge/memberforceanalysis.jpg)
![Joint Calculations](/assets/images/pedestrian-bridge/joints1.jpg)
![Joint Calculations](/assets/images/pedestrian-bridge/joints2.jpg)
![Joint Calculations](/assets/images/pedestrian-bridge/joints3.jpg)
![Joint Calculations](/assets/images/pedestrian-bridge/joints4.jpg)
![Joint Calculations](/assets/images/pedestrian-bridge/jointssum.jpg)
The maximum tensile force is 7.875 kN, while the maximum compressive force is 9.0 kN.
6.2 Stress and Factor of Safety
For Iteration 2, the selected cross-sectional area is:

[
A=144\text{ mm}^2
]

The yield strength of A36 structural steel is taken as 250 MPa. With a required factor of safety of 2, the allowable yield stress is:

[
\sigma_{\text{allow}}=\frac{250}{2}=125\text{ MPa}
]

The calculated tensile and compressive stresses under pedestrian loading are:

[
\sigma_t=\frac{7.875\text{ kN}}{144\text{ mm}^2}=54.69\text{ MPa}
]

[
\sigma_c=\frac{9.0\text{ kN}}{144\text{ mm}^2}=62.50\text{ MPa}
]

The corresponding factors of safety against yielding are 4.57 in tension and 4.00 in compression. Both exceed the required minimum of 2.

7. Deflection Analysis
7.1 Unit-Load Method
The unit-load method was used to determine the vertical deflection at joint G, located at the center of the truss.
![Deflection](/assets/images/pedestrian-bridge/deflection.jpg)
7.2 Pedestrian-Load Deflection
The calculated vertical deflection at joint G is:

[
\delta_G=5.72\text{ mm}
]

This is below the allowable deflection of 25 mm, so the preliminary design passes the pedestrian-load deflection check.

8. Self-Weight and Updated Structural Analysis
8.1 Truss Self-Weight
The self-weight of the main truss members was incorporated into the final design verification.
![Weight Calculations](/assets/images/pedestrian-bridge/weight1.jpg)
![Weight Calculations](/assets/images/pedestrian-bridge/weight2.jpg)
![Weight Calculations](/assets/images/pedestrian-bridge/weightsum.jpg)
![Weight Calculations](/assets/images/pedestrian-bridge/weightdeflection.jpg)
The calculated mass of one longitudinal truss is approximately 50.102 kg, corresponding to a weight of 0.4915 kN. The weight of each member is distributed equally to its two end joints.

The resulting support reactions, including pedestrian loading and truss self-weight, are:

[
E_y=I_y=7.746\text{ kN}
]
8.2 Updated Member Forces and Stress Checks
After incorporating self-weight, the updated maximum member forces are:
- Maximum tension: 8.160 kN
- Maximum compression: 9.305 kN
The corresponding axial stresses are:

[
\sigma_t=56.67\text{ MPa}
]

[
\sigma_c=64.62\text{ MPa}
]

The updated factors of safety against yielding are 4.41 in tension and 3.87 in compression. Both remain above the required minimum of 2.
8.3 Updated Deflection


Including the self-weight of the truss members, the updated vertical deflection at joint G is approximately:

[
\delta_G=5.92\text{ mm}
]

The deflection increases slightly from 5.72 mm to 5.92 mm, but remains below the allowable limit of 25 mm.

9. Final Design and Conclusions

The final preliminary design uses a symmetric, four-panel Warren-type truss with a 12 m span, 2.5 m height, and 2 m bridge width. Two identical longitudinal trusses support the bridge deck and are connected by floor beams.

After comparing three material and cross-sectional configurations, a 20 × 20 × 2 mm square hollow section made from A36 structural steel was selected. This configuration reduces material usage compared with a solid square section while retaining the stiffness and strength of steel.

The structural analysis was conducted using the method of joints. Under the 30 kN pedestrian load, each longitudinal truss carries 15 kN. The self-weight of the main truss members was subsequently included by distributing each member's weight to its end joints.

Including self-weight, the maximum tensile force was approximately 8.16 kN, and the maximum compressive force was approximately 9.305 kN. The corresponding axial stresses were 56.67 MPa in tension and 64.62 MPa in compression. The calculated factors of safety against yielding were 4.41 and 3.87, respectively, exceeding the required minimum of 2.

The vertical deflection at the center of the bridge was approximately 5.92 mm, below the allowable limit of 25 mm. The estimated mass of the two main longitudinal trusses was 100.21 kg.

Overall, the selected configuration satisfies the specified geometric requirements, axial yielding criteria, and vertical deflection limit under the analyzed loading conditions. Further development should include the design of floor beams, connections, and deck components, along with any additional stability checks required by the project specifications. Buckling was not included in this analysis. Although the compressive stresses were checked against the allowable yield stress of A36 structural steel, this does not verify the stability of compression members against buckling. Therefore, the calculated factors of safety represent yielding resistance only and do not account for possible buckling failure. A separate buckling analysis would be required to fully verify the compression members.The estimated mass and structural performance should be updated once these components are incorporated.



---
layout: project
title: Torque Wrench design report
description: "MAE 3270 - Applying ANSYS to analyze the stress and deflection of a torque wrench and improve the design"
image: /assets/images/ansys_stress_concentration.png

---
## MAE 3270 - Mechanics of Materials

*Completed in collaboration with Amina Lesbekova.*

## The Baseline Design

### Results

The baseline torque wrench uses M42 steel and is subjected to a rated torque of 600 in-lbf. The analytical model treats the wrench as a rectangular cantilever beam.

| Parameter | Value |
|---|---:|
| Material | M42 steel |
| Rated torque, <i>M</i> | 600 in-lbf |
| Load arm, <i>L</i> | 16 in |
| Width, <i>h</i> | 0.45 in |
| Thickness, <i>b</i> | 0.50 in |
| Young's modulus, <i>E</i> | 32 Msi |
| Poisson's ratio | 0.29 |

#### Hand calculations

The applied force is

<p align="center">P = M / L = 600 / 16 = 37.5 lbf.</p>

The cross-sectional moment of inertia is

<p align="center">I = bh<sup>3</sup> / 12 = (0.50)(0.45)<sup>3</sup> / 12 = 0.003796875 in<sup>4</sup>.</p>

The maximum nominal bending stress is

<p align="center">σ<sub>max</sub> = Mc / I = 6M / (bh<sup>2</sup>) = 6(600) / [(0.50)(0.45)<sup>2</sup>] = 35.56 ksi.</p>

The load point deflection is

<p align="center">δ = PL<sup>3</sup> / (3EI) = 4ML<sup>2</sup> / (Ebh<sup>3</sup>) = 4(600)(16)<sup>2</sup> / [(32 × 10<sup>6</sup>)(0.50)(0.45)<sup>3</sup>] = 0.4214 in.</p>

#### Finite element analysis (FEM)

The ANSYS baseline model gives a maximum longitudinal normal stress of 67,172 psi and a minimum normal stress of -66,681 psi. The maximum total deformation occurs at the load end and is 0.4667 in. The directional displacement was reported to have the same magnitude.

| Result | Hand calculation | FEM | FEM relative to hand calculation |
|---|---:|---:|---:|
| Maximum normal stress | 35.56 ksi | 67.172 ksi | +88.9% |
| Load point deflection | 0.4214 in | 0.4667 in | +10.7% |

### Questions

#### 1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?

<p align="center">(67,172 − 35,555.56) / 35,555.56 × 100% = 88.9%.</p>

The maximum normal stress obtained from FEM was 67.172 ksi, approximately 88.9% higher than the analytical prediction of 35.56 ksi. This difference can be attributed to the local stress concentration at the junction between the square drive and the wrench handle, where the geometry changes abruptly. The analytical cantilever model assumes a uniform rectangular cross-section and does not account for localized stresses at the drive junction.

The FEM contour shows that the maximum tensile and compressive stresses occur near this junction. A stress value of approximately 33.35 ksi is indicated farther along the bar, which is closer to the nominal analytical bending stress. A comparison at an identical location would be necessary to quantify agreement precisely. Mesh convergence would also be needed to establish whether the peak is singular.

#### 2. How do the FEM and hand-calculated displacements compare? If they differ, why?

<p align="center">(0.4667 − 0.4214) / 0.4214 × 100% ≈ 10.7%.</p>

The FEM predicts a load point deflection of 0.4667 in, approximately 10.7% greater than the hand-calculated deflection of 0.4214 in. One likely explanation is that the analytical cantilever model assumes a perfectly fixed cross-section, while the FEM constrains the square drive. Local deformation near the drive junction and shear deformation may contribute to the additional flexibility.

Both results are below the minimum required deflection of 1 in at the rated torque of 600 in-lbf. Therefore, the baseline design does not satisfy the required sensitivity criterion, motivating the development of an improved design.

## The final design

The final design is a 7075-T6 aluminum bar, 20.5 in long, 0.52 in wide and 0.68 in thick, which deflects 1.24 in at 600 in-lbf in the FEM and weighs 0.73 lb.

## Design and CAD

The wrench is a cantilever bar with a 3/8 in square drive at one end and a 30 lbf load at the other. The load arm <i>L</i> is measured from the drive center to the load point.

| Dimension | Value |
|---|---:|
| Bar length | 20.5 in |
| Load arm (drive center to load point) | 20.0 in |
| Bar width, <i>h</i> (bending direction) | 0.52 in |
| Bar thickness, <i>b</i> | 0.68 in |
| Drive square | 0.375 × 0.375 in |
| Drive height above bar | 0.4 in |
| Drive center from bar end | 0.5 in |
| Drive offset from each side edge | 0.0725 in |

<p align="center">
  <img src="/fa25-portfolio-fm467-droid/assets/images/torque_wrench_CAD.png" style="max-width:900px; width:100%; height:auto;" alt="Figure 1. CAD model of the redesigned torque wrench.">
</p>

<p align="center"><em>Figure 1. CAD model of the redesigned torque wrench.</em></p>

<p align="center">
  <img src="/fa25-portfolio-fm467-droid/assets/images/torque_wrench_top.png" style="max-width:850px; width:100%; height:auto;" alt="Figure 2. Top view of the torque wrench showing the key design dimensions.">
</p>

<p align="center"><em>Figure 2. Top view of the torque wrench showing the key design dimensions.</em></p>

<p align="center">
  <img src="/fa25-portfolio-fm467-droid/assets/images/torque_wrench_drive.png" style="max-width:500px; width:100%; height:auto;" alt="Figure 3. Close-up of the 3/8-inch square drive geometry.">
</p>

<p align="center"><em>Figure 3. Close-up of the 3/8-inch square drive geometry.</em></p>

The sizing came from a cantilever model. A rated torque of <i>M</i> = 600 in-lbf at <i>L</i> = 20 in gives a tip force of 30 lbf.

<p align="center">P = M / L = 600 / 20 = 30 lbf</p>

<p align="center">σ = 6M / (bh<sup>2</sup>) = 6(600) / [(0.68)(0.52)<sup>2</sup>] ≈ 19.6 ksi</p>

<p align="center">δ = 4ML<sup>2</sup> / (Ebh<sup>3</sup>) = 4(600)(20)<sup>2</sup> / [(10 × 10<sup>6</sup>)(0.68)(0.52)<sup>3</sup>] ≈ 1.00 in</p>

The allowable stress is the smallest of yield strength divided by 2, the fatigue strength at 100,000 cycles divided by 1.5, and the fracture limit for a 0.04 in crack. Fatigue controls at about 20 ksi. The hand-calculated safety factors are approximately 3.4 for strength, 3.1 for crack growth, and 1.5 for fatigue.

## Material Selection

The bar is made of 7075-T6 aluminum. It combines high strength with low density, so the bar can be thin enough to deflect 1 in at 600 in-lbf while staying under the stress and fatigue limits. Values are from Granta, taking the conservative end of each range.

| Property | Value |
|---|---:|
| Young's modulus, <i>E</i> | 10 Msi |
| Poisson's ratio | 0.33 |
| Yield strength | 66.7 ksi |
| Fatigue strength (100,000 cycles, <i>R</i> = −1) | Approximately 30 ksi |
| Fracture toughness, <i>K</i><sub>IC</sub> | 24.2 ksi√in |
| Density | 0.1 lb/in³ |

Yield strength is used because 7075-T6 is ductile. The fatigue strength at 100,000 cycles sets the allowable stress because the wrench sees fully reversed loading of 600 in-lbf for that many cycles. The FEM uses the same Young's modulus and Poisson's ratio.

## Loads and Boundary Conditions

The FEM was run in ANSYS Mechanical using US Customary units. The geometry consists of three bodies: the bar and the drive split into two pieces, joined by bonded contact. All three use 7075-T6 aluminum.

- **Fixed support:** Zero displacement (0, 0, 0 in) on eight faces of

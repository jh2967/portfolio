---
layout: project
title: Lightweight Pedestrian Bridge Optimization
description: Structural analysis and mass optimization of a 12-meter pedestrian truss bridge.
technologies:
  - Structural Analysis
  - Engineering Design
  - Google Sheets
  - Design Optimization
featured: true
image: https://jh2967.github.io/portfolio/assets/images/pedestrian-bridge/pedestrian-bridge.png
imagealt: Engineering drawing of the optimized Pratt truss pedestrian bridge
---

## Executive Summary

This project was completed as part of ENGRD 2020:
Statics and Mechanics of Solids at Cornell University.

The objective was to design a lightweight pedestrian
bridge spanning a 12-meter gorge while satisfying
structural strength and deflection requirements.

Three truss configurations were initially considered:
Pratt, Warren, and Howe. A Pratt truss was selected
for further analysis and optimization.

Through iterative cross-sectional optimization,
the total truss mass was reduced from 501.50 kg
to 146.75 kg, representing a 70.74% reduction
in material mass.

### Final Design Results

| Parameter | Final Design |
| Bridge span | 12 m |
| Truss height | 3 m |
| Bridge width | 2 m |
| Pedestrian load | 30 kN |
| Total truss mass | 146.75 kg |
| Mass reduction | 70.74% |
| Minimum factor of safety | 2.047 |
| Midpoint deflection | 4.26 mm |

## Design Requirements

The bridge was designed according to the following
project specifications:

| Parameter | Requirement |
|---|---|
| Bridge span | 12 m |
| Truss height | 2–3 m |
| Bridge width | 2 m |
| Pedestrian load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Supports | Pin and roller |
| Configuration | Planar, pin-jointed truss |

The primary design objective was to minimize
structural mass while satisfying the specified
strength and stiffness constraints. Member
self-weight was included in the structural analysis.

## Concept Development

Three truss configurations were considered during
the initial design phase: Pratt, Warren, and Howe.

### Pratt Truss

![Pratt truss sketch]({{ site.baseurl }}/assets/images/pedestrian-bridge/pratt.png)

The Pratt truss primarily places its diagonal members
in tension under typical downward loading, reducing
the need for heavier diagonal members to resist buckling.

### Warren Truss

![Warren truss sketch]({{ site.baseurl }}/assets/images/pedestrian-bridge/warren.png)

The Warren truss uses a triangular configuration
with relatively few members. Its diagonals can
experience both tension and compression.

### Howe Truss

![Howe truss sketch]({{ site.baseurl }}/assets/images/pedestrian-bridge/howe.png)

The Howe truss generally places its diagonal members
in compression, increasing their susceptibility
to buckling.

### Configuration Selection

The Pratt truss was selected for further development
because its longer internal diagonal members primarily
experience tension under the specified pedestrian loading.

This configuration provides an opportunity to reduce
material usage by using smaller cross sections for
tension members while selectively reinforcing
compression members.

## Baseline Design

### Truss Geometry

The baseline design consists of two identical
longitudinal Pratt trusses separated by a distance
of 2 meters.

Each truss consists of 21 members and 12 joints,
with a pin support at one end and a roller support
at the opposite end.


| Geometric Parameter | Value |
| Span | 12 m |
| Height | 3 m |
| Panel width | 2 m |
| Horizontal member length | 2 m |
| Vertical member length | 3 m |
| Diagonal member length | 3.606 m |
| Diagonal angle | 56.31° |
| Members per truss | 21 |
| Joints per truss | 12 |

### Material Selection

ASTM A500 Grade C structural steel was selected
for its strength, stiffness, and suitability
for hollow structural sections.

The following nominal material properties were
assumed throughout the analysis:

| Material Property | Value |
| Young's modulus | 200 GPa |
| Yield strength | 345 MPa |
| Density | 7,850 kg/m³ |

### Cross-Section Selection

Square hollow sections were selected because they
provide bending stiffness in both principal
directions while using less material than solid
square sections of the same outer dimensions.

The baseline design used a uniform cross section
of 50 × 50 × 3 mm for all members.

## Structural Analysis

### Loading Conditions

The total uniformly distributed pedestrian load
of 30 kN was divided equally between the two
longitudinal trusses.

Each truss therefore supports a pedestrian load
of 15 kN, equivalent to a distributed load of
1.25 kN/m.

The distributed load was converted into equivalent
concentrated loads at the bottom chord joints.

| Joint | Pedestrian Load (kN) |
|---|---:|
| A | 1.25 |
| B | 2.50 |
| C | 2.50 |
| D | 2.50 |
| E | 2.50 |
| F | 2.50 |
| G | 1.25 |
| Total | 15.00 |

### Free-Body Diagram and Support Reactions

![Free-body diagram]({{ site.baseurl }}/assets/images/pedestrian-bridge/free-body-diagram.png)

Using static equilibrium and symmetry, the initial
vertical support reactions were calculated to be
7.50 kN at each support, excluding member self-weight.

The horizontal support reaction was zero.

### Method of Joints

The method of joints was used to determine the
internal axial force in each truss member.

Horizontal and vertical force equilibrium were
applied at each joint. Symmetry reduced the number
of independent calculations required.

Positive forces represent tension, while negative
forces represent compression.

![Member force calculations]({{ site.baseurl }}/assets/images/pedestrian-bridge/member-calculations.png)

### Initial Member Forces

| Members | Axial Force (kN) |
|---|---:|
| AB, FG | 4.167 |
| BC, EF | 4.167 |
| CD, DE | 6.667 |
| AH, GL | -7.512 |
| BH, FL | 2.500 |
| CH, EL | 4.507 |
| HI, KL | -6.667 |
| CI, EK | -1.250 |
| ID, KD | 1.502 |
| IJ, JK | -7.500 |
| DJ | 0.000 |

### Incorporation of Self-Weight

Member self-weight was calculated using material
density, cross-sectional area, and member length.

Half of each member's weight was assigned to
each of its connecting joints as an equivalent
vertical load.

A parametric spreadsheet was developed to
automatically update joint loads, support reactions,
and internal member forces whenever cross-sectional
dimensions were modified.

This allowed self-weight to be included throughout
the iterative optimization process rather than
being treated as a constant load.

For the baseline design, including self-weight
increased each vertical support reaction from
7.50 kN to approximately 8.73 kN.

## Stress and Buckling Analysis

Each member was evaluated for axial yielding.
Compression members were additionally evaluated
for Euler buckling.

### Cross-Sectional Properties

For a square hollow section with outer width b
and wall thickness t:

- Cross-sectional area: A = b² − (b − 2t)²
- Moment of inertia: I = [b⁴ − (b − 2t)⁴] / 12

These properties were automatically recalculated
in Google Sheets whenever the member dimensions
were modified.

### Axial Stress and Yielding

Axial stress was calculated by dividing the
internal member force by its cross-sectional area.

- Axial stress: σ = F/A
- Yielding factor of safety: FS = σy / |σ|

A minimum factor of safety of 2.0 was required
for all members.

### Euler Buckling

Compression members were evaluated using Euler's
critical buckling load:

Pcr = π²EI / (KL)²

Where:

- E = Young's modulus
- I = cross-sectional moment of inertia
- K = effective length factor
- L = member length

An effective length factor of K = 1 was assumed
because the truss connections were modeled as
ideal pins.

The buckling factor of safety was calculated
by dividing the critical buckling load by the
magnitude of the compressive member force.

### Governing Factor of Safety

For tension members, yielding governed the
factor of safety.

For compression members, the smaller of the
yielding and buckling factors of safety was used.

### Baseline Results

Including member self-weight, the uniform
50 × 50 × 3 mm baseline design produced
the following results:

| Parameter | Baseline Result |
| Total truss mass | 501.50 kg |
| Maximum compressive force | 8.85 kN |
| Minimum factor of safety | 3.58 |
| Required factor of safety | 2.00 |

The baseline design exceeded the required
factor of safety, indicating an opportunity
to reduce structural mass through selective
cross-sectional optimization.

## Deflection Analysis

In addition to strength requirements, the bridge
was subject to a maximum allowable vertical
deflection of 25 mm.

The virtual work method was used to calculate
the vertical displacement at the midpoint of
the truss, located at joint D.

### Virtual Work Method

A downward unit load was applied at joint D
in a separate virtual loading case.

The method of joints was then used to determine
the virtual axial force in each member.

![Virtual work calculations]({{ site.baseurl }}/assets/images/pedestrian-bridge/virtual-work.png)

The midpoint deflection was calculated using:

δ = Σ(NnL / AE)

Where:

- N = Member force under actual loading
- n = Member force under a virtual unit load
- L = Member length
- A = Cross-sectional area
- E = Young's modulus

The individual member contributions were
calculated and summed in Google Sheets.

### Virtual Member Forces

| Members | Virtual Force |
| AB, FG | 0.3333 |
| BC, EF | 0.3333 |
| CD, DE | 0.6667 |
| AH, GL | -0.6009 |
| BH, FL | 0.0000 |
| CH, EL | 0.6009 |
| HI, KL | -0.6667 |
| CI, EK | -0.5000 |
| ID, KD | 0.6009 |
| IJ, JK | -1.0000 |
| DJ | 0.0000 |

### Baseline Deflection Results

| Loading Condition | Midpoint Deflection |
| Pedestrian load only | 1.23 mm |
| Pedestrian load and self-weight | 1.46 mm |
| Maximum allowable deflection | 25.00 mm |

The baseline midpoint deflection was substantially
below the allowable limit, indicating significant
potential for material reduction.

The spreadsheet automatically recalculated
midpoint deflection as member cross sections
and self-weight changed during optimization.

## Design Optimization

### Parametric Spreadsheet
[View the complete engineering analysis spreadsheet](https://docs.google.com/spreadsheets/d/1tHZ8cpb4P4o_ivTnAezvDJDkVP-eYDgp6TmokD295Qs/edit?gid=0#gid=0)
A parametric engineering spreadsheet was developed
in Google Sheets to evaluate the structural
performance of different member cross sections.

The spreadsheet automatically calculated:

- Cross-sectional area
- Area moment of inertia
- Member self-weight
- Joint loads and support reactions
- Internal member forces
- Axial stress
- Yielding factor of safety
- Euler buckling factor of safety
- Governing factor of safety
- Midpoint deflection
- Total truss mass

Conditional formatting was used to identify
members approaching or falling below the
minimum required factor of safety.

### Baseline Design

The initial design used uniform 50 × 50 × 3 mm
square hollow sections for all members.

Although the baseline design satisfied the
calculated strength and midpoint deflection
requirements, many members had excess structural
capacity.

### Iteration 1: Unconstrained Optimization

The first optimization iteration focused on
minimizing mass by individually reducing member
cross-sectional dimensions while maintaining
a minimum factor of safety of 2.0.

This iteration achieved a total truss mass of
86.04 kg, representing an 82.85% reduction
relative to the baseline.

However, several members required extremely
small cross sections and thin walls, raising
concerns regarding manufacturability,
connection design, and durability.

This configuration was therefore rejected
in favor of a more practical design.

### Iteration 2: Practical Optimization

Additional geometric constraints were introduced
to improve the practicality of the design:

- Minimum outer width of 20 mm
- Minimum wall thickness of 1.5 mm
- Outer width increments of 5 mm
- Wall thickness increments of 0.5 mm

These constraints increased structural mass
relative to the first iteration but improved
stiffness and reduced the use of impractically
small cross sections.

### Design Iteration Comparison

| Parameter | Baseline | Iteration 1 | Iteration 2 |
| Total mass (kg) | 501.50 | 86.04 | 146.75 |
| Minimum factor of safety | 3.580 | 2.028 | 2.047 |
| Midpoint deflection (mm) | 1.46 | 12.89 | 4.26 |
| Mass reduction | 0% | 82.85% | 70.74% |

Iteration 2 was selected as the final design
because it provided a better balance between
structural efficiency, stiffness, and practical
cross-sectional dimensions.

Compared with Iteration 1, Iteration 2 reduced
midpoint deflection by approximately 67%.

Compared with the baseline, the final design
eliminated approximately 354.75 kg of
structural steel.

The optimization was performed iteratively
rather than through a formal mathematical
optimization algorithm. Therefore, the final
design represents an improved feasible candidate
rather than a proven global minimum.

## Conclusion
![Final Design]({{ site.baseurl }}/assets/images/pedestrian-bridge/final-design.png)
This project investigated the structural design
and mass optimization of a 12-meter pedestrian
truss bridge.

Through static equilibrium, axial stress analysis,
Euler buckling calculations, and the virtual work
method, a parametric spreadsheet was developed to
evaluate structural performance as member
cross sections were modified.

The final design achieved:

- A 70.74% reduction in structural mass
- A total truss mass of 146.75 kg
- A minimum factor of safety of 2.047
- A calculated midpoint deflection of 4.26 mm
- A reduction from uniform member dimensions
  to four strategically selected cross sections

The optimization process demonstrated the
importance of balancing theoretical structural
efficiency with practical engineering constraints.

While the first optimization iteration achieved
a lower mass, the second iteration provided
greater stiffness and more practical member
dimensions.

The project illustrates how structural mechanics
and parametric modeling can be combined to
develop lightweight engineering designs through
iterative analysis and informed decision making.
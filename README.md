# Beam & Shaft Calculator

A browser-based calculator for two core Mechanics of Materials problems:

- **Beams:** support reactions, shear (V) and bending moment (M) diagrams, and bending stress (σ = Mc/I) for statically determinate beams
- **Shafts:** torsional shear stress (τ = Tc/J) and angle of twist (φ = TL/GJ) for solid and hollow circular shafts

**Live demo:** https://kennethporterii.github.io/beam-shaft-calculator/

## Features

### Beam
- Simply supported, overhanging, and cantilever beams
- Point loads, uniformly distributed loads, and couple moments
- Free-body sketch with computed reactions
- Shear and moment diagrams with labeled peak values and a slider for reading V and M at any section
- Maximum shear, maximum positive and negative moment, and their locations
- Optional rectangular-section bending stress, with a check against an allowable stress
- Step-by-step equilibrium solution

### Shaft
- Solid or hollow circular sections
- Torque entered directly, or calculated from power and rotational speed (T = P / 2πf)
- Polar moment of inertia, maximum and inner-surface shear stress, and angle of twist
- Material presets (steel, aluminum, brass, titanium) or a custom shear modulus
- Optional check against an allowable shear stress
- Cross-section and shear-stress distribution sketches
- Step-by-step solution with values substituted

## Verification

The calculation engine was checked against 22 hand-calculated cases, including:

| Case | Expected result |
|---|---|
| Simply supported beam, center point load P | M_max = PL/4 |
| Simply supported beam, full uniform load w | M_max = wL²/8 at midspan |
| Cantilever beam, tip load P | M_wall = −PL |
| Cantilever beam, full uniform load w | M_wall = −wL²/2 |
| Overhanging beam with a load at the free end | Negative reaction at the pin and hogging moment over the roller |
| Applied couple moment | Jump in the moment diagram equal to the couple |
| Solid and hollow shafts | τ = Tc/J and φ = TL/GJ |

## Assumptions

- Statically determinate beams only, with vertical loads
- Linear-elastic material
- Circular shafts only, with uniform torque, section, and material along the length
- Stress concentrations are not included

## Built with

HTML, CSS, and vanilla JavaScript. There are no libraries and no build step: everything runs in one `index.html` file.

---

Built by Kenneth Porter, Civil Engineering, Morgan State University.

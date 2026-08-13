# ExESS.jl

**Extraterrestrial Exosphere and Surface Simulations**

ExESS.jl is a Julia library for numerical models of surface-bounded exospheres. It provides coordinate types, particle trajectories, velocity and surface distributions, spherical grids, planetary constants, and selected literature-based models.

## Installation

```julia
using Pkg
Pkg.add(url="https://github.com/Smolkaa/ExESS.jl.git")

using ExESS
```

New users should start with **[[Getting Started]]**.

## Wiki

| Page | Contents |
|---|---|
| **[[Getting Started]]** | Minimal particle-trajectory example |
| **[[Coordinates and Conventions]]** | Coordinate types and conversions |
| **[[Trajectories]]** | Numerical and analytic trajectory functions |
| **[[Drivers and Distributions]]** | Maxwellian, surface, PSD, and chemistry helpers |
| **[[Grids]]** | Spherical surface and volume grids |
| **[[Planetary Models and Constants]]** | Moon, Mercury, and Ceres |
| **[[Utilities and Reference]]** | Constants, conversions, geometry, and miscellaneous functions |
| **[[Migration Guide]]** | Important API changes from older versions |

## Units

Unless stated otherwise, ExESS uses SI units:

- distance: m
- mass: kg
- time: s
- velocity: m/s
- temperature: K
- energy: J
- angle: rad

Literature-based functions list their source where relevant. ExESS implements these formulations for use in numerical models; the original publications remain the scientific reference.

Questions: **A. Peschel** — `a.peschel@tum.de`

**Extraterrestrial Exosphere and Surface Simulations**

ExESS.jl is a Julia library for numerical models of surface-bounded exospheres. It provides coordinate types, particle trajectories, velocity and surface distributions, spherical grids, planetary constants, and selected literature-based models.

A typical particle-based calculation samples a source at the surface, assigns a launch velocity, follows the particle through the exosphere, and accumulates its residence time or next surface interaction. The package provides the numerical building blocks for these steps; the physical source, loss, and surface-interaction model remains explicit in the user's simulation.

## Installation

```julia
using Pkg
Pkg.add(url="https://github.com/Smolkaa/ExESS.jl.git")

using ExESS
```

> [!TIP]
> New users should start with **[[Getting Started]]**.

## Wiki

| Page | Contents |
|---|---|
| **[[Getting Started]]** | Minimal particle-trajectory example |
| **[[API Overview]]** | Alphabetical list of the public API |
| **[[Coordinates and Conventions]]** | Coordinate types and conversions |
| **[[Trajectories]]** | Numerical and analytic trajectory functions |
| **[[Drivers and Distributions]]** | Maxwellian, surface, PSD, and chemistry helpers |
| **[[Grids]]** | Spherical surface and volume grids |
| **[[Planetary Models and Constants]]** | Moon, Mercury, and Ceres |
| **[[Utilities and Reference]]** | Constants, conversions, geometry, and miscellaneous functions |
| **[[Frequently Asked Questions]]** | Short answers to recurring modeling and API questions |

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

## API reference

See **[[API Overview]]** for the complete alphabetical list of exported functions, types, and constants.

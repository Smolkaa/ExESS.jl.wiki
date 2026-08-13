# Getting Started

This example installs ExESS, defines a particle state, and integrates one trajectory.

## 1. Install and load

```julia
using Pkg
Pkg.add(url="https://github.com/Smolkaa/ExESS.jl.git")

using ExESS
```

## 2. Define an initial state

Positions and velocities can be given with ExESS coordinate types:

```julia
x0 = GlobalSphericalPosition(
    LUNAR_RADIUS + 1.0,  # radius [m]
    0.0,                 # theta [rad]
    0.0,                 # phi [rad]
)

v0 = LocalCartesianVelocity(
    500.0,
    0.0,
    500.0,
)
```

The meaning of the axes is determined by the reference frame you choose. See **[[Coordinates and Conventions]]**.

## 3. Integrate the trajectory

```julia
sol = trajectory(x0, v0)
```

`trajectory` returns a SciML `ODESolution`. The default acceleration is central gravity.

Extract the position and velocity at any solution time:

```julia
t = sol.t[end]

x = GlobalSphericalPosition(sol, t)
v = LocalCartesianVelocity(sol, t)
```

Or extract them in global Cartesian coordinates:

```julia
x_cart = GlobalCartesianPosition(sol, t)
v_cart = GlobalCartesianVelocity(sol, t)
```

## 4. Analytic ballistic helpers

If only the landing position or flight time is needed:

```julia
x_surface = GlobalSphericalPosition(LUNAR_RADIUS, 0.0, 0.0)

x_land = landing_position(x_surface, v0)
tof = time_of_flight(x_surface, v0)
```

For more options, continue with **[[Trajectories]]**.

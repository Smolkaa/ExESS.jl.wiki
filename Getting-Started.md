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

## API reference

The entries below reproduce the source docstrings for the API used on this page.

<details>
<summary><code>GlobalSphericalPosition</code></summary>

```text
[1] GlobalSphericalPosition(r::Real, theta::Real, phi::Real)
[2] GlobalSphericalPosition(X::Tuple)
[3] GlobalSphericalPosition(X::AbstractVector)
[4] GlobalSphericalPosition(x::AbstractGlobalPosition)

Three dimensional, global, spherical position vector [1].
Converts tuples, vector or other position type into `GlobalSphericalPosition` [2,3,4].

In a planetary context, global spherical coordinates are defined as follows:
- the r-axis points towards the Sun (from the central body's center to the subsolar point)
- the theta-angle describes positive longitudes (east)
- the phi-angle describes positive latitudes (north)

The subsolar point is defined as `R, 0, 0` where `R` is the radius of the central body.
```

</details>

<details>
<summary><code>landing_position</code></summary>

```text
landing_position(x0, v0; kwargs...)

Calculates the landing position of a particle starting at position `x0` (global spherical
coordinates: radius, longitude, latitude), with initial velocity `v0` (local cartesian
coordinates: x (east), y (north), z (up)), flying on a ballistic trajectory, i.e., only
influenced by graviational forces. Returns the landing position as a tuple of global
spherical coordinates (radius, longitude, latitude). Returns `(NaN, NaN, NaN)` if the
particle escapes.

# Arguments
- `x0::Tuple` or `x0::AbstractVector` or `x0::AbstractPosition`: Initial position in global spherical coordinates.
- `v0::Tuple` or `v0::AbstractVector` or `v0::AbstractVelocity`: Initial velocity in local cartesian coordinates.

# Key-Word Arguments
- `m::Real=LUNAR_MASS`: mass of central object (kg).
```

</details>

<details>
<summary><code>LocalCartesianVelocity</code></summary>

```text
[1] LocalCartesianVelocity(x::Real, y::Real, z::Real)
[2] LocalCartesianVelocity(V::Tuple)
[3] LocalCartesianVelocity(V::AbstractVector)
[4] LocalCartesianVelocity(v::LocalCartesianVelocity)
[6] LocalCartesianVelocity(x::AbstractGlobalPosition, v::AbstractVelocity)

Three dimensional velocity vector in a local cartesian coordinate system [1].
Converts tuples, vector or other velocity type into `LocalCartesianVelocity` [2,3,4,5,6].

In planetary contexts, local cartesian coordinates are defined as follows:
- the x-axis is tangent to the surface, pointing towards positive longitude (east)
- the y-axis is tangent to the surface, pointing towards positive latitude (north)
- the z-axis is pointing radially outwards

**Notes**
- type-stability cannot be guaranteed for integer subtypes of `AbstractGlobalPosition` in [5]
```

</details>

<details>
<summary><code>time_of_flight</code></summary>

```text
time_of_flight(x0, v0; kwargs...)

Calculates the time of flight of a particle on a ballistic trajectory, starting at position
`x0` (global spherical coordinates: radius, longitude, latitude), with initial velocity `v0`
(local cartesian coordinates: x (east), y (north), z (up)). Returns the time of flight in
seconds. Returns `NaN` if the particle escapes.

# Arguments
- `x0::Tuple` or `x0::AbstractVector` or `x0::AbstractPosition`: Initial position in global spherical coordinates.
- `v0::Tuple` or `v0::AbstractVector` or `v0::AbstractVelocity`: Initial velocity in local cartesian coordinates.

# Key-Word Arguments
- `m::Real=LUNAR_MASS`: mass of central object (kg).
```

</details>

<details>
<summary><code>trajectory</code></summary>

```text
trajectory(x0, v0; kwargs...)

Calculate the trajectory of a particle starting at position `x0` (global cartesian
coordinates), with initial velocity `v0` (global cartesian coordinates), given the
acceleration function `ddx` (global cartesian coordinates). Returns a `ODESolution` object
as the trajectory.

# Arguments
- `x0::Tuple` or `x0::AbstractVector` or `x0::AbstractPosition`: Initial position of the particle in global cartesian coordinates.
- `v0::Tuple` or `v0::AbstractVector` or `v0::AbstractVelocity`: Initial velocity of the particle in global cartesian coordinates.

# Key-Word Arguments
- `alg=Tsit5()`: Numerical solver algorithm.
- `ddx::Function=ddx_gravity`: Acceleration function of the particle in glob. cart. coords.
- `rmin::Real=LUNAR_RADIUS`: Minimum radius of computational domain (m).
- `rmax::Real=1e9`: Maximum radius of computational domain (m).
- `tspan::Tuple=(0f0,1f10)`: Time span of the integration ((s), (s)).

# Notes
- 16-bit types are not accurate enough and will be promoted (no type-stability).
- The integration terminates if either the minimum or maximum radius is exceeded or if the end of the time span is reached.
```

</details>

ExESS can be used to follow individual particles through a surface-bounded exosphere. In a collisionless or weakly collisional exosphere, particle transport is often described as a sequence of ballistic hops between surface interactions. The trajectory therefore connects source processes at the surface to redistribution, escape, and the time particles spend in the exosphere.

This guide follows one particle from its initial state to a sampled trajectory. More complete source, loss, and surface-interaction models can be built around the same API.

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
    LUNAR_RADIUS + 1.0,  # radius (m)
    0.0,                 # theta (rad)
    0.0,                 # phi (rad)
)

v0 = LocalCartesianVelocity(
    500.0,
    0.0,
    500.0,
)
```

> [!NOTE]
> The small radial offset places the numerical initial condition just above the default lower boundary. The physical meaning of the axes is determined by the reference frame you choose; see **[[Coordinates and Conventions]]**.

## 3. Integrate the trajectory

```julia
sol = trajectory(x0, v0)
```

`trajectory` solves the particle motion and returns a SciML `ODESolution`. With the default acceleration, the motion is governed by central gravity.

The trajectory matters because it determines where a particle can travel, whether it remains gravitationally bound, and how long it occupies different regions of the exosphere.

Extract the state at one time:

```julia
t = sol.t[end]

x = GlobalSphericalPosition(sol, t)
v = LocalCartesianVelocity(sol, t)
```

or in global Cartesian coordinates:

```julia
x_cart = GlobalCartesianPosition(sol, t)
v_cart = GlobalCartesianVelocity(sol, t)
```

## 4. Sample the trajectory

The SciML solution is interpolatable, so the trajectory can be sampled at arbitrary times. A regularly sampled path is useful for inspection or plotting:

```julia
t = collect(range(sol.t[1], sol.t[end], length=200))
X = GlobalSphericalPosition(sol, t)
```

For Monte Carlo accumulation, random sampling avoids always evaluating the same phase of similar trajectories. One simple choice is to prescribe a mean sampling interval:

```julia
dtsample = 5.0
tf = sol.t[end]

Nsamples = max(1, ceil(Int, tf / dtsample))
t = sort(rand(Nsamples)) * tf
dt = vcat(t[1], diff(t))

X_cart = GlobalCartesianPosition(sol, t)
X_sph  = GlobalSphericalPosition(sol, t)
```

`dt[i]` is then the time represented by sample `i`. Summing these residence times inside spatial grid cells provides a simple Monte Carlo estimate of particle occupancy; see **[[Grids]]**.

## 5. A thermal ballistic hop

A common exosphere workflow is to sample a source position, evaluate the local surface temperature, sample an outward thermal velocity, and propagate the particle.

```julia
m = amu2kg(AMU_He)

x_surface = rand(
    GlobalSphericalPosition,
    SolarSurfaceDistribution(LUNAR_RADIUS),
)

T = lunar_surface_temperatures_HURLEY2015(x_surface)

v0 = rand(
    LocalCartesianVelocity,
    MBFluxVelocityDistribution(T, m),
)

x_land = landing_position(x_surface, v0)
tof = time_of_flight(x_surface, v0)

# Start the numerical integration just above the lower boundary.
x0 = GlobalSphericalPosition(
    x_surface.r + 1.0,
    x_surface.theta,
    x_surface.phi,
)
sol = trajectory(x0, v0)
```

> [!IMPORTANT]
> This is a **building block**, not a complete physical model. A full simulation must also specify the particle source rate, surface interaction model, loss processes, spatial/temporal boundary conditions, and normalization.

The pattern is similar to the lunar-helium Monte Carlo example: particles are introduced at the surface, thermally launched, propagated through the exosphere, and sampled along their trajectories before the next surface interaction.

## 6. Analytic ballistic helpers

If only the next landing position or flight time is needed, the analytic helpers avoid integrating the complete path:

```julia
x_land = landing_position(x_surface, v0)
tof = time_of_flight(x_surface, v0)
```

Use `trajectory` when the complete path, a custom acceleration, or spatial sampling is required.

## Further reading

- [Chamberlain (1963), *Planetary Coronae and Atmospheric Evaporation*](https://doi.org/10.1016/0032-0633(63)90122-3) — classical exosphere framework.
- [Grava et al. (2015), *Lunar Exospheric Argon Modeling*](https://doi.org/10.1016/j.icarus.2014.09.029) — example of particle transport modeling in the lunar exosphere.
- [Grava et al. (2020), *LRO/LAMP Observations of the Lunar Helium Exosphere*](https://doi.org/10.1093/mnras/staa3884) — helium exosphere constraints and thermal accommodation.
- [Hurley et al. (2015), *An Analytic Function of Lunar Surface Temperature for Exospheric Modeling*](https://doi.org/10.1016/j.icarus.2014.08.043) — temperature model used in the thermal-hop example.

## API reference

The entries below reproduce the source docstrings for the API used on this page.

<details>
<summary><code>amu2kg</code></summary>

```julia
amu2kg(amu) -> Real

Converts atomic mass unit `amu` into kilo gram.

# Arguments
- `amu::Real`: Atomic mass unit value.
```

</details>

<details>
<summary><code>AMU_He</code></summary>

```julia
AMU_He::Float64 = 4.002602

Average atomic mass of helium in (u).
Value taken from [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).
```

</details>

<details>
<summary><code>GlobalCartesianPosition</code></summary>

```julia
[1] GlobalCartesianPosition(x::Real, y::Real, z::Real)
[2] GlobalCartesianPosition(X::Tuple)
[3] GlobalCartesianPosition(X::AbstractVector)
[4] GlobalCartesianPosition(x::AbstractGlobalPosition)

Three dimensional, global, cartesian position vector [1].
Converts tuples, vector or other position type into `GlobalCartesianPosition` [2,3,4].

In a planetary context, global cartesian coordinates are defined as follows:
- the x-axis points towards the Sun (from the central body's center to the subsolar point)
- the y-axis points towards the positive longitude (east)
- the z-axis points towards the positive latitude (north), completing the coordinate system
```

</details>

<details>
<summary><code>GlobalCartesianVelocity</code></summary>

```julia
[1] GlobalCartesianVelocity(x::Real, y::Real, z::Real)
[3] GlobalCartesianVelocity(V::Tuple)
[4] GlobalCartesianVelocity(V::AbstractVector)
[5] GlobalCartesianVelocity(v::GlobalCartesianVelocity)
[6] GlobalCartesianVelocity(x::AbstractGlobalPosition, v::AbstractVelocity)

Three dimensional velocity vector in a global cartesian coordinate system [1].
Converts tuples, vector or other velocity type into `GlobalCartesianVelocity` [2,3,4,5].

In a planetary context, global cartesian coordinates are defined as follows:
- the x-axis points towards the Sun (from the central body's center to the subsolar point)
- the y-axis points towards the positive longitude (east)
- the z-axis points towards the positive latitude (north), completing the coordinate system

**Notes**
- type-stability cannot be guaranteed for integer subtypes of `AbstractGlobalPosition` in [5]
```

</details>

<details>
<summary><code>GlobalSphericalPosition</code></summary>

```julia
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

```julia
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

```julia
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
<summary><code>lunar_surface_temperatures_HURLEY2015</code></summary>

```julia
lunar_surface_temperatures_HURLEY2015([S], x)
lunar_surface_temperatures_HURLEY2015([S], lon, lat)
lunar_surface_temperatures_HURLEY2015([S], grid)

Calculates the lunar surface temperatures based on the analytic formula given in Hurley et
al. 2015. The input parameters are in spherical, sub-solar coordinates, with the longitude
`lon` in the range (-pi, pi) and the latitude `lat` in the range (-pi/2, pi/2).

# References
- Hurley et al. (2015), An analytic function of lunar surface temperature for exospheric modeling, DOI: 10.1016/j.icarus.2014.08.043
```

</details>

<details>
<summary><code>MBFluxVelocityDistribution</code></summary>

```julia
MBFluxVelocityDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann flux velocity distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `(-Inf, -Inf, 0)` and `(Inf, Inf, Inf)`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>SolarSurfaceDistribution</code></summary>

```julia
SolarSurfaceDistribution{S<:AbstractFloat}
SolarSurfaceDistribution(r)

Custom struct defining a surface distribution based on the influence of the solar wind.
If sampled, returns a solar-wind distributed random point on the Sun-facing surface
(i.e. subsolar longitude in `-pi/2 <= lon <= pi/2`) of a sphere in spherical coordinates
(radius, longitude, latitude).

# Arguments
- `r::Real`: Radius of the central planetary body (m)

# Usage
The distribution is to be used with the statistic functions `cdf`, `pdf`, and `rand`.
```

</details>

<details>
<summary><code>time_of_flight</code></summary>

```julia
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

```julia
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

ExESS provides numerical trajectory integration and analytic ballistic helpers. Particle trajectories are central to many exosphere models because they connect surface launch conditions to transport, escape, and redistribution.

For a collisionless particle, the acceleration determines the path between interactions. A Monte Carlo model can then sample that path to estimate residence time or density in a spatial grid.

## Numerical trajectory integration

```julia
trajectory(x0, v0; kwargs...)
```

Numerically integrates a particle trajectory and returns a SciML `ODESolution`.

`x0` and `v0` may be tuples, ordinary vectors, or ExESS position/velocity types.

```julia
x0 = GlobalSphericalPosition(LUNAR_RADIUS + 1.0, 0.0, 0.0)
v0 = LocalCartesianVelocity(500.0, 0.0, 500.0)

sol = trajectory(x0, v0)
```

Important keyword arguments:

| Keyword | Default | Description |
|---|---|---|
| `ddx` | `ddx_gravity` | Acceleration function |
| `alg` | `Tsit5()` | ODE solver |
| `rmin` | `LUNAR_RADIUS` | Inner radial boundary [m] |
| `rmax` | `1e9` | Outer radial boundary [m] |
| `tspan` | `(0f0, 1f10)` | Integration interval [s] |

> [!NOTE]
> Additional keyword arguments are passed to the SciML solver. The integration stops at `rmin`, `rmax`, or the end of `tspan`.

### Read the solution

```julia
t = sol.t[end]

GlobalCartesianPosition(sol, t)
GlobalSphericalPosition(sol, t)
GlobalCartesianVelocity(sol, t)
LocalCartesianVelocity(sol, t)
```

A vector of times is also accepted.

## Sampling a trajectory

Because the returned solution is interpolatable, it can be sampled independently of the internal ODE solver steps:

```julia
tf = sol.t[end]
t = collect(range(0.0, tf, length=200))

X = GlobalSphericalPosition(sol, t)
V = LocalCartesianVelocity(sol, t)
```

For residence-time accumulation, random times can be useful:

```julia
dtsample = 5.0
Nsamples = max(1, ceil(Int, tf / dtsample))

t = sort(rand(Nsamples)) * tf
dt = vcat(t[1], diff(t))
X = GlobalSphericalPosition(sol, t)
```

The pair `(X[i], dt[i])` can be interpreted as a sampled position and its represented residence time. See **[[Grids]]** for a minimal grid-accumulation example.

## Central gravity

```julia
ddx_gravity(x; m=LUNAR_MASS)
```

Central gravitational acceleration is

$$
\mathbf a(\mathbf r)
=
-\frac{GM}{|\mathbf r|^3}\mathbf r.
$$

Example for Mercury:

```julia
a = ddx_gravity(
    GlobalCartesianPosition(MERCURY_RADIUS, 0.0, 0.0);
    m=MERCURY_MASS,
)
```

A custom acceleration function can be supplied to `trajectory`:

```julia
gravity_mercury(x, v) = ddx_gravity(x; m=MERCURY_MASS)

sol = trajectory(
    x0,
    v0;
    ddx=gravity_mercury,
    rmin=MERCURY_RADIUS,
)
```

## Ballistic landing position

```julia
landing_position(x0, v0; m=LUNAR_MASS)
```

Calculates the next landing position for a gravity-only ballistic hop.

```julia
x1 = landing_position(x0, v0)
```

For a surface-bounded exosphere, repeated launch → flight → landing cycles provide a simple description of ballistic migration across the surface.

## Ballistic time of flight

```julia
time_of_flight(x0, v0; m=LUNAR_MASS)
```

Returns the ballistic flight time [s]:

```julia
tof = time_of_flight(x0, v0)
```

The flight time is useful for residence-time weighting and for evaluating time-dependent loss probabilities.

## Escape velocity

```julia
escape_velocity(r, m)
```

Returns

$$
v_\mathrm{esc}=\sqrt{\frac{2GM}{r}}.
$$

```julia
v_esc = escape_velocity(LUNAR_RADIUS, LUNAR_MASS)
```

## Scale height

```julia
scale_height(T, m; R=LUNAR_RADIUS, M=LUNAR_MASS)
```

Returns the thermal scale height for temperature `T` and particle mass `m`:

```julia
H = scale_height(300.0, amu2kg(4.0))
```

The scale height is a useful characteristic length for comparing the thermal energy of a species with the gravitational potential, although a collisionless exosphere is not generally described by a single hydrostatic scale height.

## Further reading

- [Chamberlain (1963), *Planetary Coronae and Atmospheric Evaporation*](https://doi.org/10.1016/0032-0633(63)90122-3).
- [Butler (1997), *The Migration of Volatiles on the Surfaces of Mercury and the Moon*](https://doi.org/10.1029/97JE01347).
- [Kegerreis et al. (2017), *Evidence for a Localized Source of the Argon in the Lunar Exosphere*](https://doi.org/10.1002/2017JE005352).
- [Grava et al. (2015), *Lunar Exospheric Argon Modeling*](https://doi.org/10.1016/j.icarus.2014.09.029).

## API reference

The entries below reproduce the source docstrings for the API used on this page.

<details>
<summary><code>ddx_gravity</code></summary>

```julia
ddx_gravity(x; kwargs...)

Acceleration function for gravity. Assumes a global cartesian coordinate system, which is
centered at the center of the central object.

# Arguments
- `x::Tuple` or `x::AbstractVector` or `x::AbstractPosition`: Position of the particle in global cartesian coordinates (also accepts `GlobalSphericalPosition` type).

# Key-Word Arguments
- `m::Real=LUNAR_MASS`: mass of central object (kg).
```

</details>

<details>
<summary><code>escape_velocity</code></summary>

```julia
escape_velocity(r, m)

Calculates the magnitude of the escape velocity for an orbital radius `r` and body mass `m`.

# Arguments
- `r::Real`: Orbital radius in meters.
- `m::Real`: Mass of the planetary body in kilograms.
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
<summary><code>scale_height</code></summary>

```julia
scale_height(T, m; kwargs..)

Calculates the scale height of a particle with mass `m`, given the thermal energy
based on the thermodynamic equilibrium temperature `T`, in the exosphere of a planetary
body with radius `R` and mass `M`.

The default values for the planetary body are corresponding to the Moon.

# Arguments
- `T::Real`: thermodynamic equilibrium temperature (K)
- `m::Real`: mass of the particle (kg)

# Key-Word Arguments
- `R::Real=LUNAR_RADIUS`: radius of the planetary body (m)
- `M::Real=LUNAR_MASS`: mass of the planetary body (kg)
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

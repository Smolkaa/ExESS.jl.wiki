# Trajectories

ExESS provides numerical trajectory integration and several analytic ballistic helpers.

## `trajectory`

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

Additional keyword arguments are passed to the SciML solver.

The integration stops at `rmin`, `rmax`, or the end of `tspan`.

### Read the solution

```julia
t = sol.t[end]

GlobalCartesianPosition(sol, t)
GlobalSphericalPosition(sol, t)
GlobalCartesianVelocity(sol, t)
LocalCartesianVelocity(sol, t)
```

A vector of times is also accepted.

## `ddx_gravity`

```julia
ddx_gravity(x; m=LUNAR_MASS)
```

Central gravitational acceleration:

$$
\mathbf a(\mathbf r)
=
-\frac{GM}{|\mathbf r|^3}\mathbf r.
$$

Example:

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

## `landing_position`

```julia
landing_position(x0, v0; m=LUNAR_MASS)
```

Calculates the landing position for a gravity-only ballistic trajectory.

```julia
x1 = landing_position(x0, v0)
```

## `time_of_flight`

```julia
time_of_flight(x0, v0; m=LUNAR_MASS)
```

Returns the ballistic flight time [s].

```julia
tof = time_of_flight(x0, v0)
```

## `escape_velocity`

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

## `scale_height`

```julia
scale_height(T, m; R=LUNAR_RADIUS, M=LUNAR_MASS)
```

Returns the thermal scale height for temperature `T` and particle mass `m`.

```julia
H = scale_height(300.0, amu2kg(4.0))
```

## References

The analytic ballistic functions follow formulations used in planetary-exosphere literature, including:

- Butler, B. J. (1997), *The migration of volatiles on the surfaces of Mercury and the Moon*. DOI: `10.1029/97JE01347`.
- Kegerreis et al. (2017), *Evidence for a localized source of the argon in the lunar exosphere*.

# Migration Guide

Important user-visible changes from older ExESS versions.

## `trajectory`

The acceleration function is a keyword argument.

Old:

```julia
trajectory(x0, v0, ddx_gravity)
```

Current:

```julia
trajectory(x0, v0; ddx=ddx_gravity)
```

## `solar_angle`

Use:

```julia
solar_incidence_angle(...)
```

instead of the older `solar_angle(...)`.

For local surface geometry:

```julia
local_solar_incidence_angle(...)
```

## Lunar temperature function

Use:

```julia
lunar_surface_temperatures_CRIDER2002(...)
```

for the function previously published under a Butler-based name.

## Velocity types

Older spherical velocity types were removed.

Use:

```julia
GlobalCartesianVelocity(...)
LocalCartesianVelocity(...)
```

and convert between frames with the particle position:

```julia
v_global = GlobalCartesianVelocity(x, v_local)
v_local = LocalCartesianVelocity(x, v_global)
```

For the full repository history, see the project `CHANGELOG`.

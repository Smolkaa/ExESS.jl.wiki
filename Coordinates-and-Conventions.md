# Coordinates and Conventions

ExESS provides several coordinate types and geometric conversions between them. The types store vector components; they do not store an external reference-frame definition. You decide what the axes represent physically.

## Position types

### `GlobalCartesianPosition`

```julia
GlobalCartesianPosition(x, y, z)
```

A Cartesian position in a user-defined global frame.

### `GlobalSphericalPosition`

```julia
GlobalSphericalPosition(r, theta, phi)
```

Spherical coordinates corresponding to the global Cartesian frame:

- `r`: radial distance
- `theta`: azimuth in the `x-y` plane, measured from `+x` toward `+y`
- `phi`: elevation from the `x-y` plane toward `+z`

The conversion is

$$
x = r\cos\theta\cos\phi,\qquad
y = r\sin\theta\cos\phi,\qquad
z = r\sin\phi.
$$

Convert between the two representations with their constructors:

```julia
x_sph = GlobalSphericalPosition(2.0, pi/4, pi/6)

x_cart = GlobalCartesianPosition(x_sph)
x_back = GlobalSphericalPosition(x_cart)
```

If you choose a Sun-fixed planetary frame with `+x` toward the Sun, `+y` east, and `+z` north, then `theta` and `phi` can be interpreted as longitude and latitude. Other frame definitions can be used in exactly the same API.

### `LocalCartesianPosition`

```julia
LocalCartesianPosition(x, y, z)
```

Stores a Cartesian position in a local frame. ExESS does not attach an origin or orientation to this type; these are defined by the user.

## Velocity types

### `GlobalCartesianVelocity`

```julia
GlobalCartesianVelocity(vx, vy, vz)
```

Velocity components in the chosen global Cartesian frame.

### `LocalCartesianVelocity`

```julia
LocalCartesianVelocity(v1, v2, v3)
```

Velocity components in the local basis attached to a global spherical position.

For a position `(r, theta, phi)`, ExESS uses the orthonormal basis

$$
\mathbf e_1 =
(-\sin\theta,\ \cos\theta,\ 0),
$$

$$
\mathbf e_2 =
(-\cos\theta\sin\phi,\ -\sin\theta\sin\phi,\ \cos\phi),
$$

$$
\mathbf e_3 =
(\cos\theta\cos\phi,\ \sin\theta\cos\phi,\ \sin\phi).
$$

A local velocity `(v1, v2, v3)` is transformed as

$$
\mathbf v_\mathrm{global}
= v_1\mathbf e_1 + v_2\mathbf e_2 + v_3\mathbf e_3.
$$

With the common Sun-fixed planetary frame, these local directions correspond to east, north, and up.

## Velocity conversion example

```julia
x = GlobalSphericalPosition(2.0, pi/4, pi/6)
v_local = LocalCartesianVelocity(100.0, 20.0, 300.0)

v_global = GlobalCartesianVelocity(x, v_local)
v_local_again = LocalCartesianVelocity(x, v_global)
```

The position is required because the local basis changes with `theta` and `phi`.

## Vector utilities

| Function | Description |
|---|---|
| `azimuth(x)` | Azimuth angle [rad] |
| `elevation(x)` | Elevation angle [rad] |
| `zenith(x)` | Zenith angle [rad] |
| `speed(v)` | Vector magnitude for a velocity [m/s] |
| `rotate_x(x, a)` | Rotate a Cartesian vector around the x-axis |
| `rotate_y(x, a)` | Rotate a Cartesian vector around the y-axis |
| `rotate_z(x, a)` | Rotate a Cartesian vector around the z-axis |

Example:

```julia
v = LocalCartesianVelocity(100.0, 0.0, 100.0)

speed(v)
azimuth(v)
elevation(v)
```

ExESS vector types also support common Julia operations such as `Tuple`, `vec`, `norm`, `dot`, `length`, and `size`.

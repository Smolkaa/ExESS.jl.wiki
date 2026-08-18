ExESS provides several coordinate types and geometric conversions between them. The types store vector components; they do not store an external reference-frame definition. You decide what the axes represent physically.

## Position types

### Global Cartesian positions

```julia
GlobalCartesianPosition(x, y, z)
```

A Cartesian position in a user-defined global frame.

### Global spherical positions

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

### Local Cartesian positions

```julia
LocalCartesianPosition(x, y, z)
```

Stores a Cartesian position in a local frame. ExESS does not attach an origin or orientation to this type; these are defined by the user.

## Velocity types

### Global Cartesian velocities

```julia
GlobalCartesianVelocity(vx, vy, vz)
```

Velocity components in the chosen global Cartesian frame.

### Local Cartesian velocities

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

## API reference

The entries below reproduce the source docstrings for the API used on this page.

<details>
<summary><code>azimuth</code></summary>

```text
azimuth([S], x)

Calculate the azimuth angle in (rad) of the tuple/vector `x`. The optional argument `S` can
be provided to cast the result to a specific type.
```

</details>

<details>
<summary><code>elevation</code></summary>

```text
elevation([S], x)

Calculate the elevation angle in (rad) of the tuple/vector `x`. The optional argument `S`
can be provided to cast the result to a specific type.
```

</details>

<details>
<summary><code>GlobalCartesianPosition</code></summary>

```text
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

```text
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
<summary><code>LocalCartesianPosition</code></summary>

```text
[1] LocalCartesianPosition(x::Real, y::Real, z::Real)
[2] LocalCartesianPosition(X::Tuple)
[3] LocalCartesianPosition(X::AbstractVector)
[4] LocalCartesianPosition(x::AbstractLocalPosition)

Three dimensional, local, cartesian position vector [1].
Converts tuples, vector or other position type into `LocalCartesianPosition` [2,3,4].

Local cartesian coordinates are defined as follows:
- the x- and y-axis are spanning the tangent plane at the given position
- the z-axis is pointing upwards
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
<summary><code>rotate_x</code></summary>

```text
rotate_x(x, a)

Rotates a cartesian tuple/vector `x` around the x-axis by the angle `a` in (rad).
```

</details>

<details>
<summary><code>rotate_y</code></summary>

```text
rotate_y(x, a)

Rotates a cartesian tuple/vector `x` around the y-axis by the angle `a` in (rad).
```

</details>

<details>
<summary><code>rotate_z</code></summary>

```text
rotate_z(x, a)

Rotates a cartesian tuple/vector `x` around the z-axis by the angle `a` in (rad).
```

</details>

<details>
<summary><code>speed</code></summary>

```text
speed([S], v)

Calculate the speed in (m s-1) of the velocity vector `v` in (m s-1). The optional argument
`S` can be provided to cast the result to a specific type.
```

</details>

<details>
<summary><code>zenith</code></summary>

```text
zenith([S], x)

Calculate the zenith angle in (rad) of the the vector `x`. The optional argument `S` can
be provided to cast the result to a specific type.

**Notes**
- the zenith angle is the same-sign `pi/2`-inversion of the elevation angle
```

</details>


The following code example shows a workflow that posts a welcome comment on a pull request when it is opened.

```yaml annotate
# The name of the workflow as it will appear in the "Actions" tab of the GitHub repository.
name: Post welcome comment
# The `on` keyword lets you define the events that trigger when the workflow is run.
on:
  # Add the `pull_request` event, so that the workflow runs automatically
  # every time a pull request is created.
  pull_request:
    types: [opened]
# Modifies the default permissions granted to `GITHUB_TOKEN`.
permissions:
  pull-requests: write
# Defines a job with the ID `build` that is stored within the `jobs` key.
jobs:
  build:
    name: Post welcome comment
    # Configures the operating system the job runs on.
    runs-on: ubuntu-latest
    # The `run` keyword tells the job to execute a command on the runner.
    steps:
      - run: gh pr comment $PR_URL --body "Welcome to the repository!"
        env:
          GH_TOKEN: $
          PR_URL: $
```

The `ExESS.jl` package provides a set of custom types and functions to work with different types of coordinates. While the library can also be used with Julia types like `Tuple`, the custom types provide a more streamlined way to work with coordinates and, more importantly, coordinate transformation.

The custom coordinates can be divided into different groups, namely position and velocity types, cartesian and spherical coordinates, and global and local coordinates:

```
ExESS
└─ AbstractCoordinates
    ├─ AbstractPosition
    │  ├─ GlobalCartesianPosition{T<:AbstractFloat}
    │  ├─ LocalCartesianPosition{T<:AbstractFloat}
    │  └─ GlobalSphericalPosition{T<:AbstractFloat}
    │
    └─ AbstractVelocity
       ├─ GlobalCartesianVelocity{T<:AbstractFloat}
       ├─ LocalCartesianVelocity{T<:AbstractFloat}
       └─ GlobalSphericalVelocity{T<:AbstractFloat}
```

In this instance, global coordinate systems originate in the center of the respective central body of the exosphere, such as the Moon. While the orientation of the coordinate axes is not generally fixed for all applications, the library assumes that for cartesian systems, the global x-axis is pointing towards the subsolar point and, thus, the Sun. Mathematically, the position vector in the global cartesian reference frame is
```math
\vec{x} = \begin{bmatrix}
    x \\ y \\ z
\end{bmatrix} \qquad\text{with } x\in\mathbb{R},\; y\in\mathbb{R},\; z\in\mathbb{R}.
```
This means, for instance, that for a [`GlobalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl), the subsolar point on the Moon is
```julia
GlobalCartesianPosition(LUNAR_RADIUS, 0, 0) # subsolar point
```
The global z-axis points towards positive longitude, and the global y-axis points towards positive latitude, completing the regular three-dimensional system. 

A spherical global system is based on the same principle, where the global angular arguments are zero at the subsolar points, resulting in
```julia
GlobalSphericalPosition(LUNAR_RADIUS, 0, 0) # subsolar point
```
The global azimuth angle rotates around the positive longitude, and the global zenith angle rotates with the positive latitude. In terms of global velocities, their coordinate systems are identical to the ones described above. 

As their name suggests, local coordinate systems originate at a specific point in three-dimensional space. From this origin, the local cartesian system can be constructed as follows. The x-axis points towards positive longitude (usually east), the y-axis points towards positive latitude (usually north), and the z-axis extends the line from the local origin to the center of the central body. Thus, at the subsolar point, the following two velocities would be identical:
```julia
LocalCartesianVelocity(0, 0, 100) # local velocity
GlobalCartesianVelocity(100, 0, 0) # global velocity
```

Please note that these custom coordinates can be used differently depending on the application, though all the integrated functionality of this library assumes, where necessary, the coordinate system as described above.

# Constructors

The easiest way to create a custom coordinate is to pass each one of the three coordinates to the respective constructor:
```julia
# position coordinates
GlobalCartesianPosition(LUNAR_RADIUS, 0, 0)
LocalCartesianPosition(0, 0, 0)
GlobalSphericalPosition(LUNAR_RADIUS, 0, 0)

# velocity coordinates
GlobalCartesianVelocity(100, 0, 0)
LocalCartesianVelocity(0, 0, 100)
GlobalSphericalVelocity(100, 0, 0)
```

Please note that every constructor can also be called with a tuple, a vector, or a same-type custom coordinate as an argument:

```julia
x = GlobalCartesianPosition(LUNAR_RADIUS, 0, 0)
x == GlobalCartesianPosition((LUNAR_RADIUS, 0, 0)) # true
x == GlobalCartesianPosition([LUNAR_RADIUS, 0, 0]) # true
x == GlobalCartesianPosition(x) # true
```

# Coordinate Transformation

The true strength of the custom coordinates lies in their ability to transform between different coordinate types. The conversions are directly implemented in the outer constructors as well as in many functions. The true strength of the custom coordinates lies in their ability to transform between different coordinate types. The conversions are directly implemented in the outer constructors as well as in many functions relying on explicit coordinate systems. For example, one can convert a `GlobalCartesianPosition` to a `GlobalSphericalPosition` by calling the respective constructor: relying on explicit coordinate systems. For example, one can convert a `GlobalCartesianPosition` to a `GlobalSphericalPosition` by calling the respective constructor:

```julia
gcp = GlobalCartesianPosition(1/sqrt(2) * LUNAR_RADIUS, 1/sqrt(2) * LUNAR_RADIUS, 0)
gsp = GlobalSphericalPosition(gcp)
```

The full list of currently implemented transformations for positional arguments is given in the table below:

| From                                                                                               | To                                                                                                 | Implemented |
|:---------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------|:-----------:|
| [`GlobalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`GlobalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`GlobalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`GlobalSphericalPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`GlobalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`LocalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  |             |
| [`GlobalSphericalPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`GlobalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`GlobalSphericalPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`GlobalSphericalPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`GlobalSphericalPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`LocalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  |             |
| [`LocalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | [`GlobalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) |             |
| [`LocalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | [`GlobalSphericalPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) |             |
| [`LocalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | [`LocalCartesianPosition`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | ✓           |

Please note that some transformations cannot be made without providing additional information to the conversion. For example, converting any local position into a global position already requires global knowledge of the center of the local coordinate system.

For velocity vectors, one generally also needs to provide the position vector to convert between different coordinate systems. For example, to convert between a global cartesian and a global spherical velocity, one can call the respective constructor together with a positional argument:

```julia
gcv = GlobalCartesianVelocity(100, 100, 0)
gsv = GlobalSphericalVelocity(GlobalCartesianPosition(LUNAR_RADIUS, 0, 0), gcv)
```

Based on all the available conversions between the position vectors, the positional argument can be applicable and convertable (generally, a global position is required). The full list of currently implemented transformations for velocity arguments is given in the table below:

| From                                                                                               | To                                                                                                 | Implemented |
|:---------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------|:-----------:|
| [`GlobalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`GlobalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`GlobalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`GlobalSphericalVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`GlobalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`LocalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | ✓           |
| [`GlobalSphericalVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`GlobalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`GlobalSphericalVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`GlobalSphericalVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`GlobalSphericalVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | [`LocalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | ✓           |
| [`LocalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | [`GlobalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`LocalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | [`GlobalSphericalVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl) | ✓           |
| [`LocalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | [`LocalCartesianVelocity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/coordinates.jl)  | ✓           |
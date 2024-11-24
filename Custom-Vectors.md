# Custom Vectors

The `ExESS.jl` package provides a set of custom types and functions to work with different types of vectors. While the library can also be used with Julia types like `Tuple`, the custom types provide a more streamlined way to work with vectors and, more importantly, vector transformation.

The custom vectors can be divided into different groups, namely position and velocity types, cartesian and spherical vectors, and global and local vectors:

```
ExESS
└─ AbstractEVector
    ├─ AbstractPosition
    │  ├─ GlobalCartesianPosition{T<:AbstractFloat}
    │  ├─ LocalCartesianPosition{T<:AbstractFloat}
    │  └─ GlobalSphericalPosition{T<:AbstractFloat}
    │
    └─ AbstractVelocity
       ├─ GlobalCartesianVelocity{T<:AbstractFloat}
       ├─ LocalCartesianVelocity{T<:AbstractFloat}
       └─ LocalSphericalVelocity{T<:AbstractFloat}
```

## Position Vectors

### `GlobalCartesianPosition`

The `GlobalCartesianPosition` represents a global Cartesian coordinate position in 3D space with fields `x`, `y`, and `z`. The assumed origin and orientation are:
- **Origin**: Center of the central body.
- **Axes**: 
  - x-axis: Points toward the subsolar point.
  - y-axis: Points toward positive longitude/east.
  - z-axis: Points toward positive latitude/north.

Example usage:
```julia
GlobalCartesianPosition(LUNAR_RADIUS, 0, 0) # Subsolar point
```

A `GlobalSphericalPosition` can be easily converted to `GlobalCartesianPosition` using its constructor:
```julia
GlobalCartesianPosition(GlobalSphericalPosition(LUNAR_RADIUS, 0, 0))
```

### `LocalCartesianPosition`

The `LocalCartesianPosition` represents a Cartesian coordinate system local to a specific point on the surface. This system assumes:
- x-axis: Points east (positive longitude).
- y-axis: Points north (positive latitude).
- z-axis: Points upward from the surface, perpendicular to the local tangent plane.

Example usage:
```julia
LocalCartesianPosition(0, 0, 100) # Local Cartesian position with an altitude of 100 meters
```

### `GlobalSphericalPosition`

The `GlobalSphericalPosition` represents a global spherical coordinate position with fields:
- `r`: Radial distance from the central body.
- `θ`: Longitude (azimuthal angle).
- `φ`: Latitude (zenith angle).

Example usage:
```julia
GlobalSphericalPosition(LUNAR_RADIUS, 0, 0) # Subsolar point in spherical coordinates
```

A `GlobalSphericalPosition` can also be converted to a `GlobalCartesianPosition` using the respective constructor.


## Velocity Vectors

### `GlobalCartesianVelocity`

Represents a velocity vector in a global Cartesian coordinate system, with fields `x`, `y`, and `z`. These follow the same axes conventions as the `GlobalCartesianPosition`.

Example:
```julia
GlobalCartesianVelocity(100, 0, 0) # Velocity vector along the x-axis
```

### `LocalCartesianVelocity`

Represents a velocity vector in a local Cartesian coordinate system.

Example:
```julia
LocalCartesianVelocity(0, 0, 50) # Velocity upward from the surface
```

### `LocalSphericalVelocity`

Represents a velocity vector in a local spherical coordinate system with fields:
- `r`: Radial velocity.
- `θ`: Azimuthal velocity.
- `φ`: Zenith velocity.

Example:
```julia
LocalSphericalVelocity(50, 0, 0) # Radial velocity of 50 m/s
```

## Constructors

Each vector type can be created using the respective constructor. Inputs can be scalars, tuples, arrays, or other vectors of the same type. For example:
```julia
x = GlobalCartesianPosition(LUNAR_RADIUS, 0, 0)
x == GlobalCartesianPosition((LUNAR_RADIUS, 0, 0)) # true
x == GlobalCartesianPosition([LUNAR_RADIUS, 0, 0]) # true
x == GlobalCartesianPosition(x) # true
```

## Coordinate System Transformations

Custom vectors in `ExESS.jl` support transformations between different coordinate systems. Transformations are implemented in constructors and utility functions.

Example:
```julia
x_gc = GlobalCartesianPosition(1/sqrt(2) * LUNAR_RADIUS, 1/sqrt(2) * LUNAR_RADIUS, 0)
x_gs = GlobalSphericalPosition(x_gc)
```


## Utility Functions

The library provides utility functions for vector algebra, transformations, and extensions to other libraries like `LinearAlgebra`. These functions allow seamless integration of custom vectors into broader applications.

## Getting Started Example

Here’s a simple example to demonstrate how to use custom vector types and utility functions:

```julia
using ExESS

# Define two global Cartesian positions
pos1 = GlobalCartesianPosition(1.0, 0.0, 0.0)
pos2 = GlobalCartesianPosition(0.0, 1.0, 0.0)

# Compute the distance between the two positions
distance = norm(pos1 - pos2) # √2

# Normalize a vector
normalized_pos1 = normalize(pos1) # GlobalCartesianPosition(1.0, 0.0, 0.0)

# Define two global velocity vectors
vel1 = GlobalCartesianVelocity(2.0, 0.0, 0.0)
vel2 = GlobalCartesianVelocity(0.0, 3.0, 0.0)

# Compute the dot product of the velocity vectors
dot_product = dot(vel1, vel2) # 0.0

# Compute the cross product of the velocity vectors
cross_product = cross(vel1, vel2) # GlobalCartesianVelocity(0.0, 0.0, 6.0)

println("Distance between positions: ", distance)
println("Normalized position: ", normalized_pos1)
println("Dot product of velocities: ", dot_product)
println("Cross product of velocities: ", cross_product)
```

This example introduces the basics of using custom vector types and leveraging utility functions for computations.

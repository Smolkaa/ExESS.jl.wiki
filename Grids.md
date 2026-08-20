ExESS provides spherical surface grids and spherical volume grids. Grid coordinates are stored as `GlobalSphericalPosition`.

## Common functions

| Function | Description |
|---|---|
| `coords(grid)` | Grid coordinates |
| `areas(grid)` | Cell surface/base areas |
| `volumes(grid)` | Cell volumes where defined |
| `surfacecoords(grid)` | Coordinates on the surface layer |
| `coord2idx(grid, ...)` | Convert a coordinate to a grid index |
| `mapgrid(x, grid1, grid2)` | Map values between grids without interpolation |

Grid objects can also be called by index:

```julia
grid(i)
```

## 2-D spherical grids

### Regular longitude-latitude grid

Regular longitude-latitude grid:

```julia
grid = Spherical2DGrid(
    LUNAR_RADIUS,
    72,
    36;
    lonrange=(-pi, pi),
    latrange=(-pi/2, pi/2),
)
```

```julia
length(grid)
coords(grid)
areas(grid)

i = coord2idx(grid, 0.0, 0.0)
x = grid(i)
```

### Other 2-D grids

| Type | Description |
|---|---|
| `Spherical2DGrid_EqSim` | Equatorially symmetric structured grid |
| `Spherical2DGrid_Reduced` | Reduced longitude resolution toward the poles |
| `Spherical2DGrid_Reduced_EqSim` | Reduced grid with equatorial symmetry |
| `Spherical2DGrid_Spiral` | Spiral/Fibonacci-style spherical grid |
| `Spherical2DGrid_HEALPix` | HEALPix-style equal-area grid |

Typical constructors:

```julia
Spherical2DGrid_EqSim(r, N_lon, N_lat; latmax=pi/2)

Spherical2DGrid_Reduced(r, N_lat)
Spherical2DGrid_Reduced_EqSim(r, N_lat; latmax=pi/2)

Spherical2DGrid_Spiral(r, N)
Spherical2DGrid_HEALPix(r, k)
```

For `Spherical2DGrid_HEALPix`, the number of cells is `12k^2`.

## 3-D spherical grids

### Structured volume grid

```julia
grid = Spherical3DGrid(
    LUNAR_RADIUS,
    [1e3, 5e3, 10e3],
    36,
    18,
)
```

The height vector defines radial cell layers.

```julia
coords(grid)
areas(grid)
volumes(grid)
surfacecoords(grid)
```

Other 3-D variants:

| Type | Description |
|---|---|
| `Spherical3DGrid_EqSim` | Equatorially symmetric |
| `Spherical3DGrid_Reduced` | Reduced longitude resolution |
| `Spherical3DGrid_Reduced_EqSim` | Reduced and equatorially symmetric |

## Map values between grids

```julia
values2 = mapgrid(values1, grid1, grid2)
```

> [!NOTE]
> `mapgrid` uses grid-index lookup and does not interpolate between cells.

## Use grids with model functions

Many surface functions accept a grid directly:

```julia
grid = Spherical2DGrid(LUNAR_RADIUS, 72, 36)

T = lunar_surface_temperatures_HURLEY2015(grid)
alpha = solar_incidence_angle(grid)
```

## Residence-time accumulation

In a Monte Carlo exosphere model, the grid is usually a **diagnostic mesh** rather than part of the trajectory integrator. A simple steady-state estimator accumulates how long simulated particles spend in each cell.

```julia
grid = Spherical3DGrid_Reduced_EqSim(
    LUNAR_RADIUS,
    5e3:5e3:50e3,
    23,
)

tf = sol.t[end]
dtsample = 5.0
Nsamples = max(1, ceil(Int, tf / dtsample))

t = sort(rand(Nsamples)) * tf
dt = vcat(t[1], diff(t))
X = GlobalSphericalPosition(sol, t)

residence_time = zeros(length(grid))

for (x, delta_t) in zip(X, dt)
    idx = coord2idx(grid, x)
    idx == 0 && continue
    residence_time[idx] += delta_t
end

relative_density = residence_time ./ volumes(grid)
```

`residence_time` has units of particle-seconds for one simulated particle. Dividing by cell volume gives a relative density contribution. A physical number density additionally requires normalization by the particle source rate and by the number or statistical weight of simulated particles.

This residence-time approach follows the same numerical idea used in the minimal lunar-helium simulation, where trajectory samples are converted to grid indices and weighted by their represented time intervals.

For a general introduction to Monte Carlo methods, see [Barbu & Zhu (2020), *Monte Carlo Methods*](https://doi.org/10.1007/978-981-13-2971-5). For lunar-exosphere applications, see [Grava et al. (2015)](https://doi.org/10.1016/j.icarus.2014.09.029).


## API reference

The entries below reproduce the source docstrings for the API used on this page.

<details>
<summary><code>areas</code></summary>

```julia
areas([T], grid)

Returns the surface area of each grid element in `grid`. If `grid` is three-dimensional,
the function returns the base area of each grid element. The optional type `T` can be used
to control the output type of the areas.
```

</details>

<details>
<summary><code>coord2idx</code></summary>

```julia
coord2idx(grid, coord)
coord2idx(grid, [r], lon, lat)

Calculates the index of the grid element in `grid` containing the given coordinates defined
in `coord` or `r`, `lon`, and `lat`.

# Arguments
- `grid::AbstractGrid`: Grid to calculate the index.
- `coord::AbstractPosition` or `coord::Tuple`: Coordinates to calculate the index.
- `r::Real`: Radial coordinate. Can be omitted for 2D grids.
- `lon::Real`: Longitude coordinate.
- `lat::Real`: Latitude coordinate.

The coordinate `coord` or the individual coordinates `r`, `lon`, and `lat` can also be
vectors of the same length.
```

</details>

<details>
<summary><code>coords</code></summary>

```julia
coords([T], grid)

Returns the coordinates of each grid element in `grid`. The optional type `T` can be used to
control the output type of the coordinates.
```

</details>

<details>
<summary><code>mapgrid</code></summary>

```julia
mapgrid(x, grid_from, grid_to)

Maps the values of `x` at the coordinates defined on `grid_from` to the coordinates defined
on `grid_to`. The output is a vector of the same length as `grid_to` with the values of `x`.
The function **does not** interpolate the values of `x` between the grid elements.

# Arguments
- `x::AbstractVector`: Values to map.
- `grid_from::AbstractGrid`: Grid of the input values.
- `grid_to::AbstractGrid`: Grid of the output values.
```

</details>

<details>
<summary><code>Spherical2DGrid</code></summary>

```julia
struct Spherical2DGrid{T<:AbstractFloat} <: AbstractSpherical2DGrid end
Spherical2DGrid([T,] r, N_lon, N_lat; kwargs...)

Global structured grid of surface coordinates (2D) of type `GlobalSphericalPosition{T}` over
a sphere of radius `r`.

# Arguments
- `T::Type{<:AbstractFloat}`: (optional) Floating point type for the grid.
- `r::Real`: Radius of the sphere in (m).
- `N_lon::Integer`: Number of grid elements in the longitude direction.
- `N_lat::Integer`: Number of grid elements in the latitude direction.

# Keyword Arguments
- `lonrange::Tuple{Real, Real}`: (optional) Longitude range of the grid (default: `(-pi, pi)`).
- `latrange::Tuple{Real, Real}`: (optional) Latitude range of the grid (default: `(-pi/2, pi/2)`).
```

</details>

<details>
<summary><code>Spherical2DGrid_EqSim</code></summary>

```julia
struct Spherical2DGrid_EqSim{T<:AbstractFloat} <: AbstractSpherical2DGrid end
Spherical2DGrid_EqSim([T,] r, N_lon, N_lat; kwargs...)

Global structured grid of surface coordinates (2D) of type `GlobalSphericalPosition{T}` over
the upper hemisphere with radius `r`, assuming equatorial symmetry.

# Arguments
- `T::Type{<:AbstractFloat}`: (optional) Floating point type for the grid coordinates.
- `r::Real`: Radius of the sphere in (m).
- `N_lon::Integer`: Number of grid elements in the longitude direction.
- `N_lat::Integer`: Number of grid elements in the latitude direction.

# Keyword Arguments
- `lonrange::Tuple{Real, Real}`: (optional) Longitude range of the grid (default: `(-pi, pi)`).
- `latmax::Real`: (optional) Maximum latitude of the grid (default: `pi/2`).
```

</details>

<details>
<summary><code>Spherical2DGrid_HEALPix</code></summary>

```julia
[1] struct Spherical2DGrid_HEALPix{T<:AbstractFloat} <: AbstractSpherical2DGrid_HEALPix
[2] Spherical2DGrid_HEALPix([T::Type,] r::Real, k::Int64)

Global grid of surface coordinates (2D) of type `Spherical2DGrid_HEALPix{T}` over
a sphere of radius `r`. The spiral is created based on the HEALPix (Hierarchical Equal Area
isoLatitude Pixelisation) sequence and the Lambert cylindrical equal area projection. The
surface area `area` is a scalar value and assumes a prefectly equal distribution of points.

## Number of Grid_HEALPix Elements

The number of elements in the `Spherical2DGrid_HEALPix` is not explicitly specified, but is
instead determined by the number of rings `k`: `N = 12*k^2`.
```

</details>

<details>
<summary><code>Spherical2DGrid_Reduced</code></summary>

```julia
struct Spherical2DGrid_Reduced{T<:AbstractFloat} <: AbstractSpherical2DGrid end
Spherical2DGrid_Reduced([T,] r, N_lat; kwargs...)

Global structured grid of surface coordinates (2D) of type `GlobalSphericalPosition{T}` over
the sphere radius `r`. The grid is reduced in the longitude direction to have approximately
equal `(lonrange[2]-lonrange[1])*r*cos(lat)/N_lon` grid element lengths.

# Arguments
- `T::Type{<:AbstractFloat}`: (optional) Floating point type for the grid coordinates.
- `r::Real`: Radius of the sphere in (m).
- `N_lat::Integer`: Number of grid elements in the latitude direction.

# Keyword Arguments
- `lonrange::Tuple{Real, Real}`: (optional) Longitude range of the grid (default: `(-pi, pi)`).
- `latrange::Tuple{Real, Real}`: (optional) Latitude range of the grid (default: `(-pi/2, pi/2)`).
```

</details>

<details>
<summary><code>Spherical2DGrid_Reduced_EqSim</code></summary>

```julia
struct Spherical2DGrid_Reduced_EqSim{T<:AbstractFloat} <: AbstractSpherical2DGrid end
Spherical2DGrid_Reduced_EqSim([T,] r, N_lat; kwargs...)

Global structured grid of surface coordinates (2D) of type `GlobalSphericalPosition{T}` over
the upper hemisphere with radius `r`, assuming equatorial symmetry. The grid is reduced in
the longitude direction to have approximately equal
`(lonrange[2]-lonrange[1])*r*cos(lat)/N_lon` grid element lengths.

# Arguments
- `T::Type{<:AbstractFloat}`: (optional) Floating point type for the grid coordinates.
- `r::Real`: Radius of the sphere in (m).
- `N_lat::Integer`: Number of grid elements in the latitude direction.

# Keyword Arguments
- `lonrange::Tuple{Real, Real}`: (optional) Longitude range of the grid (default: `(-pi, pi)`).
- `latmax::Real`: (optional) Maximum latitude of the grid (default: `pi/2`).
```

</details>

<details>
<summary><code>Spherical2DGrid_Spiral</code></summary>

```julia
[1] struct Spherical2DGrid_Spiral{T<:AbstractFloat} <: AbstractSpherical2DGrid_Spiral end
[2] Spherical2DGrid_Spiral([T::Type,] r::Real, N::Integer)

Global spiral grid of surface coordinates (2D) of type `GlobalSphericalPosition{T}` over
a sphere of radius `r`. The spiral is created based on the Fibonnaci sequence and the
Lambert cylindrical equal area projection. The surface area `area` is a scalar value and
assumes a prefectly equal distribution of points.
```

</details>

<details>
<summary><code>Spherical3DGrid</code></summary>

```julia
Spherical3DGrid([T], r, [h,] N_lon, N_lat; kwargs...)

Global structured volume grid (3D) of type `GlobalSphericalPosition` over a sphere/hemisphere with radial layers. Radial distances can also be specified directly by a vector of radial coordinates `r`.

# Arguments
- `T::Type{<:AbstractFloat}`: (optional) Floating point type for the grid.
- `r::Real` or `r::AbstractVector{<:Real}`: Base radius or radial coordinates (m).
- `h::AbstractVector{<:Real}`: (optional) Heights of radial layers (m); must be positive.
- `N_lon::Integer`: Number of grid elements in the longitude direction.
- `N_lat::Integer`: Number of grid elements in the latitude direction.

# Keyword Arguments
- `lonrange::Tuple{Real, Real}`: (optional) Longitude range of the grid (default: `(-pi, pi)`).
- `latrange::Tuple{Real, Real}`: (optional) Latitude range of the grid (default: `(-pi/2, pi/2)`).

# Notes
- The radial coordinate of each grid element is located at the bottom/base of each cell.
- To ensure expected behavior, use the outer constructors.
```

</details>

<details>
<summary><code>Spherical3DGrid_EqSim</code></summary>

```julia
Spherical3DGrid_EqSim([T], r, [h,] N_lon, N_lat; kwargs...)

Global, structured, equatorially symmetric volume grid (3D) of type `GlobalSphericalPosition` over a sphere/hemisphere with radial layers. Radial distances can also be specified directly by a vector of radial coordinates `r`.

# Arguments
- `T::Type{<:AbstractFloat}`: (optional) Floating point type for the grid.
- `r::Real` or `r::AbstractVector{<:Real}`: Base radius or radial coordinates (m).
- `h::AbstractVector{<:Real}`: (optional) Heights of radial layers (m); must be positive.
- `N_lon::Integer`: Number of grid elements in the longitude direction.
- `N_lat::Integer`: Number of grid elements in the latitude direction.

# Keyword Arguments
- `lonrange::Tuple{Real, Real}`: (optional) Longitude range of the grid (default: `(-pi, pi)`).
- `latmax::Real`: (optional) Maximum latitude of the grid (default: `pi/2`).

# Notes
- The radial coordinate of each grid element is located at the bottom/base of each cell.
- To ensure expected behavior, use the outer constructors.
```

</details>

<details>
<summary><code>Spherical3DGrid_Reduced</code></summary>

```julia
Spherical3DGrid_Reduced([T], r, [h,] N_lat; kwargs...)

Global, structured, reduced volume grid (3D) of type `GlobalSphericalPosition` over a sphere/hemisphere with radial layers. Radial distances can also be specified directly by a vector of radial coordinates `r`.

# Arguments
- `T::Type{<:AbstractFloat}`: (optional) Floating point type for the grid.
- `r::Real` or `r::AbstractVector{<:Real}`: Base radius or radial coordinates (m).
- `h::AbstractVector{<:Real}`: (optional) Heights of radial layers (m); must be positive.
- `N_lat::Integer`: Number of grid elements in the latitude direction.

# Keyword Arguments
- `lonrange::Tuple{Real, Real}`: (optional) Longitude range of the grid (default: `(-pi, pi)`).
- `latrange::Tuple{Real, Real}`: (optional) Latitude range of the grid (default: `(-pi/2, pi/2)`).

# Notes
- The radial coordinate of each grid element is located at the bottom/base of each cell.
- To ensure expected behavior, use the outer constructors.
```

</details>

<details>
<summary><code>Spherical3DGrid_Reduced_EqSim</code></summary>

```julia
Spherical3DGrid_Reduced_EqSim([T], r, [h,] N_lat; kwargs...)

Global, structured, reduced, equatorially symmetric volume grid (3D) of type `GlobalSphericalPosition` over a sphere/hemisphere with radial layers. Radial distances can also be specified directly by a vector of radial coordinates `r`.

# Arguments
- `T::Type{<:AbstractFloat}`: (optional) Floating point type for the grid.
- `r::Real` or `r::AbstractVector{<:Real}`: Base radius or radial coordinates (m).
- `h::AbstractVector{<:Real}`: (optional) Heights of radial layers (m); must be positive.
- `N_lat::Integer`: Number of grid elements in the latitude direction.

# Keyword Arguments
- `lonrange::Tuple{Real, Real}`: (optional) Longitude range of the grid (default: `(-pi, pi)`).
- `latmax::Real`: (optional) Maximum latitude of the grid (default: `pi/2`).

# Notes
- The radial coordinate of each grid element is located at the bottom/base of each cell.
- To ensure expected behavior, use the outer constructors.
```

</details>

<details>
<summary><code>surfacecoords</code></summary>

```julia
surfacecoords([T], grid)

Returns the surface coordinates of each grid element in `grid`. The optional type `T` can be
used to control the output type of the coordinates.
```

</details>

<details>
<summary><code>volumes</code></summary>

```julia
volumes([T], grid)

Returns the volume of each grid element in `grid`. The optional type `T` can be used to
control the output type of the volumes.

# Notes
- returns `zeros(T)` for 2D grids.
```

</details>

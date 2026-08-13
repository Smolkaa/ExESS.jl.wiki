# Grids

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

### `Spherical2DGrid`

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

### `Spherical3DGrid`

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

`mapgrid` uses grid-index lookup and does not interpolate between cells.

## Use grids with model functions

Many surface functions accept a grid directly:

```julia
grid = Spherical2DGrid(LUNAR_RADIUS, 72, 36)

T = lunar_surface_temperatures_HURLEY2015(grid)
alpha = solar_incidence_angle(grid)
```

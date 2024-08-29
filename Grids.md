Several types of grids are defined in `ExESS.jl`, used to create discretizations of commonly used geometries. One of the main types of geometries is the sphere, which is typically used to describe a planetary body.

# Spherical Grids

## `Spherical2DGrid`

This is the default two-dimensional grid to discretize a spherical surface. It puts a regular grid over the sphere's surface with radius, `r`, number of longitudinal elements `N_lon`, and number of latitudinal elements, `N_lat`:
```julia
r, N_lon, N_lat = LUNAR_RADIUS, 90, 45
grid = Spherical2DGrid(r, N_lon, N_lat)
```
Additionally, the user can provide a longitude and latitude range as `lonrange=...`, and `latrange=...`, which puts limits to the two angular variables:
```julia
grid = Spherical2DGrid(r, N_lon, N_lat; lonrange=(-pi/2, 3*pi/4), latrange=(0, 0.1))
```

## `Spherical2DGrid_EqSim`

This grid type is a specialized grid, which assumes equatorial symmetry. Thus, the grid only discretizes the upper half of the sphere. The latitude range is subsequently limited to `(0, pi/2)`, naturally. The type is created identically as `Spherical2DGrid`, with the exception of the key-word argument for the latitudinal range. For this it accepts `latmax=...` and always keeps the lower limit at zero.
```julia
grid = Spherical2DGrid(r, N_lon, N_lat; lonrange=(-pi/2, 3*pi/4), latmax=0.4*pi)
```

### Notes

* The usage of `BigFloat` types in the grid generation is generally discouraged as it can lead to wrong range checks and unexpected behaviour of the `coord2idx` function. Generally, a floating type of `Float32` is sufficient for all global discretizations.
* Nonetheless, numerical round-offs can sometimes lead to incorrect index calculations in `coord2idx` for positions extremely close to element borders
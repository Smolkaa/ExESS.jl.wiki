# Utilities and Reference

Small numerical helpers and constants used throughout ExESS.

## Physical constants

| Name | Description |
|---|---|
| `AVOGADRO_CONSTANT` | Avogadro constant |
| `BOLTZMANN_CONSTANT` | Boltzmann constant |
| `ELEMENTARY_CHARGE` | Elementary charge |
| `GRAVITATIONAL_CONSTANT` | Gravitational constant |
| `PLANCK_CONSTANT` | Planck constant |
| `STEFAN_BOLTZMANN_CONSTANT` | Stefan-Boltzmann constant |
| `UNIVERSAL_GAS_CONSTANT` | Universal gas constant |

Atomic and molecular masses in atomic mass units:

`AMU_H`, `AMU_He`, `AMU_O`, `AMU_Ne`, `AMU_Ar`, `AMU_H2`, `AMU_OH`, `AMU_H2O`.

## Unit conversions

| Function | Conversion |
|---|---|
| `amu2kg(x)` | amu → kg |
| `eV2J(x)` | eV → J |
| `J2eV(x)` | J → eV |
| `eV2kJpmol(x)` | eV → kJ/mol |
| `kJpmol2eV(x)` | kJ/mol → eV |

```julia
m = amu2kg(23.0)
E = eV2J(0.5)
```

## Longitude and local time

```julia
lon2LT(lon)
LT2lon(LT)
```

Convert between angular longitude [rad] and local time [h] using the ExESS convention.

## Numeric helpers

### `pclamp`

```julia
pclamp(x, lower, upper)
```

Periodically wraps `x` into the given interval.

### `limit_acos`

```julia
limit_acos(x)
```

Clamps small floating-point excursions outside `[-1, 1]` before evaluating `acos`.

### `sgn`

```julia
sgn(x)
```

Sign helper with `sgn(0) = 1`.

## Solar incidence

### `solar_incidence_angle`

```julia
solar_incidence_angle(lon, lat)
solar_incidence_angle(x)
solar_incidence_angle(grid)
```

Returns the solar incidence angle [rad] for the supplied geometry.

```julia
alpha = solar_incidence_angle(0.2, -0.1)
```

### `local_solar_incidence_angle`

```julia
local_solar_incidence_angle(lon, lat, slope, az)
local_solar_incidence_angle(lon, lat, slope, az, decl)
```

Adds local surface slope, slope azimuth, and optionally solar declination.

References include Duffie & Beckman (2013) and Gallinger et al. (2024), DOI: `10.3847/psj/ad84e3`.

## `projection_CHAMBERLAIN1963`

```julia
projection_CHAMBERLAIN1963(
    r1,
    r2,
    M,
    m,
    T;
    bal=true,
    sat=true,
    esc=true,
)
```

Radial exosphere projection following Chamberlain (1963). `bal`, `sat`, and `esc` select ballistic, satellite, and escaping populations.

```julia
f = projection_CHAMBERLAIN1963(
    LUNAR_RADIUS,
    LUNAR_RADIUS + 100e3,
    LUNAR_MASS,
    amu2kg(4.0),
    300.0,
)
```

Reference:

- Chamberlain, J. W. (1963), *Planetary coronae and atmospheric evaporation*.

## Julia help mode

For complete method signatures in the installed package:

```julia
?trajectory
?GlobalSphericalPosition
?MBFluxVelocityDistribution
?Spherical2DGrid
```

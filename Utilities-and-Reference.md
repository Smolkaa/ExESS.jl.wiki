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

### Periodic clamping

```julia
pclamp(x, lower, upper)
```

Periodically wraps `x` into the given interval.

### Bounded arccosine

```julia
limit_acos(x)
```

Clamps small floating-point excursions outside `[-1, 1]` before evaluating `acos`.

### Sign helper

```julia
sgn(x)
```

Sign helper with `sgn(0) = 1`.

## Solar incidence

### Solar incidence angle

```julia
solar_incidence_angle(lon, lat)
solar_incidence_angle(x)
solar_incidence_angle(grid)
```

Returns the solar incidence angle [rad] for the supplied geometry.

```julia
alpha = solar_incidence_angle(0.2, -0.1)
```

### Local solar incidence angle

```julia
local_solar_incidence_angle(lon, lat, slope, az)
local_solar_incidence_angle(lon, lat, slope, az, decl)
```

Adds local surface slope, slope azimuth, and optionally solar declination.

References include Duffie & Beckman (2013) and [Gallinger et al. (2024)](https://doi.org/10.3847/PSJ/ad84e3).

## Chamberlain 1963 projection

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

- [Chamberlain, J. W. (1963), *Planetary Coronae and Atmospheric Evaporation*](https://doi.org/10.1016/0032-0633(63)90122-3).



The solar-incidence functions are useful whenever a model depends on illumination, for example surface heating, photon-driven release, or a simple shadow-dependent loss model. Their physical interpretation depends on the chosen reference frame and illumination geometry.

`projection_CHAMBERLAIN1963` provides a compact literature-based radial exosphere projection. It is useful as an analytic model or comparison quantity; particle-resolved Monte Carlo simulations instead obtain spatial structure by sampling individual trajectories.


## Julia help mode

For complete method signatures in the installed package:

```julia
?trajectory
?GlobalSphericalPosition
?MBFluxVelocityDistribution
?Spherical2DGrid
```

## API reference

The entries below reproduce the source docstrings for the API used on this page.

<details>
<summary><code>amu2kg</code></summary>

```julia
amu2kg(amu) -> Real

Converts atomic mass unit `amu` into kilo gram.

# Arguments
- `amu::Real`: Atomic mass unit value.
```

</details>

<details>
<summary><code>AMU_Ar</code></summary>

```julia
AMU_Ar::Float64 = 39.8775

Average atomic mass of argon in (u).
Value taken from [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).
The value used is the average of the reported interval `[39.792, 39.963]` in (u).
```

</details>

<details>
<summary><code>AMU_H</code></summary>

```julia
AMU_H::Float64 = 1.007975

Average atomic mass of hydrogen in (u).
Value taken from [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).
The value used is the average of the reported interval `[1.00784, 1.00811]` in (u).
```

</details>

<details>
<summary><code>AMU_H2</code></summary>

```julia
AMU_H2::Float64

Average molecular mass of molecular hydrogen in (u).
The value is an alias for `2 * AMU_H`.
```

</details>

<details>
<summary><code>AMU_H2O</code></summary>

```julia
AMU_H2O::Float64

Average molecular mass of water in (u).
The value is an alias for `2 * AMU_H + AMU_O`.
```

</details>

<details>
<summary><code>AMU_He</code></summary>

```julia
AMU_He::Float64 = 4.002602

Average atomic mass of helium in (u).
Value taken from [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).
```

</details>

<details>
<summary><code>AMU_Ne</code></summary>

```julia
AMU_Ne::Float64 = 20.1797

Average atomic mass of neon in (u).
Value taken from [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).
```

</details>

<details>
<summary><code>AMU_O</code></summary>

```julia
AMU_O::Float64 = 15.9994

Average atomic mass of oxygen in (u).
Value taken from [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).
The value used is the average of the reported interval `[15.99903, 15.99977]` in (u).
```

</details>

<details>
<summary><code>AMU_OH</code></summary>

```julia
AMU_OH::Float64

Average molecular mass of hydroxyl radical in (u).
The value is an alias for `AMU_H + AMU_O`.
```

</details>

<details>
<summary><code>AVOGADRO_CONSTANT</code></summary>

```julia
AVOGADRO_CONSTANT::Float64 = 6.02214086e23

Avogadro constant in (mol-1).
Value taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).
```

</details>

<details>
<summary><code>BOLTZMANN_CONSTANT</code></summary>

```julia
BOLTZMANN_CONSTANT::Float64 = 1.380649e-23

Boltzmann constant in (J K-1).
Value taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).
```

</details>

<details>
<summary><code>ELEMENTARY_CHARGE</code></summary>

```julia
ELEMENTARY_CHARGE::Float64 = 1.602176634e-19

Elementary charge in (C).
Value taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).
```

</details>

<details>
<summary><code>eV2J</code></summary>

```julia
eV2J(eV) -> Real

Converts energy in electron volt `eV` to joule.

# Arguments
- `eV::Real`: Energy in electron volt.
```

</details>

<details>
<summary><code>eV2kJpmol</code></summary>

```julia
eV2kJpmol(eV) -> Real

Converts energy in electron volt `eV` to kilo joule per mole.

# Arguments
- `eV::Real`: Energy in electron volt.
```

</details>

<details>
<summary><code>GRAVITATIONAL_CONSTANT</code></summary>

```julia
GRAVITATIONAL_CONSTANT::Float64 = 6.67430e-11

Gravitational constant in (m3 kg-1 s-2).
Value taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).

**Note**: The constant has a documented uncertainty of `0.00015e-11` in (m3 kg-1 s-2).
```

</details>

<details>
<summary><code>J2eV</code></summary>

```julia
J2eV(J) -> Real

Converts energy in joule `J` to electron volt.

# Arguments
- `J::Real`: Energy in joule.
```

</details>

<details>
<summary><code>kJpmol2eV</code></summary>

```julia
kJpmol2eV(kJpmol) -> Real

Converts energy in kilo joule per mole `kJpmol` to electron volt.

# Arguments
- `kJpmol::Real`: Energy in kilo joule per mole.
```

</details>

<details>
<summary><code>limit_acos</code></summary>

```julia
limit_acos(x) -> Real

Extends the `acos` function for input outside of `[-1,1]` through clipping.

# Arguments
- `x::Real`: Input value for which to compute the arccosine.
```

</details>

<details>
<summary><code>local_solar_incidence_angle</code></summary>

```julia
local_solar_incidence_angle([S], lon, lat, slope, az, [decl])

Calculate the local solar incidence angle based in selenocentric coordinates given as `lon`
and `lat` in radians, the local slope `slope` in radians, and the azimuth `az` in radians.
The solar declination `decl` can also be provided to include seasonal effects. The optional
type `S` can be used to convert the output to the desired type.

# Arguments
- `lon::Real`: Longitude in the range (-pi, pi).
- `lat::Real`: Latitude in the range (-pi/2, pi/2).
- `slope::Real`: Local slope in radians.
- `az::Real`: Local slope azimuth in radians (0 towards east - positive towards north).
- `decl::Real`: Solar declination in radians.
```

</details>

<details>
<summary><code>lon2LT</code></summary>

```julia
lon2LT(lon) -> Real

Converts a subsolar longitude `lon` (in rad) into local time `LT`.

# Arguments
- `lon::Real`: Subsolar longitude in radians.
```

</details>

<details>
<summary><code>LT2lon</code></summary>

```julia
LT2lon(LT) -> Real

Converts a local time `LT` into a subsolar longitude `lon` (in rad).

# Arguments
- `LT::Real`: Local time in hours.
```

</details>

<details>
<summary><code>pclamp</code></summary>

```julia
pclamp(x, l, u) -> Real

Performs a periodic clamp of `x` between `l` and `u`, i.e., it returns `x` if it is within
the bounds, otherwise it returns `l + mod(x - l, u - l)`.

# Arguments
- `x::Real`: Input value to be clamped.
- `l::Real`: Lower bound of the clamp.
- `u::Real`: Upper bound of the clamp.
```

</details>

<details>
<summary><code>PLANCK_CONSTANT</code></summary>

```julia
PLANCK_CONSTANT::Float64 = 6.62607015e-34

Planck constant in (m2 kg s-1).
Value taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).
```

</details>

<details>
<summary><code>projection_CHAMBERLAIN1963</code></summary>

```julia
projection_CHAMBERLAIN1963([S::Type{<:AbstractFloat},] r1::Real, r2::Real, M::Real, m::Real, T::Real; kwargs...)

Calculates the projection fraction for a particles of mass `m` at radial distance `r2`,
assuming a known value given at radial distance `r1` of the central body with mass `M`. The
entire projection is based on an isothermal derivation assuming constant temperature `T`.

Assumes hydrostatic equilibrium and perfect-gas law with isotropic gas pressure, resulting
in the generalized form of the isothermal barometric law. The calculation is based on the
equation (14) in Chamberlain (1963).

**Key-Word Arguments**
- `bal=true`: include ballistic particles
- `sat=true`: include satellite particles
- `esc=true`: include escaping particles

**References**
- Chamberlain, 1963, "Planetary coronae and atmospheric evaporation"
- Cook et al. 2013, "New upper limits on numerous atmospheric species in the native lunar atmosphere"
```

</details>

<details>
<summary><code>sgn</code></summary>

```julia
sgn(x) -> Real

Returns the sign of `x` with the custom definition `sgn(0) = 1`.

# Arguments
- `x::Real`: Input value for which to compute the sign.
```

</details>

<details>
<summary><code>solar_incidence_angle</code></summary>

```julia
solar_incidence_angle([S], lon, lat)
solar_incidence_angle([S], x)
solar_incidence_angle([S], grid)

Calculate the solar incidence angle based in selenocentric coordinates given as `lon` and
`lat` in radians. The function can also be called with a position `x` or a grid `grid`. The
optional type `S` can be used to convert the output to the desired type.
```

</details>

<details>
<summary><code>STEFAN_BOLTZMANN_CONSTANT</code></summary>

```julia
STEFAN_BOLTZMANN_CONSTANT::Float64 = 5.670374419e-8

Stefan-Boltzmann constant in (W m-2 K-4).
Value taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).
```

</details>

<details>
<summary><code>UNIVERSAL_GAS_CONSTANT</code></summary>

```julia
UNIVERSAL_GAS_CONSTANT::Float64 = 8.314462618

Universal gas constant in (J K-1 mol-1).
Value taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).
```

</details>

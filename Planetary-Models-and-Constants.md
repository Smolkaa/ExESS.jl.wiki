ExESS provides convenience constants for the Moon, Mercury, and Ceres, plus several surface-temperature functions.

## Moon

### Constants

| Name | Description |
|---|---|
| `LUNAR_RADIUS` | Mean radius [m] |
| `LUNAR_MASS` | Mass [kg] |
| `LUNAR_DAY` | Synodic day [s] |
| `LUNAR_ROTATION_PERIOD` | Rotation period [s] |
| `LUNAR_ORBITAL_PERIOD` | Orbital period [s] |
| `LUNAR_g0` | Surface gravitational acceleration [m/s²] |

```julia
v_esc = escape_velocity(LUNAR_RADIUS, LUNAR_MASS)
```

### Diviner surface temperatures

```julia
lunar_surface_temperatures_DIVINER(lon0)
lunar_surface_temperatures_DIVINER(lon0, lon, lat)
lunar_surface_temperatures_DIVINER(lon0, x)
lunar_surface_temperatures_DIVINER(lon0, grid)
```

Returns temperatures based on Diviner measurements with subsolar longitude `lon0`.

```julia
T = lunar_surface_temperatures_DIVINER(0.0, 0.2, -0.1)
```

Reference:

- [Williams et al. (2017), *The Global Surface Temperatures of the Moon as Measured by the Diviner Lunar Radiometer Experiment*](https://doi.org/10.1016/j.icarus.2016.08.012).

### Average Diviner surface temperatures

```julia
lunar_surface_temperatures_DIVINER_avg()
lunar_surface_temperatures_DIVINER_avg(lon, lat)
lunar_surface_temperatures_DIVINER_avg(x)
lunar_surface_temperatures_DIVINER_avg(grid)
```

Uses the bundled average Diviner temperature data.

### Crider 2002 temperature model

```julia
lunar_surface_temperatures_CRIDER2002(x; T0=100, T1=280)
lunar_surface_temperatures_CRIDER2002(lon, lat; kwargs...)
lunar_surface_temperatures_CRIDER2002(grid; kwargs...)
```

```julia
T = lunar_surface_temperatures_CRIDER2002(0.5)
```

References include Crider & Vondrak (2002), Butler (1997), and Killen et al. (2019).

### Hurley 2015 temperature model

```julia
lunar_surface_temperatures_HURLEY2015(lon, lat)
lunar_surface_temperatures_HURLEY2015(x)
lunar_surface_temperatures_HURLEY2015(grid)
```

Reference:

- [Hurley et al. (2015), *An Analytic Function of Lunar Surface Temperature for Exospheric Modeling*](https://doi.org/10.1016/j.icarus.2014.08.043).

## Mercury

### Constants

| Name | Description |
|---|---|
| `MERCURY_RADIUS` | Mean radius [m] |
| `MERCURY_MASS` | Mass [kg] |
| `MERCURY_DAY` | Synodic day [s] |
| `MERCURY_SYNODIC_ROTATION_PERIOD` | Synodic rotation period [s] |
| `MERCURY_ROTATION_PERIOD` | Rotation period [s] |
| `MERCURY_ORBITAL_PERIOD` | Orbital period [s] |
| `MERCURY_ORBITAL_ECCENTRICITY` | Orbital eccentricity |
| `MERCURY_SEMI_MAJOR_AXIS` | Semi-major axis [m] |
| `MERCURY_PERIHELION` | Perihelion distance [m] |

### Mercury surface temperatures

```julia
mercury_surface_temperatures(lon, lat, TAA; kwargs...)
mercury_surface_temperatures(x, TAA; kwargs...)
mercury_surface_temperatures(grid, TAA; kwargs...)
```

`TAA` is the true anomaly angle.

Keywords:

| Keyword | Default |
|---|---:|
| `T_day_max` | `700.0` |
| `T_night_max` | `140.0` |
| `T_night_min` | `90.0` |
| `Power_Temp` | `0.2` |

```julia
T = mercury_surface_temperatures(0.0, 0.0, 0.0)
```

References include Butler (1997) and Leblanc et al. (2003).

## Ceres

| Name | Description |
|---|---|
| `CERES_RADIUS` | Mean radius [m] |
| `CERES_MASS` | Mass [kg] |
| `CERES_DAY` | Day length [s] |

```julia
v_esc = escape_velocity(CERES_RADIUS, CERES_MASS)
```

## Surface temperature and particle launch

For thermally released particles, the surface temperature sets the characteristic kinetic-energy scale. This makes the temperature models directly useful when constructing launch conditions:

```julia
m = amu2kg(AMU_He)
x0 = GlobalSphericalPosition(LUNAR_RADIUS, 0.2, -0.1)

T = lunar_surface_temperatures_HURLEY2015(x0)
v0 = rand(LocalCartesianVelocity, MBFluxVelocityDistribution(T, m))
```

The same pattern can be applied to a grid to pre-compute a spatial temperature field:

```julia
grid = Spherical2DGrid(LUNAR_RADIUS, 72, 36)
T_surface = lunar_surface_temperatures_HURLEY2015(grid)
```

> [!IMPORTANT]
> The available temperature functions represent different data products or literature parameterizations rather than interchangeable physical assumptions. Select the model appropriate to the simulation and cite its source.

Useful references include:

- [Williams et al. (2017)](https://doi.org/10.1016/j.icarus.2016.08.012) for Diviner-derived lunar surface temperatures.
- [Crider & Vondrak (2002)](https://doi.org/10.1016/S0273-1177(02)00493-3) and [Butler (1997)](https://doi.org/10.1029/97JE01347) for the Crider/Butler-style analytic formulation and volatile migration context.
- [Hurley et al. (2015)](https://doi.org/10.1016/j.icarus.2014.08.043) for the analytic lunar temperature model.
- [Leblanc & Johnson (2003)](https://doi.org/10.1016/S0019-1035(03)00147-7) for Mercury sodium-exosphere modeling context.


## API reference

The entries below reproduce the source docstrings for the API used on this page.

<details>
<summary><code>CERES_DAY</code></summary>

```julia
CERES_DAY::Float64 = 32666.40

Length of a (synodic) day on Ceres in (s).
```

</details>

<details>
<summary><code>CERES_MASS</code></summary>

```julia
CERES_MASS::Float64 = 9.393e20

Mass of Ceres in (kg).
```

</details>

<details>
<summary><code>CERES_RADIUS</code></summary>

```julia
CERES_RADIUS::Float64 = 476e3

Mean radius of Ceres in (m).
```

</details>

<details>
<summary><code>LUNAR_DAY</code></summary>

```julia
LUNAR_DAY::Float64 = 2.55144300192e6

Length of a day on the Moon, with respect to the Sun (also: synodic period), in (s).
```

</details>

<details>
<summary><code>LUNAR_g0</code></summary>

```julia
LUNAR_g0::Float64 = 1.6242654756205575

Gravitational surface acceleration on the Moon in (m s-2).

This constant is a precalculated value based on: `G * m_M / r_M^2`, with the gravitational constant `G`, the lunar mass `m_M`, and the meand lunar radius `r_M`.
```

</details>

<details>
<summary><code>LUNAR_MASS</code></summary>

```julia
LUNAR_MASS::Float64 = 7.346e22

Mass of the Moon in (kg).
```

</details>

<details>
<summary><code>LUNAR_ORBITAL_PERIOD</code></summary>

```julia
LUNAR_ORBITAL_PERIOD::Float64 = 2.36059488e6

Length of the orbital period of the Moon around Earth in (s).
```

</details>

<details>
<summary><code>LUNAR_RADIUS</code></summary>

```julia
LUNAR_RADIUS::Float64 = 1737400e0

Radius of the Moon in (m) (volumetric mean).
```

</details>

<details>
<summary><code>LUNAR_ROTATION_PERIOD</code></summary>

```julia
LUNAR_ROTATION_PERIOD::Float64 = 2.36059488e6

Length of the revolution period of the Moon in (s).
```

</details>

<details>
<summary><code>lunar_surface_temperatures_CRIDER2002</code></summary>

```julia
lunar_surface_temperatures_CRIDER2002([S], x; kwargs...)
lunar_surface_temperatures_CRIDER2002([S], lon, lat; kwargs...)
lunar_surface_temperatures_CRIDER2002([S], grid; kwargs...)

Calculates the lunar surface temperatures based on the analytic formula given in Crider et
al. 2002. The input is given either as the solar zenith angle `x` in radians, or a sub-solar
position `lon` and `lat` in radians. Both approaches can be used with vectorized inputs as
well as a grid of points defined in `grid`.

# Key-Word Arguments
- `T0::Real=100`: Minimum (night time) temperature in Kelvin.
- `T1::Real=280`: Amplitude of cosine temperature variation in Kelvin.
```

</details>

<details>
<summary><code>lunar_surface_temperatures_DIVINER</code></summary>

```julia
lunar_surface_temperatures_DIVINER([S], lon0)
lunar_surface_temperatures_DIVINER([S], lon0, lon, lat)
lunar_surface_temperatures_DIVINER([S], lon0, x)
lunar_surface_temperatures_DIVINER([S], lon0, grid)

Returns the Diviner measurements based lunar surface temperatures, with the subsolar point
shifted by `lon0` (in radians) in the range of (0, 2 * pi) from the center. The input parameters
are in spherical, sub-solar coordinates.

# References
- Williams, J.-P., Paige, D. A., Greenhagen, B. T., & Sefton-Nash, E. (2017). The global surface temperatures of the Moon as measured by the Diviner Lunar Radiometer Experiment. Icarus, 283, 300--325. DOI: 10.1016/j.icarus.2016.08.012
```

</details>

<details>
<summary><code>lunar_surface_temperatures_DIVINER_avg</code></summary>

```julia
lunar_surface_temperatures_DIVINER_avg([S])
lunar_surface_temperatures_DIVINER_avg([S], lon, lat)
lunar_surface_temperatures_DIVINER_avg([S], x)
lunar_surface_temperatures_DIVINER_avg([S], grid)

Returns the Diviner measurements based averaged lunar surface temperatures. The input
parameters are in spherical, sub-solar coordinates, with the longitude `lon` in the range
(-pi, pi) and the latitude `lat` in the range (-pi/2, pi/2).

# References
- Williams, J.-P., Paige, D. A., Greenhagen, B. T., & Sefton-Nash, E. (2017). The global surface temperatures of the Moon as measured by the Diviner Lunar Radiometer Experiment. Icarus, 283, 300--325. DOI: 10.1016/j.icarus.2016.08.012
```

</details>

<details>
<summary><code>lunar_surface_temperatures_HURLEY2015</code></summary>

```julia
lunar_surface_temperatures_HURLEY2015([S], x)
lunar_surface_temperatures_HURLEY2015([S], lon, lat)
lunar_surface_temperatures_HURLEY2015([S], grid)

Calculates the lunar surface temperatures based on the analytic formula given in Hurley et
al. 2015. The input parameters are in spherical, sub-solar coordinates, with the longitude
`lon` in the range (-pi, pi) and the latitude `lat` in the range (-pi/2, pi/2).

# References
- Hurley et al. (2015), An analytic function of lunar surface temperature for exospheric modeling, DOI: 10.1016/j.icarus.2014.08.043
```

</details>

<details>
<summary><code>MERCURY_DAY</code></summary>

```julia
MERCURY_DAY::Float64 = 1.520136e7

Length of a day on Mercury in (s). Equivalent to approx. 175.9417 Earth days.
```

</details>

<details>
<summary><code>MERCURY_MASS</code></summary>

```julia
MERCURY_MASS::Float64 = 3.3010e23

Mass of Mercury in (kg).
```

</details>

<details>
<summary><code>MERCURY_ORBITAL_ECCENTRICITY</code></summary>

```julia
MERCURY_ORBITAL_ECCENTRICITY::Float64 = 0.2056

Orbital eccentricity of Mercury.
```

</details>

<details>
<summary><code>MERCURY_ORBITAL_PERIOD</code></summary>

```julia
MERCURY_ORBITAL_PERIOD::Float64 = 7.77333024e6

Orbital period of Mercury in (s). Equivalent to 87.9691 Earth days.
```

</details>

<details>
<summary><code>MERCURY_PERIHELION</code></summary>

```julia
MERCURY_PERIHELION::Float64 = 46e9

Perihelion distance of Mercury in (m).
```

</details>

<details>
<summary><code>MERCURY_RADIUS</code></summary>

```julia
MERCURY_RADIUS::Float64 = 2439.7e3

Radius of Mercury in (m) (volumetric mean).
```

</details>

<details>
<summary><code>MERCURY_ROTATION_PERIOD</code></summary>

```julia
MERCURY_ROTATION_PERIOD::Float64 = 5.0670144e6

Length of a rotation period of Mercury in (s). Equivalent to 58.646 Earth days.
```

</details>

<details>
<summary><code>MERCURY_SEMI_MAJOR_AXIS</code></summary>

```julia
MERCURY_SEMI_MAJOR_AXIS::Float64 = 57.909e9

Semi-major axis of Mercury's orbit in (m).
```

</details>

<details>
<summary><code>mercury_surface_temperatures</code></summary>

```julia
mercury_surface_temperatures([S], lon, lat, TAA; kwargs...)

# Arguments
- (optional) `S::Type{<:AbstractFloat}`: Output type.
- `lon::Real` or `lon::AbstractVector`: Longitude(s) in the range (-pi, pi).
- `lat::Real` or `lat::AbstractVector`: Latitude(s) in the range (-pi/2, pi/2).
- `TAA::Real` or `TAA::AbstractVector`: True anomaly angle(s) in the range (-pi, pi).

# Key-Word Arguments
- `T_day_max::Real=700.0`: Maximum dayside temperature at perihelion (K).
- `T_night_max::Real=140.0`: Maximum nightside temperature (K).
- `T_night_min::Real=90.0`: Minimum nightside temperature (K).
- `Power_Temp::Real=0.2`: Power for the cosine dependence of the temperature on the solar zenith angle.

# References (TODO)
- Butler 1997
- Leblanc 2003
- Verkercke?
```

</details>

<details>
<summary><code>MERCURY_SYNODIC_ROTATION_PERIOD</code></summary>

```julia
MERCURY_SYNODIC_ROTATION_PERIOD::Float64 = 1.520136e7

Length of a synodic period (one day) of Mercury in (s). Equivalent to approx. 175.9417 Earth days.
```

</details>

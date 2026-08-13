# Planetary Models and Constants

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

### `lunar_surface_temperatures_DIVINER`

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

- Williams et al. (2017), Icarus 283, 300–325. DOI: `10.1016/j.icarus.2016.08.012`.

### `lunar_surface_temperatures_DIVINER_avg`

```julia
lunar_surface_temperatures_DIVINER_avg()
lunar_surface_temperatures_DIVINER_avg(lon, lat)
lunar_surface_temperatures_DIVINER_avg(x)
lunar_surface_temperatures_DIVINER_avg(grid)
```

Uses the bundled average Diviner temperature data.

### `lunar_surface_temperatures_CRIDER2002`

```julia
lunar_surface_temperatures_CRIDER2002(x; T0=100, T1=280)
lunar_surface_temperatures_CRIDER2002(lon, lat; kwargs...)
lunar_surface_temperatures_CRIDER2002(grid; kwargs...)
```

```julia
T = lunar_surface_temperatures_CRIDER2002(0.5)
```

References include Crider & Vondrak (2002), Butler (1997), and Killen et al. (2019).

### `lunar_surface_temperatures_HURLEY2015`

```julia
lunar_surface_temperatures_HURLEY2015(lon, lat)
lunar_surface_temperatures_HURLEY2015(x)
lunar_surface_temperatures_HURLEY2015(grid)
```

Reference:

- Hurley et al. (2015), Icarus. DOI: `10.1016/j.icarus.2014.08.043`.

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

### `mercury_surface_temperatures`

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

# Drivers and Distributions

ExESS provides distributions for particle speeds, velocities, and source positions, plus a few physical-chemistry helpers.

## Distribution interface

Depending on the distribution, the following methods are available:

| Function | Description |
|---|---|
| `rand(d)` | Draw one sample |
| `rand(d, N)` | Draw `N` samples |
| `pdf(d, x)` | Probability density |
| `cdf(d, x)` | Cumulative probability |
| `mean(d)` | Mean |
| `mode(d)` | Mode |
| `rms(d)` | Root-mean-square value |

## Maxwell-Boltzmann distributions

Constructors use temperature `T` [K] and particle mass `m` [kg]:

```julia
d = MBSpeedDistribution(T, m)
```

Available types:

| Type | Quantity |
|---|---|
| `MBAzimuthDistribution` | Azimuth |
| `MBElevationDistribution` | Elevation |
| `MBSpeedDistribution` | Speed |
| `MBVelocityDistribution` | 3-D velocity |
| `MBFluxAzimuthDistribution` | Flux-weighted azimuth |
| `MBFluxElevationDistribution` | Flux-weighted elevation |
| `MBFluxSpeedDistribution` | Flux-weighted speed |
| `MBFluxVelocityDistribution` | Flux-weighted 3-D velocity |

Example:

```julia
m = amu2kg(4.0)
d = MBFluxVelocityDistribution(250.0, m)

v = rand(LocalCartesianVelocity, d)
V = rand(LocalCartesianVelocity, d, 1000)
```

Scalar distributions can be evaluated directly:

```julia
d = MBSpeedDistribution(250.0, m)

pdf(d, 500.0)
cdf(d, 500.0)
mean(d)
mode(d)
rms(d)
```

## Surface distributions

### `EqualSurfaceDistribution`

```julia
d = EqualSurfaceDistribution(LUNAR_RADIUS)

x = rand(GlobalSphericalPosition, d)
```

Samples uniformly over a spherical surface.

### `SolarSurfaceDistribution`

```julia
d = SolarSurfaceDistribution(LUNAR_RADIUS)

x = rand(GlobalSphericalPosition, d)
```

Samples the solar-weighted surface distribution implemented by ExESS.

Both distributions support direct sampling into global spherical or Cartesian position types.

## `PSDSpeedDistribution`

```julia
PSDSpeedDistribution(T, m)
PSDSpeedDistribution(T, m, v0, k)
```

Particle-speed distribution for photon-stimulated desorption.

```julia
d = PSDSpeedDistribution(400.0, amu2kg(23.0))

pdf(d, 1000.0)
mean(d)
mode(d)
rand(d)
```

Reference:

- Gamborino, D. & Wurz, P. (2018), *Velocity distribution function of Na released by photons from planetary surfaces*, Planetary and Space Science 159, 97–104. DOI: `10.1016/j.pss.2018.04.021`.

## `arrhenius`

```julia
arrhenius(A, T, Ea)
arrhenius(T, Ea)
```

Arrhenius rate constant. If `A` is omitted, ExESS uses `k_B T / h`.

```julia
k = arrhenius(300.0, eV2J(0.5))
```

## `diffusion_time`

```julia
diffusion_time(h, D0, T, E)
```

Diffusion timescale [s].

```julia
tau = diffusion_time(
    1e-6,
    1e-10,
    300.0,
    eV2J(0.5),
)
```

References include:

- Grumpe et al. (2019), Icarus 321, 486–507. DOI: `10.1016/j.icarus.2018.11.025`.
- Morrissey et al. (2022), Icarus 379, 114979. DOI: `10.1016/j.icarus.2022.114979`.

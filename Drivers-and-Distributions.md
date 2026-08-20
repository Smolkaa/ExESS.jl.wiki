ExESS provides distributions for particle speeds, velocities, and source positions, plus a few physical-chemistry helpers. These objects are useful when Monte Carlo particles must be initialized from a physical source model.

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

> [!TIP]
> The non-flux Maxwell-Boltzmann forms weight samples according to the thermal distribution itself. A **flux** distribution additionally weights particles by the rate at which they cross a surface, so faster outward-moving particles contribute more strongly. For particles emitted thermally through a surface into an exosphere, the flux form is usually the relevant launch distribution.

```julia
m = amu2kg(AMU_He)
T = 250.0

d = MBFluxVelocityDistribution(T, m)
v = rand(LocalCartesianVelocity, d)
```

Scalar distributions can be evaluated directly:

```julia
d = MBSpeedDistribution(T, m)

pdf(d, 500.0)
cdf(d, 500.0)
mean(d)
mode(d)
rms(d)
```

See **[[Frequently Asked Questions]]** for a concise comparison of the velocity and flux-velocity distributions.

## Surface source distributions

### Uniform surface sampling

```julia
d = EqualSurfaceDistribution(LUNAR_RADIUS)
x = rand(GlobalSphericalPosition, d)
```

Samples uniformly over a spherical surface.

### Solar-weighted surface sampling

```julia
d = SolarSurfaceDistribution(LUNAR_RADIUS)
x = rand(GlobalSphericalPosition, d)
```

Samples the solar-weighted surface distribution implemented by ExESS.

Both distributions support direct sampling into global spherical or Cartesian position types.

A simulation can combine different source populations by first choosing the source and then sampling the appropriate spatial distribution:

```julia
solar_fraction = 0.7

if rand() < solar_fraction
    x0 = rand(
        GlobalSphericalPosition,
        SolarSurfaceDistribution(LUNAR_RADIUS),
    )
else
    x0 = rand(
        GlobalSphericalPosition,
        EqualSurfaceDistribution(LUNAR_RADIUS),
    )
end
```

`solar_fraction` should represent the **total source contribution**, not necessarily the ratio of local flux densities. If source rates are defined per unit area, account for the relevant source area when converting them to total particle rates.

## Temperature-dependent thermal launch

The local surface temperature can be coupled directly to a launch distribution:

```julia
m = amu2kg(AMU_He)

x0 = rand(
    GlobalSphericalPosition,
    SolarSurfaceDistribution(LUNAR_RADIUS),
)

T = lunar_surface_temperatures_HURLEY2015(x0)
v0 = rand(LocalCartesianVelocity, MBFluxVelocityDistribution(T, m))
```

This is the basic thermal-launch step used in many particle-based surface-bounded exosphere models: the source determines **where** the particle enters the simulation, while the local temperature and mass determine the thermal velocity scale.

- [Hurley et al. (2015)](https://doi.org/10.1016/j.icarus.2014.08.043) gives the analytic lunar temperature function used above.
- [Grava et al. (2020)](https://doi.org/10.1093/mnras/staa3884) discusses the lunar helium exosphere, thermal accommodation, and source constraints.
- [Armand (1977)](https://doi.org/10.1016/0039-6028(77)90414-9) discusses velocity distributions of thermally desorbed atoms.

## Photon Stimulated Desorption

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

- [Gamborino & Wurz (2018), *Velocity Distribution Function of Na Released by Photons from Planetary Surfaces*](https://doi.org/10.1016/j.pss.2018.04.021).

## Arrhenius rates

```julia
arrhenius(A, T, Ea)
arrhenius(T, Ea)
```

Arrhenius rate constant. If `A` is omitted, ExESS uses `k_B T / h`.

```julia
k = arrhenius(300.0, eV2J(0.5))
```

## Diffusion time

```julia
diffusion_time(h, D0, T, E)
```

Diffusion timescale [s]:

```julia
tau = diffusion_time(
    1e-6,
    1e-10,
    300.0,
    eV2J(0.5),
)
```

References:

- [Grumpe et al. (2019)](https://doi.org/10.1016/j.icarus.2018.11.025), *Time-Of-Day-Dependent Behavior of Surficial Lunar Hydroxyl/Water*.
- [Morrissey et al. (2022)](https://doi.org/10.1016/j.icarus.2022.114979), *Simulating the Diffusion of Hydrogen in Amorphous Silicates*.

## API reference

The entries below reproduce the source docstrings for the API used on this page.

<details>
<summary><code>arrhenius</code></summary>

```julia
arrhenius([S], [A], T, Ea)

Implementation of the Arrhenius Equation, with the pre-exponential factor `A`, the
temperature `T`, and the activation energy `Ea`. The function returns the rate constant in
units of `A`. Additionally, the function takes an optional type parameter `S` to specify the
output type of the function.

The pre-exponential factor `A` can also be an optional input. If not given, the function
will calculate the pre-exponential factor based on `A = k_B * T / h`, with Boltzmann's
constant `k_B`, and Planck's constant `h`.

# Arguments
- (optional) `A::Real`: pre-exponential factor
- `T::Real`: temperature (K)
- `Ea::Real`: activation energy (J)
- (optional) `S::Type{<:AbstractFloat}`: output type
```

</details>

<details>
<summary><code>cdf</code></summary>

```julia
cdf([S], d, [l], u) -> Real

Computes the cumulative distribution function (CDF) of the distribution `d` between the
lower limit `l` and upper limit `u`. If only the upper limit `u` is provided, the lower
limit is assumed to be the minimum value of the distribution. Additionally accepts a type
`S` to cast the result to a specific floating point type. The format of the limits `l` and
`u` depend on the distribution type.

# Arguments
- `d::AbstractDistribution`: distribution to compute the CDF for
- `l`: lower limit of the CDF computation (optional)
- `u`: upper limit of the CDF computation
- `S::Type{<:AbstractFloat}`: floating point type to cast the result to (optional)
```

</details>

<details>
<summary><code>diffusion_time</code></summary>

```julia
diffusion_time([S], h, D0, T, E)

Calculates the time scale of diffusive transport of a species over a distance of `h` in (m),
based on a diffusion coefficient `D0` in (m2/s), temperature `T` in (K), and diffusion
energy `E` in (J). The function returns the time scale in (s). The calculation is based on
the Arrhenius law. See the function `arrhenius` for more information.

# Arguments
- `h::Real`: distance (m)
- `D0::Real`: diffusion coefficient (m2/s)
- `T::Real`: temperature (K)
- `E::Real`: diffusion energy (J)
- (optional) `S::Type{<:AbstractFloat}`: output type

# References
- Grumpe, A., Wöhler, C., Berezhnoy, A. A., & Shevchenko, V. V. (2019). Icarus, 321, 486-507. doi: 10.1016/j.icarus.2018.11.025
- Morrissey, L. S. et al. (2022). Icarus, 379, 114979. doi: 10.1016/j.icarus.2022.114979
```

</details>

<details>
<summary><code>EqualSurfaceDistribution</code></summary>

```julia
EqualSurfaceDistribution{S<:AbstractFloat}
EqualSurfaceDistribution(r)

Custom struct defining an equal surface distribution based on the surface area of a sphere.
If sampled, returns a uniformly distributed random point on the surface of a sphere in
spherical coordinates (radius, longitude, latitude).

# Arguments
- `r::Real`: Radius of the central planetary body (m)

# Usage
The distribution is to be used with the statistic functions:
- `cdf(..., l, u)` to evaluate the cumulative distribution function between two points `l` and `u`.
- `pdf(..., x)` to evaluate the probability density function at a given point `x`.
- `rand([S], ..., [N])` to draw random points on a spherical surface.
```

</details>

<details>
<summary><code>MBAzimuthDistribution</code></summary>

```julia
MBAzimuthDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann azimuth angle distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `-pi` and `pi`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>MBElevationDistribution</code></summary>

```julia
MBElevationDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann elevation angle distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `-pi/2` and `pi/2`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>MBFluxAzimuthDistribution</code></summary>

```julia
MBFluxAzimuthDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann flux azimuth angle distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `-pi` and `pi`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>MBFluxElevationDistribution</code></summary>

```julia
MBFluxElevationDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann flux elevation angle distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `0` and `pi/2`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>MBFluxSpeedDistribution</code></summary>

```julia
MBFluxSpeedDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann flux speed distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `0` and `Inf`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>MBFluxVelocityDistribution</code></summary>

```julia
MBFluxVelocityDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann flux velocity distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `(-Inf, -Inf, 0)` and `(Inf, Inf, Inf)`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>MBSpeedDistribution</code></summary>

```julia
MBSpeedDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann speed distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `0` and `Inf`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>MBVelocityDistribution</code></summary>

```julia
MBVelocityDistribution(T, m)

Custom struct defining a (3D) Maxwell-Boltzmann velocity distribution, based on the temperature `T` in (K) and the mass `m` in (kg).

# Arguments
- `T::Real`: Temperature (K)
- `m::Real`: Mass (kg)

# Notes
- The lower and upper bounds of the distribution are `(-Inf, -Inf, 0)` and `(Inf, Inf, Inf)`, respectively.
- Defined Methods: `rand`, `cdf`, `pdf`
```

</details>

<details>
<summary><code>mean</code></summary>

```julia
mean([S], d) -> Real

`Statistics.mean` extension. Computes the mean of the distribution `d`. Additionally accepts
a type `S` to cast the result to a specific floating point type.

# Arguments
- `d::AbstractDistribution`: distribution to compute the mean for
- `S::Type{<:AbstractFloat}`: floating point type to cast the result to (optional)
```

</details>

<details>
<summary><code>mode</code></summary>

```julia
mode([S], d) -> Real

Computes the mode of the distribution `d`. Additionally accepts a type `S` to cast the
result to a specific floating point type.

# Arguments
- `d::AbstractDistribution`: distribution to compute the mode for
- `S::Type{<:AbstractFloat}`: floating point type to cast the result to (optional)
```

</details>

<details>
<summary><code>pdf</code></summary>

```julia
pdf([S], d, x) -> Real

Computes the probability density function (PDF) of the distribution `d` at the value `x`.
Additionally accepts a type `S` to cast the result to a specific floating point type. The
format of the value `x` depends on the distribution type.

# Arguments
- `d::AbstractDistribution`: distribution to compute the PDF for
- `x`: value at which to compute the PDF
- `S::Type{<:AbstractFloat}`: floating point type to cast the result to (optional)
```

</details>

<details>
<summary><code>PSDSpeedDistribution</code></summary>

```julia
PSDSpeedDistribution(T, m, [v0=575], [k=1.7f0])

Custom struct defining a Weibull distribution to describe the speed distribution of
particles released by photon-stimulated-desorption (PSD), based on the works of Gamborino
et al. (2018). The distribution is defined by the surface temperature `T`, the particle's
mass `m`, the offset speed `v0`, and the shape parameter `k`.

The distribution is zero for speeds lower than `v0`.

Defined following functions are defined for the distribution: `pdf`, `cdf`, `rand`,
`Statistics.mean`, `mode`.

# Arguments
- `T::Real`: Surface temperature (K)
- `m::Real`: Mass of the particle (kg)
- `v0::Real=575`: Offset speed (m s-1); default value based on Gamborino (2018)
- `k::Real=1.7f0`: Shape parameter (-); default value based on Gamborino (2018)

# References
- Gamborino, D., & Wurz, P. (2018). Velocity distribution function of Na released by photons
  from planetary surfaces. Planetary and Space Science, 159, 97-104.
  DOI: 10.1016/j.pss.2018.04.021
```

</details>

<details>
<summary><code>rand</code></summary>

```julia
rand([S], d, [N])

`Base.rand` extension. Generates a random value from the distribution `d`. Additionally
accepts a type `S` to cast the result to a specific floating point type, and an integer `N`
to generate `N` random samples automatically.

# Arguments
- `d::AbstractDistribution`: distribution to generate the random sample from
- `N::Integer`: number of random samples to generate (optional)
- `S::Type{<:AbstractFloat}`: floating point type to cast the result to (optional)
```

</details>

<details>
<summary><code>rms</code></summary>

```julia
rms([S], d) -> Real

Computes the root mean square (RMS) of the distribution `d`. Additionally accepts a type
`S` to cast the result to a specific floating point type.

# Arguments
- `d::AbstractDistribution`: distribution to compute the RMS for
- `S::Type{<:AbstractFloat}`: floating point type to cast the result to (optional)
```

</details>

<details>
<summary><code>SolarSurfaceDistribution</code></summary>

```julia
SolarSurfaceDistribution{S<:AbstractFloat}
SolarSurfaceDistribution(r)

Custom struct defining a surface distribution based on the influence of the solar wind.
If sampled, returns a solar-wind distributed random point on the Sun-facing surface
(i.e. subsolar longitude in `-pi/2 <= lon <= pi/2`) of a sphere in spherical coordinates
(radius, longitude, latitude).

# Arguments
- `r::Real`: Radius of the central planetary body (m)

# Usage
The distribution is to be used with the statistic functions `cdf`, `pdf`, and `rand`.
```

</details>

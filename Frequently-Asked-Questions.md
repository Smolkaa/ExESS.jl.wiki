This page collects short answers to recurring questions about using ExESS in exosphere simulations. It is intentionally small and can be extended as new questions arise.

<details>
<summary><strong>How do you handle photoionization in an exosphere simulation?</strong></summary>

ExESS does not currently impose a photoionization model. In a Monte Carlo simulation, photoionization can be implemented as a stochastic sink along the particle trajectory.

For a constant photoionization rate $\nu$ over a time interval $\Delta t$, the survival probability is

$$
P_\mathrm{survive} = \exp(-\nu\Delta t),
$$

and therefore

$$
P_\mathrm{loss} = 1 - \exp(-\nu\Delta t).
$$

A minimal implementation is:

```julia
function photoionized(rate, delta_t)
    return rand() > exp(-rate * delta_t)
end
```

Applied to a sampled trajectory:

```julia
rate = 5.25e-8  # example rate (s-1)

for (x, delta_t) in zip(X_cart, dt)
    if photoionized(rate, delta_t)
        # remove the neutral particle from the simulation
        break
    end
end
```

If ionization is only allowed in sunlight, add a geometry-dependent illumination test. For example, for a **spherical Moon and a global frame with +x pointing toward the Sun**, a simple cylindrical shadow test is:

```julia
function sunlit(x)
    return x.x > 0 || x.y^2 + x.z^2 > LUNAR_RADIUS^2
end

for (x, delta_t) in zip(X_cart, dt)
    if sunlit(x) && photoionized(rate, delta_t)
        break
    end
end
```

> [!WARNING]
> This shadow test is only an example; adapt it when using another reference frame, body shape, or illumination geometry. Likewise, the ionization rate should be chosen for the species, solar conditions, and heliocentric distance used in the simulation.

The lunar-helium example uses this same exponential survival-probability approach with an illumination check.

References:

- [Huebner, Keady & Lyon (1992), *Solar Photo Rates for Planetary Atmospheres and Atmospheric Pollutants*](https://doi.org/10.1007/978-94-017-3023-5_1).
- [Huebner & Mukherjee (2015), *Photoionization and Photodissociation Rates in Solar and Blackbody Radiation Fields*](https://doi.org/10.1016/j.pss.2014.11.022).
- [Bochsler et al. (2014), *Solar Photoionization Rates for Interstellar Neutrals in the Inner Heliosphere: H, He, O, and Ne*](https://doi.org/10.1088/0067-0049/210/1/12).

</details>

<details>
<summary><strong>What is the difference between Maxwell-Boltzmann and Maxwell-Boltzmann Flux velocity distributions?</strong></summary>

The non-flux Maxwell-Boltzmann distribution weights samples according to the thermal distribution itself. A flux distribution describes particles **crossing a surface** and therefore adds weighting by the outward normal velocity. Faster particles and trajectories directed more strongly through the surface contribute more to the flux.

In ExESS:

```julia
m = amu2kg(AMU_He)
T = 300.0

thermal = MBVelocityDistribution(T, m)
flux    = MBFluxVelocityDistribution(T, m)

v_thermal = rand(LocalCartesianVelocity, thermal)
v_flux    = rand(LocalCartesianVelocity, flux)
```

A useful rule of thumb is:

- use `MBVelocityDistribution` when representing a thermal velocity population without flux weighting;
- use `MBFluxVelocityDistribution` when sampling particles emitted through a surface, for example thermal desorption into an exosphere.

The lunar-helium example uses `MBFluxVelocityDistribution` for surface launches.

For background on desorption velocity distributions, see [Armand (1977)](https://doi.org/10.1016/0039-6028(77)90414-9).

</details>

<details>
<summary><strong>When should I use <code>trajectory</code> instead of <code>landing_position</code> or <code>time_of_flight</code>?</strong></summary>

Use `landing_position` or `time_of_flight` when the particle follows a gravity-only ballistic hop and only the endpoint or duration is needed. These analytic helpers are faster than integrating the complete path. They return `NaN` values if the particle escapes.

Use `trajectory` when the complete path, intermediate states, custom acceleration, or numerical boundary control is required. It returns an interpolatable SciML `ODESolution`.

```julia
# Start a ballistic hop at the lunar surface.
x_surface = GlobalSphericalPosition(LUNAR_RADIUS, 0.0, 0.0)
v0 = LocalCartesianVelocity(500.0, 0.0, 500.0)  # east, north, up (m/s)

# Use the analytic helpers when only the result of the hop is needed.
x_land = landing_position(x_surface, v0)
flight_time = time_of_flight(x_surface, v0)  # (s)

# Start just above the numerical integration boundary.
x_start = GlobalSphericalPosition(LUNAR_RADIUS + 1.0, 0.0, 0.0)
sol = trajectory(x_start, v0)

# Evaluate the integrated path halfway through the simulation.
sample_time = sol.t[end] / 2
x_midpoint = GlobalSphericalPosition(sol, sample_time)
```

</details>

<details>
<summary><strong>How do I model a planetary body other than the Moon?</strong></summary>

Replace every Moon-specific default used by the calculation. For analytic ballistic helpers, provide the central-body mass with `m`. For numerical integration, provide an acceleration function with the correct mass and set `rmin` to the body's surface radius.

For Mercury, the required constants are included in ExESS:

```julia
# Define the launch state at Mercury.
x_surface = GlobalSphericalPosition(MERCURY_RADIUS, 0.0, 0.0)
x_start = GlobalSphericalPosition(MERCURY_RADIUS + 1.0, 0.0, 0.0)
v0 = LocalCartesianVelocity(500.0, 0.0, 500.0)  # east, north, up (m/s)

# Pass Mercury's mass to the analytic gravity-only helpers.
x_land = landing_position(x_surface, v0; m=MERCURY_MASS)
flight_time = time_of_flight(x_surface, v0; m=MERCURY_MASS)  # (s)

# Use the same mass in the numerical acceleration function.
gravity_mercury(x, v) = ddx_gravity(x; m=MERCURY_MASS)

sol = trajectory(
    x_start,
    v0;
    ddx=gravity_mercury,
    rmin=MERCURY_RADIUS,  # surface boundary (m)
)
```

For another body, replace `MERCURY_RADIUS` and `MERCURY_MASS` with the appropriate values. Surface-temperature, source, and loss models must be selected separately because changing the gravitational parameters does not change those physical assumptions.

</details>

<!-- Add new questions above this line. -->

## API reference

The entries below reproduce the source docstrings for the API used on this page.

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

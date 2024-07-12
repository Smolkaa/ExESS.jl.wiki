With temperature being one of the main drivers of exospheres, Maxwellian distributions 
are a common way to describe velocity and energy distributions for thermal processes. The
`ExESS.jl` package provides both Maxwell-Boltzmann distribution as well as flux-weighted 
Maxwell-Boltzmann distributions for azimuth, elevation, speed, and velocity:

| Maxwell-Boltzmann Distributions | Type | Utility Functions |
|:--------------------------------|:-----|:------------------|
| Azimuth angle distribution | [`MBAzimuthDistribution`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/drivers/maxwellian.jl) | `cdf`, `pdf`, `rand`| 
| Elevation angle distribution | [`MBElevationDistribution`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/drivers/maxwellian.jl) | `cdf`, `pdf`, `rand` | 
| Speed distribution | [`MBSpeedDistribution`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/drivers/maxwellian.jl) | `cdf`, `mean`, `mode`, `pdf`, `rand`, `rms` | 
| Velocity (3D) distribution | [`MBVelocityDistribution`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/drivers/maxwellian.jl) | `cdf`, `pdf`, `rand` | 

| Maxwell-Boltzmann Flux Distributions | Type | Utility Functions |
|:-------------------------------------|:-----|:------------------|
| Azimuth angle distribution | [`MBFluxAzimuthDistribution`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/drivers/maxwellian.jl) | `cdf`, `pdf`, `rand`|
| Elevation angle distribution | [`MBFluxElevationDistribution`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/drivers/maxwellian.jl) | `cdf`, `pdf`, `rand`|
| Speed distribution | [`MBFluxSpeedDistribution`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/drivers/maxwellian.jl) | `cdf`, `mean`, `mode`, `pdf`, `rand`, `rms` | 
| Velocity (3D) distribution | [`MBFluxVelocityDistribution`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/drivers/maxwellian.jl) | `cdf`, `pdf`, `rand`|

The utility functions provide statistics functions that can readily be used for each individual probability distribution.


## Creating a Maxwellian Distribution

All Maxwellian distributions are created based on the temperature `T` and 
the mass `m` of the particles. The temperature is given in Kelvin, and the mass is given in
kilograms _(to convert particle masses from amu to kg, the utility function [`amu2kg`](https://github.com/Smolkaa/ExESS.jl/blob/bfbe56d325aa72bd17d4d057c855a64b3c9c6659/src/base/utils.jl) can
be used)_.

Here are some examples of the creation of Maxwellian distributions:

```julia
# Maxwell-Boltzmann Azimuth distribution @300K for a 4amu particle (He)
MBAzimuthDistribution(300, amu2kg(4))

# Maxwell-Boltzmann Flux Elevation distribution @250K for a 17amu particle (OH)
MBFluxElevationDistribution(250, amu2kg(17))

# Maxwell-Boltzmann Speed distribution @200K for a 2amu particle (H2)
MBSpeedDistribution(200, amu2kg(2))

# Maxwell-Boltzmann Velocity distribution @400K for a 18amu particle (H2O)
MBFluxVelocityDistribution(400, amu2kg(18))
```

## Sampling a distribution

Every distribution can be sampled using the `rand` function from Julia's `Base` module.
_Note that it is generally recommended to create the distribution inside of the `rand` 
call due to performance reasons._

```julia
julia> rand(MBAzimuthDistribution(300, amu2kg(4)))
-2.5037397119677847

julia> rand(MBFluxElevationDistribution(250, amu2kg(17)))
1.1000197273309558

julia> rand(MBSpeedDistribution(200, amu2kg(2)))
895.9379184460714

julia> rand(MBFluxVelocityDistribution(400, amu2kg(18)))
(61.420488942978906, 407.456963026752, 273.7524742509639)
```

Please note that the velocity samples are returned using a local cartesian coordinate system.
For more information on the respective coordinate systems, see the 
[coordinates documentation](../base/coordinates.md). The `rand` call can also take a `Type` 
argument as its first parameter which automatically converts the sample into the desired 
type. Here, we could, for example, directly use the correct coordinate type 
[`LocalCartesianVelocity`](@ref) to get the samples in the correct coordinate system:

```julia
julia> rand(LocalCartesianVelocity, MBFluxVelocityDistribution(400, amu2kg(18)))
LocalCartesianVelocity{Float64}(-46.64345872664112, 981.7319895918217, 719.4290244310624)
```

Note that passing a different velocity type will result in an error, providing an additional 
safety net for the user:

```julia
julia> rand(GlobalCartesianVelocity, MBFluxVelocityDistribution(400, amu2kg(18)))
ERROR: MethodError: no method matching rand(::Type{GlobalCartesianVelocity}, ::MBFluxVelocityDistribution{Float64})
  ...
```
With temperature being one of the main drivers of exospheres, Maxwellian distributions 
are a common way to describe velocity and energy distributions for thermal processes. The
`ExESS.jl` package provides both Maxwell-Boltzmann distribution as well as flux-weighted 
Maxwell-Boltzmann distributions for azimuth, elevation, speed, and velocity.

## Creating a Maxwellian Distribution

All Maxwellian distributions are created based on the temperature `T` and 
the mass `m` of the particles. The temperature is given in Kelvin, and the mass is given in
kilograms _(to convert particle masses from amu to kg, the utility function [`amu2kg`](@ref) can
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

!!! note
    Note that it is generally recommended to create the distribution inside of the `rand` 
    call due to performance reasons.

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

Please note that the velocity samples are returned in a local cartesian coordiante system.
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

Closest candidates are:
  rand(::Type{<:AbstractFloat}, ::ExESS.AbstractDistribution)
   @ ExESS ~/repos/exess/gh.exess.jl/src/base/statistics.jl:61
  rand(::Type{<:LocalCartesianVelocity}, ::Union{MBFluxVelocityDistribution, MBVelocityDistribution})
   @ ExESS ~/repos/exess/gh.exess.jl/src/drivers/maxwellian.jl:268
  rand(::Type{<:AbstractFloat}, ::Union{MBFluxVelocityDistribution, MBVelocityDistribution})
   @ ExESS ~/repos/exess/gh.exess.jl/src/drivers/maxwellian.jl:267
  ...
```
The main functionality is the [`trajectory`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/trajectories/trajectory.jl) function, which calculates the trajectory of a particle on its flight through an exosphere, based on a provided force model. The most general type of force model is the [`ddx_gravity`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/trajectories/trajectory.jl) function, which calculates the acceleration of a particle purely due to gravity.

The function solves the differential equation of motion provided by the force model based on the [`DifferentialEquations.jl`](https://docs.sciml.ai/DiffEqDocs/stable/) package. Thus, it returns a `DifferentialEquations.ODESolution` object, which can be used to extract the trajectory of the particle. 

```julia
julia> x0 = GlobalCartesianPosition(LUNAR_RADIUS, 0, 0)
GlobalCartesianPosition{Float64}(1.7374e6, 0.0, 0.0)


julia> v0 = GlobalCartesianVelocity(100, -100, 1000)
GlobalCartesianVelocity{Float64}(100.0, -100.0, 1000.0)


julia> traj = trajectory(x0, v0)
retcode: Terminated
Interpolation: specialized 4th order "free" interpolation
t: 8-element Vector{Float32}:
   0.0
   0.010000001
   0.11000001
   1.1100001
  11.110001
  79.629616
 196.37772
 196.37772
u: 8-element Vector{RecursiveArrayTools.ArrayPartition{Float64, Tuple{StaticArraysCore.SVector{3, Float64}, StaticArraysCore.SVector{3, Float64}}}}:
 ([100.0, -100.0, 1000.0], [1.7374001e6, 0.0, 0.0])
 ([99.9839747646594, -99.99999999538817, 999.9999999538816], [1.7374010999199448e6, -1.0000000707651424, 10.000000707651429])
 ([99.82372342257123, -99.9999994419736, 999.999994419736], [1.7374110903057319e6, -11.00000094438915, 110.00000944389153])
 ([98.22131110353962, -99.9999431846666, 999.9994318466661], [1.7375101128194965e6, -110.99999186343555, 1109.9999186343557])
 ([82.20702300270543, -99.99431451864041, 999.9431451864041], [1.7384122399043015e6, -1110.9790466663194, 11109.79046666319])
 ([-27.138490598829335, -99.70956532627608, 997.0956532627607], [1.7402955892645782e6, -7955.242008337153, 79552.42008337157])
 ([-212.85026985303745, -98.23668547656145, 982.3668547656146], [1.7262866106884684e6, -19522.34002309729, 195223.40023097297])
 ([-212.85026985303745, -98.23668547656145, 982.3668547656146], [1.7262866106884684e6, -19522.34002309729, 195223.40023097297])
```

In the example above, first, the particle's initial position `x0` and velocity `v0` are defined. Note that the custom coordinate types [`GlobalCartesianPosition`](Custom-Coordinates) and [`GlobalCartesianVelocity`](Custom-Coordinates) are used (see [[Custom-Coordinates]] for more information). If the particle's initial velocity is below the respective central body's escape velocity, the trajectory will eventually be a closed orbit that will intersect with the surface. Thus, the function has a built-in terminator that stops the computation upon reaching the surface. The example above shows in the solution object that the calculation has terminated (see the `retcode`), meaning that the solution's last entry is the particle's landing position.

Other coordinate types can also be used for `x0` and `v0`, which will automatically convert into the correct and expected type for the trajectory calculation. If no custom types are used, i.e. if the user provides both parameters as `Vector` or `Tuple`, the function assumes global cartesian coordinates for both the position and velocity.


## Accessing the Trajectory

The solution values, stored in `traj.u`, contain the current time-step's velocity in the indices `[1:3]` and position in the indices `[4:6]`. 
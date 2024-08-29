<img src='https://github.com/Smolkaa/ExESS.jl/blob/main/res/exess_logo.svg' alt="logo" align="right" width = "20%" height="20%">

**Extraterrestrial Exosphere and Surface Simulations** 
</br>
_by A. Smolka ([a.smolka@tum.de](mailto:a.smolka@tum.de))_

Scientific code library for simulating surface-bounded exosphere environments of airless 
bodies in the solar system. Note that the package is under development and subject to 
frequent changes. For questions, please contact the A. Smolka via email.

The documentation and manual can be found in the [GitHub wiki](https://github.com/Smolkaa/ExESS.jl/wiki).


## Installation & Usage

Please refer to the [official guide](https://julialang.org/downloads/platform/) to 
installing Julia on your machine. The `ExESS.jl` package can be installed using Julia's 
package-manager `Pkg`:
```julia
using Pkg
Pkg.add("https://github.com/Smolkaa/ExESS.jl.git")
using ExESS
```
If you want to use the latest development version, you can install the package as:
```julia
Pkg.add("https://github.com/Smolkaa/ExESS.jl.git#dev")
```
Note that this version may contain bugs and is not recommended for general use.

## Manuals

The following list contains all the manuals for the usage of the `ExESS.jl` package. Click on the link or the respective icon to reach the manual. For an in-depth documentation of individual functions, the user is referred to the docstrings, accessible by `julia> ? <constant/function/type/...>`.

| **Link** | **Description** |
| --- | -----------------------------------------------------------------------------| 
| <a href="https://github.com/Smolkaa/ExESS.jl/wiki/Constants"><img src='https://github.com/Smolkaa/ExESS.jl/blob/main/res/exess-constants-icon.svg' alt="logo" align="left" width="75px" height="75px"></a> | **Constants:** <br/> This manual shows lists of the implemented physical constants that are used in the code base as well as provided to the user. |
| <a href="https://github.com/Smolkaa/ExESS.jl/wiki/Custom-Vectors"><img src='https://github.com/Smolkaa/ExESS.jl/blob/main/res/exess-coords-icon.svg' alt="logo" align="left" width="75px" height="75px"></a> | **Custom Vectors:** <br/> This manual provides an overview of the custom vectors introduced in the `ExESS.jl` package. These include position and velocity vectors in cartesian and spherical reference frames, as well as how to construct and use them. |
| <a href="https://github.com/Smolkaa/ExESS.jl/wiki/Drivers"><img src='https://github.com/Smolkaa/ExESS.jl/blob/main/res/exess-drivers-icon.svg' alt="logo" align="left" width="75px" height="75px"></a> | **Drivers:** <br/> This manual contains an overview of the implemented physical and chemical drivers of the exospheres and surfaces, useful in a wide variety of simulations and models. Further links to individual mechanisms and processes, as well as their underlying mathematical constructs (like probability distributions), are provided. |
| <a href="https://github.com/Smolkaa/ExESS.jl/wiki/Trajectories"><img src='https://github.com/Smolkaa/ExESS.jl/blob/main/res/exess-trajectories-icon.svg' alt="logo" align="left" width="75px" height="75px"></a> | **Trajectories:** <br/> |
| <a href="https://github.com/Smolkaa/ExESS.jl/wiki/Grids"><img src='https://github.com/Smolkaa/ExESS.jl/blob/dev/res/exess-grids-icon.svg' alt="logo" align="left" width="75px" height="75px"></a> | **Grids:** <br/>  |
This package has several constants defined, both implemented in the functional code base and provided to the user. 

Note that the defined constants are explicitly implemented as values only, i.e. without the corresponding unit, to be as light-weight as possible. This means that the user has to know the unit of the constants. Generally, all constants are given in standard SI units, and all functions that rely on these constants expect their standard SI units. 

# Physical Constants

Values are taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).

| **Constant** | **Symbol** | **Value** | **Unit** |
| --- | --- | --- | --- |
| Avogadro constant | [`AVOGADRO_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `6.02214086e23` | (mol-1) |
| Boltzmann constant | [`BOLTZMANN_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `1.380649e-23` | (J K-1) |
| Elementary charge | [`ELEMENTARY_CHARGE`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `1.602176634e-19` | (C) |
| Gravitational constant | [`GRAVITATIONAL_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `6.67430e-11` $^*$ | (m3 kg-1 s-2) |
| Planck constant | [`PLANCK_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `6.62607015e-34` | (m2 kg s-1) |
| Stefan-Boltzmann constant | [`STEFAN_BOLTZMANN_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `5.670374419e-8` | (W m-2 K-4) |
| Universal gas constant | [`UNIVERSAL_GAS_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `8.314462618` | (J K-1 mol-1) |

$^*$ _Uncertainty:_ $0.00015 \times 10^{-11} \\ \text{m}^3 \\ \text{kg}^{-1} \\ \text{s}^{-2}$

# Atomic Masses

Values are taken from the  [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).

| **Element/Molecule** | **Symbol** | **Value** | **Unit** |
| --- | --- | --- | --- |
| Hydrogen | [`AMU_H`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `1.007975` | (u) |
| Helium | [`AMU_He`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `4.002602` | (u) |
| Oxygen | [`AMU_O`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `15.9994` | (u) |
| Neon | [`AMU_Ne`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `20.1797` | (u) |
| Argon | [`AMU_Ar`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `39.8775` | (u) |
| Molecular Hydrogen | [`AMU_H2`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `2.01595` | (u) |
| Hydroxyl | [`AMU_OH`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `17.007975` | (u) |
| Water | [`AMU_H2O`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `18.0153` | (u) |


# Planetary Constants

## Ceres

Values taken from https://nssdc.gsfc.nasa.gov/planetary/factsheet/asteroidfact.html and https://science.nasa.gov/dwarf-planets/ceres/facts/.

| **Constant** | **Symbol** | **Value** | **Unit** |
| --- | --- | --- | --- |
| Mass | [`CERES_MASS`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/ceres/constants.jl) | `9.393e20` | (kg) |
| Mean radius | [`CERES_RADIUS`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/ceres/constants.jl) | `476e3` | (m) |
| Length of day (synodic) | [`CERES_DAY`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/ceres/constants.jl) | `32666.40` | (s) |

## Moon

Values taken from https://nssdc.gsfc.nasa.gov/planetary/factsheet/moonfact.html.

| **Constant** | **Symbol** | **Value** | **Unit** |
| --- | --- | --- | --- |
| Mass | [`LUNAR_MASS`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/moon/constants.jl) | `7.346e22` | (kg) |
| Volumetric mean radius | [`LUNAR_RADIUS`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/moon/constants.jl) | `1737400e0` | (m) |
| Length of day (synodic) | [`LUNAR_DAY`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/moon/constants.jl) | `2.55144300192e6` | (s) |
| Rotational period | [`LUNAR_ROTATIONAL_PERDIOD`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/moon/constants.jl) | `2.36059488e6` | (s) |
| Orbital period | [`LUNAR_ORBITAL_PERIOD`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/moon/constants.jl) | `2.36059488e6` | (s) |
| Surface gravitational acceleration | [`LUNAR_g0`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/moon/constants.jl) | `1.6242654756205575` | (m s-2) |

## Mercury

Values taken from https://nssdc.gsfc.nasa.gov/planetary/factsheet/mercuryfact.html.

| **Constant** | **Symbol** | **Value** | **Unit** |
| --- | --- | --- | --- |
| Mass | [`MERCURY_MASS`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/mercury/constants.jl) | `3.3010e23` | (kg) |
| Volumetric mean radius | [`MERCURY_RADIUS`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/mercury/constants.jl) | `2439.7e3` | (m) |
| Length of day (synodic) | [`MERCURY_DAY`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/mercury/constants.jl) | `1.520136e7` | (s) |
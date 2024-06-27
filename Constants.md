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

$^*$ Uncertainty: $0.00015 \times 10^{-11} \\ \text{m}^3 \\ \text{kg}^{-1} \\ \text{s}^{-2}$

# Atomic Masses

Values are taken from the  [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).

| **Element/Molecule** | **Symbol** | **Value** | **Unit** | **Information** |
| --- | --- | --- | --- | --- | 
| Hydrogen | [`AMU_H`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `1.007975` | (u) | |
| Helium | [`AMU_He`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `4.002602` | (u) | |
| Oxygen | [`AMU_O`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `15.9994` | (u) | |
| Neon | [`AMU_Ne`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `20.1797` | (u) | |
| Argon | [`AMU_Ar`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `39.8775` | (u) | |
| Molecular Hydrogen | [`AMU_H2`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `2.01595` | (u) | Alias for `2 * AMU_H` |
| Hydroxyl | [`AMU_OH`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `17.007975` | (u) | Alias for `AMU_H + AMU_O` |
| Water | [`AMU_H2O`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `18.0153` | (u) | Alias for `2 * AMU_H + AMU_O` |


# Constants related to planetary objects

## Ceres

Values taken from https://nssdc.gsfc.nasa.gov/planetary/factsheet/asteroidfact.html and https://science.nasa.gov/dwarf-planets/ceres/facts/.

| **Constant** | **Symbol** | **Value** | **Unit** |
| --- | --- | --- | --- |
| Length of day $^*$ | [`CERES_DAY`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/ceres/constants.jl) | `32666.40` | (s) |
| Mass | [`CERES_MASS`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/ceres/constants.jl) | `9.393e20` | (kg) |
| Mean radius | [`CERES_RADIUS`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/ceres/constants.jl) | `476e3` | (m) |

$^*$ wrt. to the Sun, also "synodic period".

## Moon

## Mercury
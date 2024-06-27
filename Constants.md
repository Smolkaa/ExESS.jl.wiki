# Physical Constants

Value taken from the [NIST CODATA database](https://physics.nist.gov/cuu/Constants/).

| **Constant** | **Symbol** | **Value** | **Unit** | **Information** |
| --- | --- | --- | --- | --- | 
| Avogadro constant | [`AVOGADRO_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `6.02214086e23` | (mol-1) | |
| Boltzmann constant | [`BOLTZMANN_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `1.380649e-23` | (J K-1) | |
| Elementary charge | [`ELEMENTARY_CHARGE`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `1.602176634e-19` | (C) | |
| Gravitational constant | [`GRAVITATIONAL_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `6.67430e-11`$^1$ | (m3 kg-1 s-2) | Uncertainty: `0.00015e-11` (m3 kg-1 s-2) |
| Planck constant | [`PLANCK_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `6.62607015e-34` | (m2 kg s-1) | |
| Stefan-Boltzmann constant | [`STEFAN_BOLTZMANN_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `5.670374419e-8` | (W m-2 K-4) | |
| Universal gas constant | [`UNIVERSAL_GAS_CONSTANT`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `8.314462618` | (J K-1 mol-1) | |

$^1$: Uncertainty: `0.00015e-11` (m3 kg-1 s-2)


# Atomic Masses

Value taken from the  [Prohaska et al.](https://doi.org/10.1515/pac-2019-0603).

| **Constant** | **Value** | **Unit** | **Information** |
| --- | --- | --- | --- | 
| [`AMU_H`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `1.007975` | (u) | |
| [`AMU_He`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `4.002602` | (u) | |
| [`AMU_O`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `15.9994` | (u) | |
| [`AMU_Ne`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `20.1797` | (u) | |
| [`AMU_Ar`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `39.8775` | (u) | |
| [`AMU_H2`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `2.01595` | (u) | Alias for `2 * AMU_H` |
| [`AMU_OH`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `17.007975` | (u) | Alias for `AMU_H + AMU_O` |
| [`AMU_H2O`](https://github.com/Smolkaa/ExESS.jl/blob/main/src/base/constants.jl) | `18.0153` | (u) | Alias for `2 * AMU_H + AMU_O` |
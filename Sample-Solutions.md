This page lists all sample solutions, gives the governing equations they solve,
shows which unknowns you need to provide initial guesses for, and lays out all
the parameters they need to be initialized. Some solutions have "log variants"
that only allow the logs of the unknowns to be varied during the fitting
process. You can use these variants by simply using the alternative name and
replacing the unknown fields with their alternatives. For more details on how to
use these sample solutions, please consult the [Solver section of the Basic
Usage
page](https://github.com/RuralBrick/Angstrom-Method-Rewrite/wiki/Basic-Usage#solver).

## Lopez-Baeza's Solution for Short Samples

### Name

`'lopez-baeza'`

### Governing Equations

![1D heat conduction equation accounting convective heat transfer](https://latex.codecogs.com/svg.image?\inline&space;\frac{1}{\alpha}\frac{\partial&space;T}{\partial&space;t}&plus;m^2T=\frac{\partial^2&space;T}{\partial&space;x^2},m^2=\frac{hP}{kA_C})

![no heat flux at far boundary](https://latex.codecogs.com/svg.image?\inline&space;\left.\frac{\delta&space;T}{\delta&space;x}\right|_{x=l}=0)

![time-dependent sinusoidal heat flux at near boundary](https://latex.codecogs.com/svg.image?\inline&space;\left.T(x,t)\right|_{x=0}=T_0\exp(i\omega&space;t))

| Symbol | Meaning |
| ------ | ------- |
| ![t](https://latex.codecogs.com/svg.image?\inline&space;t) | time |
| ![x](https://latex.codecogs.com/svg.image?\inline&space;x) | distance from heat source |
| ![T](https://latex.codecogs.com/svg.image?\inline&space;T) | temperature |
| ![l](https://latex.codecogs.com/svg.image?\inline&space;l) | length |
| ![A_C](https://latex.codecogs.com/svg.image?\inline&space;A_C) | cross-sectional area |
| ![P](https://latex.codecogs.com/svg.image?\inline&space;P) | perimeter |
| ![omega](https://latex.codecogs.com/svg.image?\inline&space;\omega) | angular frequency |
| ![k](https://latex.codecogs.com/svg.image?\inline&space;k) | thermal conductivity |
| ![alpha](https://latex.codecogs.com/svg.image?\inline&space;\alpha) | thermal diffusivity |
| ![h](https://latex.codecogs.com/svg.image?\inline&space;h) | convective heat transfer coefficient |

### Unknowns

`thermal_diffusivity_m2__s : float`
- The rate of heat transfer inside the material sample.

`convective_heat_transfer_coefficient_W__m2_K : float`
- The rate of heat transfer between the material sample and the fluid
  surrounding it.

### Parameters

`r_meters : float`
- Effective radius of the material sample. Use geometric radius for circular
  cross sections and `ab/(a + b)` for rectangular cross sections of side lengths
  `a` and `b`.

`length_meters : float`
- Total length of the material sample along the direction of heat flow.

### Log Variant

#### Name

`'log_lopez-baeza'`

#### Unknowns

`thermal_diffusivity_log10_m2__s : float`
- The order of magnitude of the thermal diffusivity.

`convective_heat_transfer_coefficient_log10_W__m2_K : float`
- The order of magnitude of the convective heat transfer coefficient.

#### Parameters

*(Same as original)*

### Paper Referenced

Lopez-Baeza, Ernesto & Rubia, J & Goldsmid, Hiroshi. (1987). Angstrom's
thermal diffusivity method for short samples. Journal of Physics D Applied
Physics. 20. 1156. 10.1088/0022-3727/20/9/011.

## Kil's 1D Solution for Cylindrical Coordinates

### Name

`'kil'`

### Governing Equations

![1D cylindrical head conduction equation accounting convective heat transfer](https://latex.codecogs.com/svg.image?\inline&space;\frac{\partial^2&space;T}{\partial&space;r^2}&plus;\frac{1}{r}\frac{\partial&space;T}{\partial&space;r}=\frac{1}{\alpha}\frac{\partial&space;T}{\partial&space;t}&plus;m^2T,m^2=\frac{h}{k\delta})

![time-dependent sinusoidal heat flux at inner radius](https://latex.codecogs.com/svg.image?\inline&space;T(r=a,t)=T_a\cos\omega&space;t=\frac{T_a}{2}e^{i\omega&space;t}&plus;\frac{T_a}{2}e^{-i\omega&space;t})

![no heat flux at outer radius](https://latex.codecogs.com/svg.image?\inline&space;T(r=b,t)=0)

| Symbol | Meaning |
| ------ | ------- |
| ![t](https://latex.codecogs.com/svg.image?\inline&space;t) | time |
| ![r](https://latex.codecogs.com/svg.image?\inline&space;r) | distance from heat source |
| ![T](https://latex.codecogs.com/svg.image?\inline&space;T) | temperature |
| ![a](https://latex.codecogs.com/svg.image?\inline&space;a) | inner radius |
| ![b](https://latex.codecogs.com/svg.image?\inline&space;a) | outer radius |
| ![delta](https://latex.codecogs.com/svg.image?\inline&space;\delta) | sample thickness |
| ![omega](https://latex.codecogs.com/svg.image?\inline&space;\omega) | angular frequency |
| ![k](https://latex.codecogs.com/svg.image?\inline&space;k) | thermal conductivity |
| ![alpha](https://latex.codecogs.com/svg.image?\inline&space;\alpha) | thermal diffusivity |
| ![h](https://latex.codecogs.com/svg.image?\inline&space;h) | convective heat transfer coefficient |

### Unknowns

`thermal_diffusivity_m2__s : float`
- The rate of heat transfer inside the material sample.

`convective_heat_transfer_coefficient_W__m2_K : float`
- The rate of heat transfer between the material sample and the fluid
  surrounding it.

### Parameters

`sample_thickness_meters : float`
- Thickness of the material sample.

`heating_source_radius_meters : float`
- Minimum radius of steady sinusoidal temperature oscillations.

`outer_boundary_radius_meters : float`
- Outer radius at which semi-infinite assumption holds.

### Log Variant

#### Name

`'log_kil'`

#### Unknowns

`thermal_diffusivity_log10_m2__s : float`
- The order of magnitude of the thermal diffusivity.

`convective_heat_transfer_coefficient_log10_W__m2_K : float`
- The order of magnitude of the convective heat transfer coefficient.

#### Parameters

*(Same as original)*

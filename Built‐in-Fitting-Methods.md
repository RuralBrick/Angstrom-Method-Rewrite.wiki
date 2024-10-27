This page lists all built-in fitting methods, briefly describes how each one
works, and shows the parameters that can be used for each. For more details on
how to use these built-ins, please consult the [Fitter section of the Basic
Usage
page](https://github.com/RuralBrick/Angstrom-Method-Rewrite/wiki/Basic-Usage#fitter).

## Nelder-Mead

### Name

`'nelder-mead'`

### Description

Calculates squared error between the signal properties you specify and then
minimizes it using SciPy's
[`minimize`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize.html)
function set to the [Nelder-Mead
method](https://docs.scipy.org/doc/scipy/reference/optimize.minimize-neldermead.html#optimize-minimize-neldermead).

### Parameters

`properties_to_use : UsedProperties | str, default=UsedProperties.AMPLITUDE_RATIOS_AND_PHASE_DIFFERENCES`
- The signal property or properties you want to use. All options can be found in
  the [`UsedProperties`
  documentation](https://ruralbrick.github.io/Angstrom-Method-Rewrite/pyangstrom/fitting_methods/nelder_mead.html#pyangstrom.fitting_methods.nelder_mead.UsedProperties).
  You can set this parameter to a `UsedProperties` enum member or its equivalent
  string value.

#### Other Parameters

This method also supports all parameters that `minimize` uses. You can find them
[here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize.html)
in the SciPy documentation. You can also find the Nelder-Mead-specific
parameters
[here](https://docs.scipy.org/doc/scipy/reference/optimize.minimize-neldermead.html#optimize-minimize-neldermead).

## Least Squares Regression

### Names

- `'least_squares_regression'`
- `'lsr'`

### Description

Applies a fitting function to the signal properties:

![](https://latex.codecogs.com/svg.image?f(d)=\sqrt{\ln\frac{1}{\Delta&space;A(d)}\Delta\phi(d)})

| Symbol | Meaning |
| ------ | ------- |
| ![d](https://latex.codecogs.com/svg.image?\inline&space;d) | distance from heat source |
| ![delta A(d)](https://latex.codecogs.com/svg.image?\Delta&space;A(d)) | amplitude ratio at `d` |
| ![delta phi(d)](https://latex.codecogs.com/svg.image?\Delta\phi(d)) | phase difference at `d` |

Then performs a least squares regression using SciPy's
[`least_squares`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.least_squares.html)
function.

### Parameters

The parameters this method supports are the same as the `least_squares`
parameters. You can find them
[here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.least_squares.html)
in the SciPy documentation.

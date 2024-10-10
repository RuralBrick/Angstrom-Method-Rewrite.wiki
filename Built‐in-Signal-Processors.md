This page lists all built-in signal processing methods, briefly describes how
each one works, and shows the parameters that can be used for each. For more
details on how to use these built-ins, please consult the [Signal Processor
section of the Basic Usage
page](https://github.com/RuralBrick/Angstrom-Method-Rewrite/wiki/Basic-Usage#signal-processor).

## Sine Wave Fitting

### Names

- `'sine'`
- `'sin'`

### Description

Computes amplitudes and phases by fitting sine waves to the temperature data
using non-linear least-squares minimization.

### Parameters

`initial_amplitude : float, default=1.0`
- The starting peak amplitude in Celsius.

`initial_phase : float, default=0.1`
- The starting phase shift in radians.

`initial_bias : float, default=298.0`
- The starting temperature offset in Kelvin.

## Fast Fourier Transform Processing

### Name

`'fft'`

### Description

Retrieves amplitudes and phases from the frequency closest to the oscillating
heat source's.

### Parameters

`tol : int, default=2`
- The tolerance in which to search for the frequency closest to the heat
  source's.

## Maxima-minima Analysis

### Name

`'max_min'`

### Description

Uses the time and temperature at each extrema to approximate amplitudes and
phases.

To start getting results, all you need to know is PyAngstrom's
[`analyze_recording`](https://ruralbrick.github.io/Angstrom-Method-Rewrite/pyangstrom/pipeline.html#analyze_recording)!
You can import it like so
```py3
from pyangstrom import analyze_recording
```

To use `analyze_recording`, you only need two pieces of data -- a thermal video
of your sample material and a configuration file specifying how to analyze the
video. (Currently, this library can only read the CSV exports of FLIR thermal
cameras. If you need support for a different format of thermal video, please
[[submit an issue|Contact#submitting-an-issue]] with the title "Thermal Video
Request: [the format of your thermal video]" and add more details in the
description. We apologize for the inconvenience of this requesting system, as we
do not have the resources to revamp it yet.)

The thermal video and configuration file are respectively passed into
`analyze_recording` as a path `recording_path` and as either a dict or another
path `config`.

For example, if you had a directory `Rec-000001` with CSV temperature files in
it:
```
C:\Users\Name\Documents\Rec-000001\
    Rec-000001_1.csv
    Rec-000001_2.csv
    Rec-000001_3.csv
    ...
```
you would pass in `r"C:\Users\Name\Documents\Rec-000001\"` for `recording_path`.
(Confused about the "r" before the quotes? Read this:
[https://realpython.com/python-raw-strings/](https://realpython.com/python-raw-strings/).)

Next, you pass in a specifically formatted dict (we will go over the exact
format below) or the path to a JSON file with the same information into
`config`. For example, if you had a configuration file `Rec-000001_config.json`
located in folder `C:\Users\Name\Documents`, you would pass
`r"C:\Users\Name\Documents\Rec-000001_config.json"` in for `config`.

In summary, to use `analyze_recording`, you need to call it with something like
this:
```py3
analyze_recording(
    "C:\\Users\\Name\\Documents\\Rec-000001",
    "C:\\Users\\Name\\Documents\\Rec-000001_config.json",
)
```
(Raw string not used here because not all markdown renderers recognize it.)

## `config`'s Format

```json
{
    "experimental_setup": {
        "heating_frequency_hertz": 0.1,
        "meters_per_pixel": 2.5e-05,
        "material_properties": {
            "specific_heat_capacity_J__kg_K": 385.0,
            "density_kg__m3": 8960.0
        }
    },
    "region_information": {
        "geometry": {
            "min_x_pixels": 348,
            "max_x_pixels": 521,
            "min_y_pixels": 103,
            "max_y_pixels": 311,
            "heat_source_x_pixels": 558
        },
        "structure": {
            "average_out_span": true,
            "num_deinterleaving_groups": 5
        }
    },
    "signal_processor": {
        "name": "fft",
        "apply_filter": false
    },
    "solver": {
        "name": "log_lopez-baeza",
        "guesses": {
            "thermal_diffusivity_log10_m2__s": -5,
            "heat_transfer_coefficient_log10_W__m2_K": -2
        },
        "parameters": {
            "r_meters": 0.00137,
            "length_meters": 0.0408
        }
    },
    "fitter": {
        "name": "nelder-mead",
        "parameters": {
            "properties_to_use": "phase-amplitude"
        }
    }
}
```


```py3
analyze_recording(
    'C:\\Users\\Name\\Documents\\Rec-000002',
    {
        'experimental_setup': {
            'heating_frequency_hertz': 0.1,
            'meters_per_pixel': 2.5e-05,
            'material_properties': {
                'specific_heat_capacity_J__kg_K': 385.0,
                'density_kg__m3': 8960.0,
            },
        },
        'region_information': [
            {
                'geometries': [
                    {
                        'center': {
                            'x_pixels': 358.0,
                            'y_pixels': 217.0,
                        },
                        'min_r_pixels': 55.0,
                        'max_r_pixels': 105.0,
                        'num_r': 50,
                        'min_theta_degrees': 0.0,
                        'max_theta_degrees': 45.0,
                        'num_theta': 180,
                    },
                    {
                        'center': {
                            'x_pixels': 358.0,
                            'y_pixels': 217.0,
                        },
                        'min_r_pixels': 55.0,
                        'max_r_pixels': 105.0,
                        'num_r': 50,
                        'min_theta_degrees': 45.0,
                        'max_theta_degrees': 90.0,
                        'num_theta': 180,
                    },
                    ...
                ],
                'structure': {
                    'average_out_span': True,
                    'num_deinterleaving_groups': 5,
                },
                'average_over_regions': True,
            },
        ],
        'signal_processor': {
            'name': 'fft',
            'apply_filter': False,
        },
        'solver': {
            'name': 'log_kil',
            'guesses': {
                'thermal_diffusivity_log10_m2__s': -5,
                'convective_heat_transfer_coefficient_log10_W__m2_K': 1,
            },
            'parameters': {
                'sample_thickness_meters': 0.00158,
                'heating_source_radius_meters': 0.0013,
                'outer_boundary_radius_meters': 0.048,
            },
        },
        'fitter': {
            'name': 'nelder-mead',
            'parameters': {
                'properties_to_use': 'phase-amplitude',
            },
        },
    },
)
```



<!-- TODO
* Directory structure (?)
    * E.g.
* Config variations
* Maybe explain each section
    * e.g.
    * Explain stopping/break points
* Maybe describe sample solutions
* Explain caching/pipeline options
    * Also explain what Parameters and Other Parameters mean
 -->

*W.I.P.: Documentation to be continued...*

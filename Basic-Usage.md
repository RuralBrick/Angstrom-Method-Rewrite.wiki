To start getting results, all you need to know is PyAngstrom's
[`analyze_recording`](https://ruralbrick.github.io/Angstrom-Method-Rewrite/pyangstrom/pipeline.html#analyze_recording)!
You can import it like so
```python3
from pyangstrom import analyze_recording
```

To use `analyze_recording`, you only need two pieces of data -- a thermal video
of your sample material and a configuration file specifying how to analyze the
video. (Currently, this library can only read the CSV exports of FLIR thermal
cameras. If you need support for a different format of thermal video, please
[[submit an issue|Contact#submitting-an-issue]] with the title “Thermal Video
Request: [the format of your thermal video]” and add more details in the
description. We apologize for the inconvenience of this requesting system, as we
do not have the resources to revamp it yet.)

<!-- FIXME: pass a path to... -->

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
https://realpython.com/python-raw-strings/)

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

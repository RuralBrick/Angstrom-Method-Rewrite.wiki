# One Function to Rule Them All

In this repository, Yuan's user interface has been overhauled and revised to be
as simple as possible while maintaining key familiar elements. Firstly, all of
Yuan's original functionality has been consolidated into one function,
[`hu_batch_process`](https://ruralbrick.github.io/Angstrom-Method-Rewrite/pyangstrom/wrappers/pipeline.html#pyangstrom.wrappers.pipeline.hu_batch_process),
which can be imported like so
```py3
from pyangstrom import hu_batch_process
```
There is no more need to copy and modify specific lines of code to fit the
experiment you are running; `hu_batch_process` can be reconfigured as much as is
needed.

`hu_batch_process` has three parameters of note: `df_exp_condition_filename`,
`code_directory`, and `data_directory`. All three are designed to reflect Yuan's
original use of these parameters as closely as possible. Since Yuan used several
different names for parameters used in the same way, all of their aliases are
listed in [`hu_batch_process`'s source code
documentation](https://ruralbrick.github.io/Angstrom-Method-Rewrite/pyangstrom/wrappers/pipeline.html#pyangstrom.wrappers.pipeline.hu_batch_process)
for if you cannot find these exact parameters in your old code.

`df_exp_condition_filename` is a string of the name of the CSV file specifying
your experimental conditions. For example, if you have a CSV file named
`Rec-000001_exp_condition.csv` that lists your `rec_name`, `f_heating`, and
`gap_pixels`, among other conditions, then `df_exp_condition_filename` would be
`"Rec-000001_exp_condition.csv"`.

`code_directory` is a path to the parent directory containing your `batch
process information` folder. This folder may also contain other folders, such as
`temperature cache dump` or `mcmc_results_dump`, but they will not be used by
`hu_batch_process`.

`data_directory` is a path to the parent directory containing your FLIR camera
exports. This parameter can be left out if your exports are already in a folder
in your `code_directory` named `temperature data`.

For example, if you have a directory `C:\Users\Name\Documents\Angstrom Data`
with a recording `Rec-000001` exported into it and another directory
`C:\Users\Name\Documents\Angstrom Stuff` that contains the rest of your old
data, like so:
```
C:\Users\Name\Documents\Angstrom Stuff\batch process information\
    Rec-000001_exp_condition.csv
C:\Users\Name\Documents\Angstrom Data\Rec-000001\
    Rec-000001_1.csv
    Rec-000001_2.csv
    Rec-000001_3.csv
    ...
```
You can call `hu_batch_process` like so:
```py3
hu_batch_process(
    "Rec-000001_exp_condition.csv",
    "C:\\Users\\Name\\Documents\\Angstrom Stuff",
    "C:\\Users\\Name\\Documents\\Angstrom Data",
)
```
(We need to use pairs of backslashes "`\\`" to prevent the letters after each
backslash from being interpreted unexpectedly. You can read more about it here:
[https://docs.python.org/3/reference/lexical_analysis.html#escape-sequences](https://docs.python.org/3/reference/lexical_analysis.html#escape-sequences).)

If, instead, all of your exports are properly placed inside your
`code_directory` like so:
```
C:\Users\Name\Documents\Angstrom Stuff\
    batch process information\
        Rec-000001_exp_condition.csv
    temperature data\
        Rec-000001\
            Rec-000001_1.csv
            Rec-000001_2.csv
            Rec-000001_3.csv
            ...
```
You can call `hu_batch_process` using just this:
```py3
hu_batch_process(
    "Rec-000001_exp_condition.csv",
    "C:\\Users\\Name\\Documents\\Angstrom Stuff",
)
```

`hu_batch_process` uses the function
[`analyze_recording`](https://ruralbrick.github.io/Angstrom-Method-Rewrite/pyangstrom/pipeline.html#pyangstrom.pipeline.analyze_recording)
under the hood to do the actual thermal analysis processing, so it will return
the same values that `analyze_recording` returns but grouped by recording name in a
`dict`. An example of how to interpret `analyze_recording`'s return values can
be found [[here|Basic Usage#a-full-example-in-python]].

## Optional Arguments

`hu_batch_process` can be run as is using only the parameters described above,
but it also ports over `analyze_recording`'s "convenience parameters."
Instructions and examples on how to use them can be found under the [Optional
Arguments header of the Basic Usage
page](https://github.com/RuralBrick/Angstrom-Method-Rewrite/wiki/Basic-Usage#optional-arguments).
`hu_batch_process` does add one extra optional parameter...

### Config Directory Path

Since `hu_batch_process` ultimately uses `analyze_recording` to do the actual
thermal analysis processing, it can optionally convert your old CSV
configuration files into the JSON configuration files that `analyze_recording`
actually uses. If you put in a path for `config_directory_path`,
`hu_batch_process` will save the equivalent JSON configuration file to that
directory in addition to doing its normal data processing. After doing a run
using this option, you can switch over to using `analyze_recording` with the
freshly generated JSON file.

## Postscript

As the `Config Directory Path` section may lead you to believe, this library was
also written to make it as easy as possible to completely transfer over from
using Yuan's old code. Continue reading more about how to use PyAngstrom's "new
and improved" interface in the [[Basic Usage]] guide, which is designed to
consolidate and deduplicate as much configuration information as possible, as
well as allow for a more flexible directory structure.

Also truth be told, not all of Yuan's old functionality has actually been
reimplemented yet as of writing this, so you may see some warnings about how
some experimental conditions are not recognized (since whatever feature that
would use them does not exist yet). Feel free to ignore these warnings, since
workarounds have been added to make sure all old configuration files at least
run to completion (as in `hu_batch_process` is able to return a thermal
diffusivity value), but it may not follow all of Yuan's original methods.
Alternatively, you can extend PyAngstrom following the [[Advanced Usage]] guide,
perhaps even helping to update this repository :).

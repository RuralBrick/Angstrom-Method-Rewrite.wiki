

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
original use of these parameters as closely as possible.

<!-- TODO
* Refer to FLIR export
* Config CSV
* Assumed directory structure
    * Sidebar
* Code/data_directory
* Explain pipeline options
    * Link back to Basic Usage after explaining write config
* Maybe warn that some features not fully reimplemented yet
 -->

[[Basic Usage]]

*W.I.P.: Documentation to be continued...*

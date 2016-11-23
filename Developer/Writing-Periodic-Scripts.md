Periodic-Scripts are useful for running tasks that need to occur on
a repeated basis.  Possible uses include collecting data from external sources,
running reports, or performing maintenance tasks.  Check out the [[Periodic Scripts]]
page for more detail on their uses and configuration in BMON.  The intent of
this page is to provide some guidance to Developers wishing to write a Periodic
Script that can be run by BMON.

A Periodic Script resides in a Python file located in the 
`bmon/bmsapp/periodic_scripts/` directory.  The name of the Python file,
excluding the ".py" extension is the File Name that is entered in the
Periodic Script configuration inputs.  The Python file must have a
`run()` function, and that function is called at the periodic interval
specified when the BMON System Administrator configures the script.
The signature of the `run()` function must allow for arbitrary keyword
arguments; i.e. it must have a `**kwargs` parameter:

```python
def run(**kwargs):
    # Script code goes here
```

The `run()` function can also include specific keyword parameters with
default values, such as:

```python
def run(account_num='', units='metric', **kwargs):
    # Script code goes here
```

When the `run()` function is called, it is passed a number of keyword
arguments, and the arguments are generated from these sources:

1) The `Script Parameters in YAML form` input from the Periodic Script
configuration inputs.  As an example, if the Script Parameters input is:

```yaml
account_num: 1845236
include_occupancy: True
```

the `run()` function will be called with these arguments:

```python
run(account_num=1845236, include_occupancy=True)
```

2) The Results returned from the prior run of the Script.  As discussed 
in more detail below, the Periodic Script returns a Python dictionary.
Each one of the key/value pairs in that dictionary are converted to
keyword arguments and passed to the next run of the script.  Continuing
the example above, if the Script returned the following Python dictionary:

```python
{'last_record': 2389, 'last_run_ts': 143234423}
```

the next call to the `run()` function of the Periodic Script would 
look like this:

```python
run(account_num=1845236, include_occupancy=True, last_record=2389, last_run_ts=143234423)
```

This shows the arguments generated from the two sources mentioned so far.


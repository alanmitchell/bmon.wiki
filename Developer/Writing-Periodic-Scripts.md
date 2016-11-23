Periodic-Scripts are useful for running tasks that need to occur on
a repeated basis.  Possible uses include collecting data from external sources,
running reports, or performing maintenance tasks.  Check out the [[Periodic Scripts]]
page for more detail on their uses and configuration in BMON.  The intent of
this page is to provide some guidance to Developers wishing to write a custom 
Periodic Script that can be run by BMON.

### Basic Requirements of a Custom Periodic Script

There are a few requirements for a custom Periodic Script:

- The script must reside in a Python file  located in the 
`bmon/bmsapp/periodic_scripts/` directory.
- That Python file must have a `run()` function that, at a minimum,
accepts arbitrary keyword arguments; i.e. it must have a `**kwargs`
parameter.
- The return value from the `run()` function must be a Python dictionary,
although it can be an empty dictionary if there is no need for a return value.

More details on these requirements are presented below.

### Arguments Passed to the `run()` Function

The Periodic Script resides in a Python file located in the 
`bmon/bmsapp/periodic_scripts/` directory.  The name of the Python file,
excluding the ".py" extension is the File Name that is entered in the
Periodic Script configuration inputs.  The `run()` function in that file
is called at the periodic interval specified when the BMON System 
Administrator configures the script.
Here is the minimum signature of the `run()` function, which must allow 
for arbitrary keyword:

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

the next call to the `run()` function of the Periodic Script will 
look like this:

```python
run(account_num=1845236, include_occupancy=True, last_record=2389, last_run_ts=143234423)
```

This example shows the arguments combined from the two sources mentioned so far.

3) There is special treatment of return values that are in the `hidden`
key of the return dictionary.  The purpose of the `hidden` key is 
discussed in more detail below, but the return values in that key are
processed differently than other keys.  The `hidden` key should contain
another dictionary of key/value pairs, and those key/value pairs are 
extracted from the `hidden` value and passed to the `run()` function as
separate arguments.  Continuing the above example, if `run()` returns the
following dictionary:

```python
{'last_record': 2389, 'last_run_ts': 143234423, 'hidden': {'auth_key': 'x4ab72i'}}
```

the next call to the `run()` function of the Periodic Srcript will look
like this:

```python
run(account_num=1845236, 
    include_occupancy=True, 
    last_record=2389, 
    last_run_ts=143234423,
    auth_key='x4ab72i')
```




Currently, tests are written as individual test scripts for each of the three main scripts in the `umi` package. Simple execute the test script from the `test` directory to run that test suite.

For example, to run the test for the `demultiplex.py` package, simply run

```
python test_demultiplex.py
```

To run all tests, just run
```
nosetests --verbosity=3 -s
```
from inside the `test` directory. This ensures that all logging is spit out and you get `STDOUT` printed so that we can see errors if they occur.
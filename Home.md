Welcome to the FALCON-examples wiki!

## Usage
```sh
# First, activate your virtualenv.
. $YOUR_VENV/bin/activate
cd FALCON-examples
make run-synth0
make run-ecoli
```
Note: Not all test-data are available publicly.

Note: By default, FALCON runs in SGE mode, one can switch to local mode by setting `job_type = local` in config file, which is suitable for single multi-core machine.

## Explanation
We assume you have already set up a Python **[virtualenv][]**.

**[FALCON-examples][]** contains a variety of test-cases, some of which are available publicly. It uses **[git-sym][]** to retrieve (and cache) test-data, in order to keep the repository size small. You can use **[FALCON-examples][]** as a template for your own testing.

The simple [makefile][] (using [gnu-make][]) matches patterns ([`run-%:`](http://www.gnu.org/software/make/manual/make.html#Pattern-Rules)) to setup and run the tests. Each test-case is under the `run` directory and follows a similar structure.

**[FALCON-integrate][]** runs a test-case in **[FALCON-examples][]** as part of our *continuous integration* suite.

[makefile]:
  https://github.com/pb-cdunn/FALCON-examples/blob/master/makefile
  "GNU makefile"
[gnu-make]:
  http://www.gnu.org/software/make/manual/make.html
[virtualenv]:
  http://docs.python-guide.org/en/latest/dev/virtualenvs/
[FALCON-integrate]:
  https://github.com/PacificBiosciences/FALCON-integrate
[FALCON-examples]:
  https://github.com/pb-cdunn/FALCON-examples
[FALCON-make]:
  https://github.com/pb-cdunn/FALCON-make
[git-sym]:
  https://github.com/cdunn2001/git-sym
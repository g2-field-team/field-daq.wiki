**In progress**

## Front-Ends
- Add hardware interfaces to hardware-lib
- Add data structures to field-core
- Create a feature branch for the front-end in field-daq (`git checkout -b <frontend-name>`)
- Add dependencies to install scripts
- Create a front-end source file in online/frontends/src/<frontend-name>.cxx (use the [example](https://github.com/g2-field-team/field-daq/blob/full-example/common/examples/common/src/frontends/src/simple_frontend.cxx) as a starting point)
- Create a file for odb-initilization in common/odb.d if necessary
- Add the front-end to the list in common/.expt-env, so that it works with various start/stop scripts
- After testing, merge back with develop branch

## Analyzers
- Add utility/analysis functions to analysis-lib
- Create a feature branch for the analyzer in field-daq
- Add to the common/.expt-env if it should always
- Merge changes back into field-daq:develop

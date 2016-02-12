The basic usage documentation is in http://www.ginac.de/tutorial/#Series-expansion. The following summarizes the machinery behind `ex.series()`. Except for the `series` member functions of `function`s, the relevant helper functions are all collected in [`pseries.cpp`](https://github.com/pynac/pynac/blob/master/ginac/pseries.cpp).

In Sage, `Expression::series()` in `symbolic/expression.pyx` is the starting point for series expansion which, after expansion, directly calls Pynac's `ex::series()` (`symbolic/series.pyx` contains member functions of the `SymbolicSeries` subclass of `Expression`). `ex::series()`, after ensuring the `relation` argument, dispatches to the respective `basic`'s `series()` member:

 * the `add`, `mul`, `power`, `symbol`, `integral` members perform operations on `epvector` and call the `pseries` constructor with it and with the `relation` from above. The constructor just sets the variables.
 * `pseries` handles calls on itself
 * not all functions have associated series functions. They check for poles and sometimes create their own `pseries`. Where differentiation suffice, they throw a `do_taylor()` exception which is caught in `function.cpp` and immediately delegated to `basic::series()` in `pseries.cpp`. This is the default if no `series()` member of the function exists.

The basic usage documentation is in http://www.ginac.de/tutorial/#Series-expansion. The following summarizes the machinery behind `ex.series()`. Except for the `series` member functions of `function`s, the relevant helper functions are all collected in [`pseries.cpp`](https://github.com/pynac/pynac/blob/master/ginac/pseries.cpp).

In Sage, `Expression::series()` in `symbolic/expression.pyx` is the starting point for series expansion which, after doing expansion of `mul`s, directly calls Pynac's `ex::series()` (`symbolic/series.pyx` contains member functions of the `SymbolicSeries` subclass of `Expression`). `ex::series()`, after ensuring the `relation` argument, dispatches to the respective `basic`'s `series()` member:

 * the `add`, `mul`, `power`, `symbol`, `integral` members perform operations on `epvector` and call the `pseries` constructor with it and with the `relation` from above. The constructor just sets the variables.
 * `pseries` handles calls on itself, i.e. the series operation on series objects
 * `fderivative` just calls `basic::series`, i.e. expansion by differentiation
 * not all basic and special functions have associated series functions. They check for poles and sometimes create their own `pseries`. Where differentiation suffices, they throw a `do_taylor()` exception which is caught in `function.cpp` and immediately delegated to `basic::series()` in `pseries.cpp`. This is the default if no `series()` member of the function exists.
   * `tan_series` calls `sin(ex)/cos(ex)` for poles
   * `cot_series` calls `cos(ex)/sin(ex)` for poles
   * `atan_series`, `atanh_series` handle poles, and branch cuts if `series_options::suppress_branchcut` is set
   * `acot_series` just applies the formula `_ex1_2*Pi - atan_series`
   * `log_series` handles poles, branch points, and branch cuts
   * `tanh_series` uses `sinh(x)/cosh(x)` on poles
   * `zeta1_series` handles the pole
   * `gamma`, `tgamma`, `beta`, `psi1`, `psi2` handle their poles
   * `step`, `csgn`, `eta` always create their own `pseries` without `do_taylor`
   * `li2_series` handles poles, branch points, and branch cuts
   * `Order_series` just wraps the object in a `pseries`
  Everything else, as said above, works through differentiation.
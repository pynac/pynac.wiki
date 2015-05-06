Two kind of objects can represent mathematical constants in Pynac: `class constant : public basic` and `PyObjects` with Python type `sage.symbolic.constants.Constant`.

At the moment there are three Pynac `constant`s: `Pi`, `Catalan`, `Euler` (while `Ginac::I` is a `numeric`). All three are initialized having the `ConstantEvalf` function for evaluation, which is in `numeric.cpp`:
```
  /** Floating point evaluation of Sage's constants. */
  ex ConstantEvalf(unsigned serial, PyObject* parent)
  { 
    PyObject* x = py_funcs.py_eval_constant(serial, parent);
    if (!x) py_error("error getting digits of constant");
    return x;
  }
```
So Pynac constants are just a wrapper around Sage functionality, which themselves are a wrapper around the respective low-level computation.

Until #39 there was practically no logic in GiNaC having to deal with `constant` as a special case, they were just fancy numerics.
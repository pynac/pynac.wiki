Two kind of objects can represent mathematical constants in Pynac: `class constant : public basic` and `PyObjects` with Python type `sage.symbolic.constants.Constant`.

At the moment there are three`constant`s directly defined in Pynac: `Pi`, `Catalan`, `Euler` (while `Ginac::I` is a `numeric`), so they can be created within Pynac, but still hook onto Sage's global constants. All constants are initialized having the `ConstantEvalf` function for evaluation, which is in `numeric.cpp`:
```
  /** Floating point evaluation of Sage's constants. */
  ex ConstantEvalf(unsigned serial, PyObject* parent)
  { 
    PyObject* x = py_funcs.py_eval_constant(serial, parent);
    if (!x) py_error("error getting digits of constant");
    return x;
  }
```
In `symbolic/pynac.pyx` we have:
```
cdef public object py_eval_constant(unsigned serial, object kwds) except +:
    from sage.symbolic.constants import constants_table
    constant = constants_table[serial]
    return kwds['parent'](constant)
```
So Pynac constants are just a wrapper around Sage functionality, which themselves are a wrapper around the respective low-level computation in mpfr.
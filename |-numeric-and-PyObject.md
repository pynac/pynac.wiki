The polymorphic behaviour of `numeric` (in e.g. versions up to 0.3.7) is quite limited. Although the enum constants `MPZ`, `MPQ` etc. are defined, and most methods have a case switch containing `DOUBLE`, `LONG`, and `PYOBJECT`, in reality what's used is `PYOBJECT`. The `numeric` constructors are setting `value` to the argument and call the respective `Number_T` constructor. These in turn construct from:

* `void`: set `t=PYOBJECT`, `v=PyInt_FromLong(0)`
* `const int&`: set `t=PYOBJECT`, `v=PyInt_FromLong(arg)`
* `const long int&`: set `t=PYOBJECT`, `v=PyInt_FromLong(arg)`
* `const unsigned int&`: set `t=PYOBJECT`, `v=Integer(arg)`
* `const unsigned long&`: set `t=PYOBJECT`, `v=Integer(arg)`
* `const double&`: set `t=PYOBJECT`, `v=PyFloat_FromDouble(arg)`
* `const Number_T&`: identity
* `const char*`: set `t=DOUBLE`, `sscanf(arg, "%lf", &v._double);` ("`// We should never use this.`", indeed never used and consequently removed in 0.3.8)
* `PyObject*`: set `t=PYOBJECT`, `v=arg`
* and a deserialization ctor

where `numeric::Integer()`, `Rational`, `coerce` and the Py* functions all return `PyObject*`.

### `PyObject` management

No smart pointers are used to hold PyObjects. With `PY_INCREF` and `PY_DECREF` Python's garbage collector is controlled. `PY_DECREF` is missing

* with statics, e.g. `pyfunc_Float`, `pyfunc_Integer`
* with globals, e.g. `ZERO`, `ONE`, `TWO`, `I`

An interesting case are the non-temporary numerics in `numeric.cpp`.

### `I`
The `I` numeric is accessible Pynac-widely. It gets initialized on startup in `ginac_pyinit_I()` which is called from `sage/symbolic/pynac.pyx:init_pynac_I()` with the temporary `pynac_I` as argument. The then set `GiNaC::I` is subsequently referenced as `g_I` as argument to a call to `new_Expression_from_GEx`. The so created expression is then referenced by the Python global `I`.
```
tmp K.gen() ---> tmp pynac_I ---> global GiNaC::I (INCREF)
global GiNaC::I (INCREF) <--- "GEx g_I" decl. <--- global sage.I
```
The relevant part of the `symbolic/ginac.pxd` declaration file:
```
    GEx g_I "I"

    # Destructor and constructor
    void GEx_destruct "Destruct<ex>"(GEx *mem) except +
    GEx* GEx_construct_symbol "Construct_p<ex, symbol>" \
            (void *mem, GSymbol m) except +
    GEx* GEx_construct_ex "Construct_p<ex, ex>" (void *mem, GEx m) except +
```
The destruction of the `numeric` part of `GiNaC::I` on Pynac shutdown signals to the Python GC. However, what happens when `Sage.I` gets destroyed? 
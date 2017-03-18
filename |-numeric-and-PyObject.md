(this not up-to-date as we have MPZ and MPQ types now)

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
(may be outdated since Sage took over creation of `I`)

The `I` numeric is accessible Pynac-widely.
```
void ginac_pyinit_I(PyObject* z) {
        initialized = true;
        Py_INCREF(z);
        Py_INCREF(z);
        GiNaC::I = z; // I is a global constant defined below.
}

namespace GiNaC {

numeric I;
...
```
It gets initialized on startup in `ginac_pyinit_I()` which is called from `sage/symbolic/pynac.pyx:init_pynac_I()` with the global `pynac_I` as argument which itself is set from the real thing. Question: what is `pynac_I` used for later? Answer: Nothing outside `pynac.pyx` so it was probably an attempt to proactively provide a Cython handle to it without symbolic baggage.
```
cdef Element pynac_I
I = None

def init_pynac_I():
    global pynac_I, I
    from sage.rings.number_field.number_field import QuadraticField
    K = QuadraticField(-1, 'I', embedding=CC.gen(), latex_name='i')
    pynac_I = K.gen()
    ginac_pyinit_I(pynac_I)
    I = new_Expression_from_GEx(ring.SR, g_I)
```
The then set `GiNaC::I` is subsequently referenced via its `g_I` alias as argument to a call to `new_Expression_from_GEx`. The so created expression is then referenced by the Python global `I`.
Question: `numeric` is not a subclass of `ex`. So why and how can `g_I` stand as an `ex`? A: Through the ctor `ex::ex(const basic &)` which creates a `numeric::duplicate()`.

So the onion shells grow like this:
```
tmp K.gen() ---> global pynac_I ---> global GiNaC::I (INCREF)
global GiNaC::I ---> alias ex g_I ---> global sage.I
```

However, what happens when `Sage.I` gets destroyed? The relevant part of the `symbolic/ginac.pxd` declaration file:
```
    GEx g_I "I"

    # Destructor and constructor
    void GEx_destruct "Destruct<ex>"(GEx *mem) except +
    GEx* GEx_construct_symbol "Construct_p<ex, symbol>" \
            (void *mem, GSymbol m) except +
    GEx* GEx_construct_ex "Construct_p<ex, ex>" (void *mem, GEx m) except +
```
Note that `GEx_construct_ex` and `GEx_destruct` map (via `sage/ext/ccobject.h`) to `ex::ex(const ex&)` and `ex::~ex()` respectively, so the `GEx` part of `sage.Expression` properly relies on GiNaC's ctors and dtors. Now the creation and destruction of `Expression`s looks like this:
```
(class Expression:)
    def __init__(self, SR, x=0):
        self._parent = SR
        cdef Expression exp = self.coerce_in(x)
        GEx_construct_ex(&self._gobj, exp._gobj)

    def __dealloc__(self):
        GEx_destruct(&self._gobj)
    
cdef Expression new_Expression_from_pyobject(parent, x):
     cdef GEx exp
     GEx_construct_pyobject(exp, x)
     return new_Expression_from_GEx(parent, exp)
```

The destruction of the `numeric` part of `GiNaC::I` on Pynac shutdown finally signals to the Python GC to mop up the `PyObject`. 

### "forced" creation of PYOBJECT numerics

In `numeric::numeric(PyObject* o, bool force_py)` the `force_py` parameter enables creation of `PYOBJECT` numerics of type `Integer` and `Rational`. Usually the function gets called by `ex::construct_from_pyobject(PyObject*)` but `force_py` is only set when called from `numeric::power` for powers of rationals and from `numeric::coerce`, both for temporary operation arguments.

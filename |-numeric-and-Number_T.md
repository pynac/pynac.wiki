(This page describes the situation before 83b4248 but still contains some valid information)

The class `Number_T` was introduced in the fork from GiNaC. It allows initializing `number` with any object, notably (and the only used at the moment) `PyObject`s. There exists code for C `LONG` and `DOUBLE` but it is planned to interface with libgmp and libmpfr, respectively. So every `numeric` has a `Number_T` field named `value`, and this has a `v` union field with the value.

### `Number_T` methods
There are two main types of methods computing from a `Number_T`: native methods like `operator+` have a coercion step to sync argument type and needs a case switch to handle all three possible types:
```
Number_T Number_T::operator+(Number_T x) const {
        verbose("operator+");
        // We will have to write a coercion model :-(
        // Or just a nested switch of switches that covers all
        // combinations of long,double,mpfr,mpz,mpq,mpfc,mpqc.  Yikes.
        if (t != x.t) {
                Number_T a, b;
                coerce(a, b, *this, x);
                return a + b;
        }
        switch (t) {
                case DOUBLE:
                        return v._double + (double) x;
                case LONG:
                        return v._long + (long int) x;
                case PYOBJECT:
                        return PyNumber_Add(v._pyobject, x.v._pyobject);
                default:
                        stub("invalid type: operator+() type not handled");
        }
}
```
They rely on a battery of constructors and cast operators for support.

Other methods like special functions call Python for everything:
```
Number_T Number_T::exp() const {
        PY_RETURN(py_funcs.py_exp);
}
```
The heavy duty `PY_RETURN` macro returns a `PyObject` which could be anything, even Python `int` or `float`:
```
#define PY_RETURN(f)  PyObject *a = Number_T_to_pyobject(*this);		 \
  PyObject *ans = f(a);						 \
  Py_DECREF(a);                                                  \
  if (!ans) py_error("error calling function");			 \
  return ans;
```

### `numeric` methods
So `numeric` is simply a wrapper around the `Number_T` methods to interface the object with GiNaC. Most `numeric` methods therefore simply call the equivalent `Number_T` method, but some do conversion, type checking and other things.
```
const numeric numeric::add(const numeric &other) const {
        return numeric(value + other.value);
}

const numeric exp(const numeric &x) {
        return x.value.exp();
}
``
So, special functions taking `numeric` are global and call the resp. `Number_T` function directly. All rely on manual/automatic back conversion.
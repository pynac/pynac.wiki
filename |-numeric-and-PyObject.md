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

where `numeric::Integer()` and the Py* functions all return `PyObject*`.
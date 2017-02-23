GiNaCs `functions.cpp` was heavily modified with Pynac. The prototypes with up to 14 arguments were reduced to three (but you can always add special cases), and Python function flags were added. Python functions look like this:
```
$2 = (const GiNaC::function_options &) @0x1a137e0: {
  name = "bessel_J", 
  TeX_name = "{\\rm bessel_J}", 
  nparams = 2, 
  eval_f = 0x7fffc90a99b0, 
  evalf_f = 0x7fffc90a99b0, 
  conjugate_f = 0x0, 
  real_part_f = 0x0, 
  imag_part_f = 0x0, 
  derivative_f = 0x7fffc90a99b0, 
  power_f = 0x0, 
  series_f = 0x0, 
  subs_f = 0x7ffff7d90c40 <_Py_ZeroStruct>, 
  print_dispatch_table = std::vector of length 0, capacity 0, 
  evalf_params_first = true, 
  apply_chain_rule = true, 
  use_return_type = false, 
  return_type = 32767, 
  return_type_tinfo = 0x0, 
  use_remember = false, 
  remember_size = 32767, 
  remember_assoc_size = 0, 
  remember_strategy = 0, 
  eval_use_exvector_args = false, 
  evalf_use_exvector_args = false, 
  conjugate_use_exvector_args = false, 
  real_part_use_exvector_args = false, 
  imag_part_use_exvector_args = false, 
  derivative_use_exvector_args = false, 
  power_use_exvector_args = false, 
  series_use_exvector_args = false, 
  print_use_exvector_args = false, 
  python_func = 35, 
  functions_with_same_name = 1, 
  symtree = {
    bp = {
      p = 0x1653bd0
    }
  }
}
```
The Python flags are set in Python, of course. There is no special handling of these functions in Pynac, all calls to class methods eventually delegate to their Python counterparts (except for debug printing).

The way Pynac recognizes a Python function is by looking if its serial number is greater than the largest serial number of a registered GiNaC function. This works because all GiNaC functions are initialized first. The largest serial number of a GiNaC function is read from the `py_funcs.py_get_ginac_serial()` which reads and sets it from the size of Pynac's `registered_functions()` before all Python functions are initialized.
`registered_functions()` returns the global function registry which is a `std::vector<function_options>`, see the list above for the `Bessel_J` entry.

All functions have a Python class of type `sage.symbolic.function.Function` which is the interface to the user. When initializing the interface in the same Python constructor the global function registry (which already contains the GiNaC functions) is queried through GiNaC's `function::find_function()` which simply matches against function name plus number of parameters. This means adding a GiNaC function implementation for an existing Python `BuiltinFunction` will completely override the Python class.

In Python the GiNaC functions are wrapped like:
```
class Function_sin(GinacFunction):
    def __init__(self):
        GinacFunction.__init__(self, "sin", latex_name=r"\sin",
                conversions=dict(maxima='sin',mathematica='Sin'))

sin = Function_sin()
```

Evaluation of many GiNaC functions of `numeric arguments` runs through an additional Python layer, even for arguments that are not Python types. Arguments are converted back to Python by the `PY_RETURN` macros in `numeric.cpp` (this is the status in 2015-Dec):
```
sage: sin(1/2).n()                    # Arg conversion to Sage rational
sage.symbolic.functions...sin.evalf() 
GiNaC::sin_evalf()                    # conversion to MPQ big rational
GiNaC::numeric::sin()                 # conversion to Sage rational
sage.symbolic.pynac...py_sin()        # conversion to RR (Sage MPFR 53-bit real)
mpfr_sin()                            # Result: MPF real
sage.symbolic.pynac...py_sin()        # conversion to Sage MPFR 53-bit real
GiNaC::numeric::sin()
GiNaC::sin_evalf()
sage.symbolic.functions...sin.evalf()
0.479425538604203                      # Output of result
```
Since 85% of `sin_evalf()` time is spent in `mpfr_sin()` there is no point in removing the additional Python layer in `py_sin()`. Note also that the construction of the expression `sin(1/2)` as an `ex` can take considerably more time than computing the result.

How to recognize a specific function in an expression?
------------------------------------------------------
After having determined that an expression (part) is exactly a function cast it to the function type with
```
const function& f = ex_to<function>(expression);
```
Then there are basically two possibilities, GiNaC function or Python function. The code for `GinacFunctions` is (example `sin`)
```
bool found = (f.get_serial() == sin_SERIAL::serial);
```
Recognition of Python functions can only go by name and number of arguments so theoretically can be subverted by creating an anonymous function of the same name. However, the `find_function` member goes sequentially through the registered functions vector and so finds the serial number of any builtin function fitting the given signature first. The serial can then be cached (example: `bessel_J`):
```
static unsigned int besselJ_serial = function::find_function('bessel_J', 2);
bool found = (f.get_serial() == besselJ_serial);
```
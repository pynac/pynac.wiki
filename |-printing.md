## LaTeX

Conceptually there are three ways to control the output of `latex(f(ex))`, the `latex_name` and the two `f` Python member function `_latex_()` and `_print_latex_()`. `latex_name` can also be set in the Pynac part but this is overridden by the Python version.

Procedurally (as of 2016-Jun), when `latex(f(ex))` is called, the following happens:
* `f(ex)._latex()` in `symbolic/expression.pyx`
* `SR._latex_element_(f(ex))`  in `symbolic/ring.pyx`
* `GEx_to_str_latex(&(f(ex))._gobj)` in `symbolic/ginac.pxd`
* `_to_PyString_latex(GiNaC::ex)` in `symbolic/ginac_wrap.h`

The latter consists of
```
{
  std::ostringstream instore;
  instore << latex << (*x);
  return PyString_FromString(instore.str().data());
}
```
where the cryptic `latex` is declared in `operators.h` and defined as:
```
std::ostream & latex(std::ostream & os)
{
        set_print_context(os, print_latex(os));
        return os;
}
```

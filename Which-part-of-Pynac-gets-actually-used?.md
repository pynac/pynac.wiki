Historically, Pynac left most unused GiNaC code in the repository. To get an overview what's actually used from this by Sage we start in [the `src/sage/symbolic` directory of the Sage repo](https://github.com/sagemath/sage/tree/master/src/sage/symbolic). The file [`ginac.pxd`](https://github.com/sagemath/sage/blob/master/src/sage/symbolic/ginac.pxd) contains the interface to Pynac. Additional C++ code is [in `ginac_wrap.h`](https://github.com/sagemath/sage/blob/master/src/sage/symbolic/ginac_wrap.h). They both directly refer to the following classes/headers in Pynac:
```
add archive basic constant domain ex exprseq fderivative
flags function infinity lst mul numeric order power
pseries py_funcs relational symbol wildcard
```
Also these global symbolic functions are referred to (they are in `inifcns`):
```
abs step csgn conjugate_function real_part_function imag_part_function
sqrt sin cos tan asin acos atan sinh cosh tanh asinh acosh atanh
exp log Li2 Li G S H zeta zetaderiv tgamma lgamma beta psi
factorial binomial Order
```
A fraction of the interfaces to these classes and functions are actually referred to by Python code, of which only a part get used, at all.

In Pynac the above classes and functions potentially use the following low-level classes:
```
class_info expair expairseq operators print registrar remember utils
```
Additionally, 
 * `container` is used by `exprseq`, `lst`, and `registrar`
 * `fail` is used in `normal.cpp`
 * `integral` is used by `indexed` and `pseries`
 * `idx`, `varidx`, `indexed`, `clifford`, `color`, `matrix`, `ncmul` and `tensor` are a cluster of classes that have no use in Sage (and are replaced there by Python code or other packages)
 * `clifford` is used once only in `ncmul.cpp`
 * `symmetry` is handled once only in `function.cpp` and used in `indexed`
 * `ncmul` and `matrix` are handled in `ex`, `add`, `mul`, `power`, `normal` too, potentially slowing down the code for no reason

So, effectively the following unreferred to files could be deleted right away:
 * [color.h](https://github.com/pynac/pynac/blob/master/ginac/color.h)
 * [color.cpp](https://github.com/pynac/pynac/blob/master/ginac/color.cpp)
 * [excompiler.h](https://github.com/pynac/pynac/blob/master/ginac/excompiler.h)
 * [extern_templates.h](https://github.com/pynac/pynac/blob/master/ginac/extern_templates.h)
 * [hash_map.h](https://github.com/pynac/pynac/blob/master/ginac/hash_map.h)
 * [input_lexer.h](https://github.com/pynac/pynac/blob/master/ginac/input_lexer.h)
 * [input_lexer.cc](https://github.com/pynac/pynac/blob/master/ginac/input_lexer.cc)
 * [input_lexer.ll](https://github.com/pynac/pynac/blob/master/ginac/input_lexer.ll)
 * [structure.h](https://github.com/pynac/pynac/blob/master/ginac/structure.h)
 * [templates.h](https://github.com/pynac/pynac/blob/master/ginac/templates.h)
 * [templates.cpp](https://github.com/pynac/pynac/blob/master/ginac/templates.cpp)

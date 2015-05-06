In 2008 GiNaC switched to C++ RTTI. To assess if Pynac can or should do that one has to look at what Pynac does with `tinfo_key`.

### `registered_class_options::tinfo_key`
`tinfo_key` is declared as `tinfo_t` field of `class registered_class_options` in `registrar.h`, where `tinfo_t` is an alias of `const void *`. The accessor is `get_id()`. It is initialized by reference on class construction. The `registrar` source provides access to a global function:
```
tinfo_t find_tinfo_key(const std::string &class_name)
{
	return registered_class_info::find(class_name)->options.get_id();
}
```
This returns `tinfo_key` of the class with name `classname`. Note that
```
typedef class_info<registered_class_options> registered_class_info;
```
with `class_info` having its own header: https://github.com/pynac/pynac/blob/master/ginac/class_info.h

(Quiz question: Where and when is the data for the `find` lookup gathered?)

The `registered_class_options` objects themselves are created indirectly in the C-style macros
```
#define GINAC_IMPLEMENT_REGISTERED_CLASS(classname, supername) \
        GiNaC::registered_class_info classname::reg_info =
 GiNaC::registered_class_info(GiNaC::registered_class_options(#classname, #supername,
 typeid(classname).hash_code(), &classname::unarchive)) \
	const GiNaC::tinfo_static_t classname::tinfo_static = {};

#define GINAC_IMPLEMENT_REGISTERED_CLASS_OPT(classname, supername, options) \
        GiNaC::registered_class_info classname::reg_info =
 GiNaC::registered_class_info(GiNaC::registered_class_options(#classname, #supername,
 typeid(classname).hash_code(), &classname::unarchive).options) \
	const GiNaC::tinfo_static_t classname::tinfo_static = {};

#define GINAC_IMPLEMENT_REGISTERED_CLASS_OPT_T(classname, supername, options) \
        GiNaC::registered_class_info classname::reg_info =
 GiNaC::registered_class_info(GiNaC::registered_class_options(#classname, #supername,
 typeid(classname).hash_code(), &classname::unarchive).options) \
	const GiNaC::tinfo_static_t classname::tinfo_static = {};
```
which are expanded from inside every `basic` subclass `cpp` file, for example `mul.cpp`:
```
namespace GiNaC {

GINAC_IMPLEMENT_REGISTERED_CLASS_OPT(mul, expairseq,
  print_func<print_context>(&mul::do_print).
  print_func<print_latex>(&mul::do_print_latex).
  print_func<print_csrc>(&mul::do_print_csrc).
  print_func<print_tree>(&mul::do_print_tree).
  print_func<print_python_repr>(&mul::do_print_python_repr))
...
```
The tutorial gives instructions for usage of these: http://www.ginac.de/tutorial/#Adding-classes

Another accessor of `tinfo_key` is published as `get_tinfo()` in the `structure` class; also in `container` but that one is hardcoded to `NULL`.

As to initialization, some classes (e.g. `mul`) set `tinfo_key` in the constructor definition (why?).

### `basic::tinfo_key`

The field with the same name and type of `class basic` is accessed with `tinfo()` and initialized in two possible constructors:
```
	// default constructor...
protected:
	basic() : tinfo_key(&tinfo_static), flags(0) {}
...
protected:
	/** Constructor with specified tinfo_key (used by derived classes instead
	 *  of the default constructor to avoid assigning tinfo_key twice). */
	basic(tinfo_t ti) : tinfo_key(ti), flags(0) {}
```
Note that with the first constructor the subclasses of `basic` get initialized with a `tinfo_key` equal to a pointer to the subclass's `tinfo_static` which were defined by the three macros shown above. The second constructor allows setting with a different value (where is this relevant?)

### Usage of `tinfo_key` 

* the `*::return_type_tinfo()` functions return `tinfo_key` if it's not a tuple, otherwise it gets calculated from the children
* in `*::calchash()` to compute the hash
* as poor man's `typeid`. Presumably this code was meant as performant alternative to a C++ RTTI that at the time did not have widespread or efficient implementation. This seems to have changed, as the commit message suggests that removed it in 2008 from GiNaC. Numbers don't exist. So, where are types checked (instead of using polymorphism to direct the flow of computation, as is the canonical OOP credo)?

* in the template `is_exactly_a(const basic & obj)`
* in `basic::operator=(const basic & other)` to see if the class of `other` is derived
* in `basic::match` to see if an expression matches a pattern
* in `basic::is_equal` and `basic::compare` to check equality and ordering(!) of two `basic`s
* in `expairseq::match`, `expairseq::construct_from_2_ex`, `expairseq::make_flat`
* in `print_order::compare` a big case switch that cries for polymorphism

There are a few comparisons with specific `tinfo::static`s, these can immediately replaced with `is_exactly_a`.
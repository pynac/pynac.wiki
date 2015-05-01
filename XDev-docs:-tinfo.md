In 2008 GiNaC switched to C++ RTTI. To assess if Pynac can or should do that one has to look at what Pynac does with `tinfo_key`.

### `registered_class_options::tinfo_key`
`tinfo_key` is declared as `tinfo_t` field of `class registered_class_options` in `registrar.h`, where `tinfo_t` is an alias of `const void *`. The accessor is `get_id()`. It is initialized **by reference** on class construction. The `registrar` source provides access to a global function:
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

### Usage in Pynac


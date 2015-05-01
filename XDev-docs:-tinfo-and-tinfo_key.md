(applicable to 0.4.0+)

The member fields `tinfo` and `tinfo_key` are prone to confusion, so let's write down what can be said about them.

### `tinfo_key`
`tinfo_key` is declared as `tinfo_key_t const*` field of `class registered_class_options` in `registrar.h`, where `tinfo_key_t` is an alias of `size_t`. The accessor is `get_id()`. It is initialized **by reference** on class construction. The `registrar` source provides access to a global function:
```
tinfo_key_t const* find_tinfo_key(const std::string &class_name)
{
	const tinfo_key_t* t = registered_class_info::find(class_name)->options.get_id();
        return t;
}
```
This returns `tinfo_key` of the class with name `classname`. Note that
```
typedef class_info<registered_class_options> registered_class_info;
```
with `class_info` having its own header: https://github.com/pynac/pynac/blob/master/ginac/class_info.h

(Quiz question: Where and when is the data for the `find` lookup gathered?)

The `registered_class_options` class is created
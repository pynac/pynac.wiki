Every `basic` has status flags associated. As of 0.7.0 these are defined in `flags.h`:
```
/** Flags to store information about the state of an object.
 *  @see basic::flags */
class status_flags {
public:
        enum {
                dynallocated    = 0x0001, ///< heap-allocated (i.e. created by new if we want to be clever and bypass the stack, @see ex::construct_from_basic() )
                evaluated       = 0x0002, ///< .eval() has already done its job
                expanded        = 0x0004, ///< .expand(0) has already done its job (other expand() options ignore this flag)
                hash_calculated = 0x0008, ///< .calchash() has already done its job
                not_shareable   = 0x0010, ///< don't share instances of this object between different expressions unless explicitly asked to (used by ex::compare())
                has_indices     = 0x0020,
                has_no_indices  = 0x0040,  // ! (has_indices || has_no_indices) means "don't know"
                is_positive     = 0x0080,
                is_negative     = 0x0100,
                purely_indefinite = 0x0200,  // If set in a mul, then it does not contains any terms with determined signs, used in power::expand()
                tdegree_calculated      = 0x0080  // .total_degree() has already
                                                  // done its job (for mul)
        };
};
```
It appears that not all of these are used (`is_positive`/`is_negative` are not).

expression.hold()
-----------------
It would seem that holding a (sub-)expression would affect one of the `evaluated`/`expanded` flags. Indeed the `evaluated` (0x2) flag even propagates to the top in:
```
sage: sin(0,hold=True)+1
sin(0) + 1
sage: _._dbgprinttree()
add @0x3ca3d40, hash=0x0, flags=0x3, nops=2
    function sin @0x35a0ad0, serial=12, hash=0x0, flags=0x3, nops=1
        0 (numeric) @0x354f930, hash=0x0, flags=0x7
        =====
    1 (numeric) @0x2e13810, hash=0x0, flags=0x7
    -----
    overall_coeff
    1 (numeric) @0x424a3e0, hash=0x0, flags=0x7
    =====
```
The classes of the two commutative operators `add` and `mul` require a convention for printing in order to be consistent. Their internal representation, in both cases an `expairseq` (whose internals is a vector of `expair` (=`epvector`)) can be in a sorted or unsorted state, depending on if the `expairseq`'s second `epvector` named `seq_sorted` is empty or not. `seq_sorted` is lazily set on printing, with the sort happening in `expairseq::get_sorted_seq()` which is overridden in `add` and `mul`, e.g.:
```
const epvector & mul::get_sorted_seq() const
{
        if (seq_sorted.empty() and not seq.empty()) {
                seq_sorted = epvector(seq.size());
                partial_sort_copy(seq.begin(), seq.end(),
                                  seq_sorted.begin(), seq_sorted.end(),
                                  print_order_pair_mul());
        }
        return expairseq::get_sorted_seq();
}
```
The comparison functions of type `std::binary_function<ex, ex, bool>` called by `partial_sort_copy` are defined as `operator()` of `print_order_pair*` in the file `order.cpp`, e.g.:
```
bool print_order_pair_mul::operator() (const expair &lhex, const expair &rhex) const
{
        int cmpval = print_order_mul().compare(lhex.rest, rhex.rest);
        if (cmpval != 0) {
                return cmpval == 1;
        }
        return compare_degrees(lhex, rhex);
}
```
Comparison of different types in the end is done in `print_order::compare`, a case list
 * returning values directly
 * calling specific member functions
 * or calling `generic_compare` which is hardwired to `{ return 1; }`
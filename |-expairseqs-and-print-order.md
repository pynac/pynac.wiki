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
The `std::binary_function<ex, ex, bool>` called by `operator()` of `print_order_pair*` are defined in `order.cpp`.


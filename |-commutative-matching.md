### Motivation

GiNaC's `match()` does not differentiate between regular and sequence variables, they behave as regular in nonassociative functions, but as sequence in sums and products. This means that `(a+b).match(a+b+w0)` will match with `w0:0`. This can no longer be changed as it's established by now. It however complicates real commutative matching (if done right) by a great deal.

In contrast Mathematica differentiates between `f[a + b + u_] := u` where `f` does not match `a+b`, and `f[a + b + u___] := u` with `f[a + b] = Sequence[]`.

Secondly GiNaC's `match()` is not commutative:
```
sage: w0=SR.wild(0); w1=SR.wild(1); w2=SR.wild(2)
sage: (sqrt(c+x)*x).match(w0 * sqrt(w0+w1))  # no output: fail
sage: (sqrt(c+x)*x).match(w1 * sqrt(w0+w1))
{$0: c, $1: x}
ssage: (sqrt(c*x)*x).match(w0 * sqrt(w0*w1))  # no output: fail
sage: (sqrt(c*x)*x).match(w1 * sqrt(w0*w1))
{$0: c, $1: x}
```

The intended application is rule-based integration. This does not need sequential variables (there are practically no Rubi rules with double underscore wildcards). The use case and the needed algorithm is already different enough from GiNaC's `match()` that an enhancement of `match()` makes no sense, rather a new implementation is planned.

### Example

The expression `sqrt(a*b)+b` and the pattern `sqrt(w0*w1)+w0` already show what's needed.
```
Level m:   expairseq::cmatch() with *this = (t1+t2+t3+...tn)
Level m+1: X::cmatch() with X = function or power
...
Level n:   expairseq::cmatch() with *this = (u1*u2*u3*...un)
```
`cmatch()` is called recursively walking the expression tree. The toplevel `cmatch` needs to know if, when a term matches, if a lower `cmatch` has more possibilities for matching (i.e. it is commutative and not all permutations have been exhausted). In that case the lower `cmatch` should "yield" the next matching.

Within one instance/call of matching a commutative pattern `p1+p2+p3+...pn` to an expression `t1+t2+t3+...tn` the following happens: the permutation state is set to the start (`P=[1,2,3...n]`) and the `p` and `t` terms are matched accordingly, that is, there is an index `i` looping through the current permutation matching `p[i]` to `t[P[i]]`. When a match fails `P` is replaced by the next permutation that changes any of `P[j], j<=i`, and the matching continues at `j`. If all `n` matches succeed we return positive. If all permutations get exhausted we return negative. Another state that has to be maintained in this process is the matching result, in the form of key:value pairs of an associative container. The matching result changes according to progress in the permutation, it gets reset to an earlier state if `i` gets decreased as described above. Tying this together, if a match succeds at `i`, and this included a lower level commutative matching, and the subsequent matching in the current permutation fails at position `j>i` then the permutation state is not advanced, but the index is reset to `i` and `cmatch` is called again for `p[i]` and `t[P[i]]`, presumably resulting in a different matching, and continuing in the current permutation.

This means that state has to be maintained for lower level calls. If we had couroutines we would need _stackful_ not stackless coroutines. It appears that only `Boost.coroutine` would provide that, as both the existing CO2 and the proposal for C++ coroutines in C++20 are stackless.

The maximum number of coroutines to poll from one commutative match attempt is `n` but in reality we only create coroutines if the subpattern/subexpression pair to match is a power, a function with at least one argument, or a commutative structure (sum, product). Still, there must be a coroutine container maintained, with pull types created and deleted when backtracking.
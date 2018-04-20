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

The intended application is rule-based integration. This does not need sequential variables. The use case and the needed algorithm is already different enough that an enhancement of `match()` makes no sense, rather a new implementation is planned.

### Example

The expression `sqrt(a*b)+b` and the pattern `sqrt(w0*w1)+w0` already show what's needed.
```
Level m:   expairseq::cmatch() with *this = (t1+t2+t3+...tn)
Level m+1: X::cmatch() with X = function or power
...
Level n:   expairseq::cmatch() with *this = (u1*u2*u3*...un)
```
`cmatch()` is called recursively walking the expression tree. The toplevel `cmatch` needs to know if, when a term matches, if a lower `cmatch` has more possibilities for matching (i.e. it is commutative and not all permutations have been exhausted). In that case the lower `cmatch` should "yield" the next matching. This however ideally needs to happen without again calling the `cmatch`es in the noncommutative levels between because we already know they match---in principle this is always so between two commutative match levels.
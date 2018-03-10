This page collects data about the footprint of Pynac with typical Sage usage (esp. where it's unclear who is the culprit). The profiled operation is marked with an asterisk.

```
sage: E.<n> = AsymptoticRing(growth_group='n^ZZ', coefficient_ring=SR, default_p
....: rec=15); E
Asymptotic Ring <n^ZZ> over Symbolic Ring
*sage: (1 + 1/n)^n
```
85% Python, 0.26% Pynac
```
sage: g=HyperbolicPlane().UHP().get_geodesic(-1+I,1+I)
*sage: g.midpoint()
```
46% ECL, 21% Python, 19% libgc, 0.69% Pynac

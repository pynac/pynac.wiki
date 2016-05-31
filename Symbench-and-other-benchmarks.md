 * Jump to [GCD benchmarks](#gcd-benchmarks)

The original Sage adaptation of the Symbench problems did not assess which parts of Sage were responsible for the time spent on the tasks. But such an assessment is necessary before we can create a Pynac-specific benchmark suite. Moreover it can identify hotspots where moving of more functionality to Pynac can be worthwhile regarding performance.

http://wiki.sagemath.org/symbench
The numbers given there are for Sage version around 4.3. The timings here are for Sage-6.8 with Pynac-0.4.2 (compiled with `-g`) on an AMD Phenom 3GHz. So we can see the impact of the Pynac introduction on Sage, but sometimes also of later regressions (e.g. `R1`).

Additionally, for every case relevant to Pynac we give the time percentages of selected ELF parts of Sage, extracted from callgrind output. Almost always Pynac is in the 1-digit range. This shows optimization of Pynac per se is not really urgent. Rather, its Sage/Python interface is the problem.

### R1
```
# setup
def f(z): return sqrt(1/3)*z^2 + i/3
# computation
real(f(f(f(f(f(f(f(f(f(f(i/2)))))))))))
//
-15323490199844318074242473679071410934833494247466385771803570370858961112774390851798166656796902695599442662754502211584226105508648298600018090510170430216881977761279503642801008178271982531042720727178135881702924595044672634313417239327304576652633321095875724771887486594852083526001648217317718794685379391946143663292907934545842931411982264788766619812559999515408813796287448784343854980686798782575952258163992236113752353237705088451481168691158059505161807961082162315225057299394348203539002582692884735745377391416638540520323363224931163680324690025802009761307137504963304640835891588925883135078996398616361571065941964628043214890356454145039464055430143/(160959987592246947739944859375773744043416001841910423046466880402863187009126824419781711398533250016237703449459397319370100476216445123130147322940019839927628599479294678599689928643570237983736966305423831947366332466878486992676823215303312139985015592974537721140932243906832125049776934072927576666849331956351862828567668505777388133331284248870175178634054430823171923639987569211668426477739974572402853248951261366399284257908177157179099041115431335587887276292978004143353025122721401971549897673882099546646236790739903146970578001092018346524464799146331225822142880459202800229013082033028722077703362360159827236163041299500992177627657014103138377287073792*sqrt(3))
```
This is already interesting because the time given originally (`CPU 0.11 s, Wall: 0.34 s`) is so much faster than what we get with 6.8 (`user 10min 4s, sys: 2.94 s`). Profiling shows that 80% of the time is spent in Python.
 * Python: 75%, libc 9%, Pynac 1.3%

Fixed in https://github.com/pynac/pynac/issues/82, where we have
```
sage: %timeit t=real(f(f(f(f(f(f(f(f(f(f(i/2)))))))))))
10 loops, best of 3: 22.2 ms per loop
```

### R2

```
def hermite(n,y):
  if n == 1: return 2*y
  if n == 0: return 1
  return expand(2*y*hermite(n-1,y) - 2*(n-1)*hermite(n-2,y))

time hermite(15,var('y',ns=1))
///
32768*y^15 - 1720320*y^13 + 33546240*y^11 - 307507200*y^9 +
1383782400*y^7 - 2905943040*y^5 + 2421619200*y^3 - 518918400*y
```
This seems to have gotten a boost from the GMP introduction (from 0.25s).
```
sage: %timeit hermite(15, x)
10 loops, best of 3: 51.8 ms per loop
```
Maxima's `hermite` is much faster than the self-defined function. This is of course an algorithmic advantage and can only be improved by implementing that algorithm, preferably in our own symbolic version of `hermite`.
```
(fresh Sage)
sage: %timeit hermite(15, polygen(ZZ))
1000 loops, best of 3: 1.27 ms per loop
sage: %timeit hermite(15, x)
1000 loops, best of 3: 1.43 ms per loop
```

### R3

```
var('x,y,z')
f = x+y+z
time a = [bool(f==f) for _ in range(10)]
```
This has gotten faster with Pynac, and is not very representative so we modify it a bit
```
sage: f = x+y+z
sage: time a = [bool(f*f==f**2) for _ in range(10000)]
CPU times: user 1.29 s, sys: 79 ms, total: 1.37 s
Wall time: 1.28 s
```
This got faster too with GMP:
```
sage: %timeit a = [bool(f*f==f**2) for _ in range(10000)]
1 loops, best of 3: 320 ms per loop
```

### R4 and R5
have nothing to do with Pynac

### R6

```
sage: %timeit sum(((x+sin(i))/x+(x-sin(i))/x).rational_simplify() for i in xrange(100))
1 loops, best of 3: 211 ms per loop
```
(compared with 2s)
 * libecl 68%, Python 33%, libgc 16%, Pynac 0.09%

### R7

```
f = x^24+34*x^12+45*x^3+9*x^18 +34*x^10+ 32*x^21
sage: time a = [f.subs(x==random()) for _ in xrange(10^4)]
CPU times: user 710 ms, sys: 29 ms, total: 739 ms
Wall time: 678 ms
```
(compared with 12s)
 * Python 62%, libc 15%, Pynac 7% (`symbol::symbol`, `toString<unsigned int>`, `power::eval`,`expairseq::make_flat`)

### R8

```
def right(f,a,b,n):
   Deltax = (b-a)/n; c=a; est=0
   for i in range(n):
       c += Deltax
       est += f(c)
   return est*Deltax

var('x')
time right(x^2,0,5,10^4)
///
66676667/1600000
CPU times: user 305 ms, sys: 18 ms, total: 323 ms
Wall time: 301 ms
```
(compared to 1.5s)
 * Python 75%, libc 10%, Pynac 0.8%

### S1
```
var('x,y,z')
f = (x+y+z+1)^7
time g = expand(f*(f+1))
CPU times: user 43 ms, sys: 0 ns, total: 43 ms
Wall time: 42.7 ms
```
So that's much better than the pre-Pynac result of 2.76 s.
 * libc 33%, Pynac 32%, libstdc++ 21%
Here most of libc is in `strcmp` and `malloc/free`, most of libstdc++ is in `dynamic_cast` and most of Pynac is in construction of `expairseq`s and `eval` and `compare` functions. This is a good example for the fact that Python numerics are not always slowing down Pynac. With ticket #86 there is now
`Wall time: 29.9 ms`
 * Pynac 47.5%, libc 25%, Python 16.6%

### kane3diff
This is an interesting one.
 * https://github.com/sympy/symengine/pull/580 (`kane3.py`)
 * https://github.com/certik/symengine/pull/10#issuecomment-129199481
The results for directly comparing runtimes with symengine are in the latter link. Callgrind shows no obious culprit. Dynamic casts take 6% of the time, much less than in the previous benchmark; the single reason is unnecessary usage of `is_a<T>` instead of `is_exactly_a<T>`. But with ticket #86 this is reduced to zero.
 * Python 58%, Pynac 16.7%, libc 11.3%
At this stage we get 760ms for `t = s.diff(syms[5])`.
After GMP introduction (#7) this is down to 260ms.
After avoidance of numeric creation (#91) this is 210ms.

### expand2
```
sage: var('x y z w')
(x, y, z, w)
sage: e = (x+y+z+w)^15
sage: _ = (e*(e+w)).expand()
```
Another one from SymEngine which is 3.5x faster on this with Sage <7.1.

About half is Pynac, another half libc. This appears to be able to profit from hardware integers (mpz allocation, #89) but everything else is distributed. 

## GCD benchmarks
We're using test cases from Liao/Fateman, Evaluation of the Heuristic Polynomial GCD. The cases are cited as being from Yun's Phd thesis. From here on we used an i7-6700 system. Times are in milliseconds. See https://github.com/pynac/pynac/pull/174 for the code integrating Giac into Pynac (gcd only atm).

### gcd3
This is "Case 3: Sparse GCD and inputs where degrees are proportional to the number of variables." with up to 20 variables (v=19).
```
N=20
y=[]
for v in range(N+1):
        y.append(SR.var('y'+str(v)))
for v in range(3,N):
        D=x**(v+1)*sum(y[i]**(i+1) for i in range(1,v+1)) + 1
        F=D*(x**(v+1)+sum(y[i]**(i+1) for i in range(1,v+1))-2)
        G=D*(x**(v+1)+sum(y[i]**(i+1) for i in range(1,v+1))+2)
        F=F.expand()
        G=G.expand()
        print('v={}, nops={}'.format(v,F.nops()))
        timeit('_=gcd(F,G)')
```
![plot](https://github.com/rwst/misc/blob/master/newplot%20(3).png)

The Maxima times are with conversion from Sage symbolic expressions (but not back), and the Pynac+Giac times include conversion from GiNaC symbolic expressions (and back). The number of terms when expanded are 249 for v=19 (F/G). At v=19, the libgiac subsystem spewed debugging log to stderr, like this:
```
Exchange 37965793 20 Vector [40,30,18,6,38,36,32,12,24,34,22,10,28,20,4,14,40,26,16,8] 249 Vector [40,30,18,6,38,36,32,12,24,34,22,10,28,20,4,14,40,26,16,8] 249
Gcdheu begin 20 37966112 Vector [40,30,18,6,38,36,32,12,24,34,22,10,28,20,4,14,40,26,16,8] 249 Vector [40,30,18,6,38,36,32,12,24,34,22,10,28,20,4,14,40,26,16,8] 249
Gcdheu end copy37966201
Gcdheu end ppz37966206 1 1
// GCD eval dimension 20 37966222 Vector [40,30,18,6,38,36,32,12,24,34,22,10,28,20,4,14,40,26,16,8] 249 Vector [40,30,18,6,38,36,32,12,24,34,22,10,28,20,4,14,40,26,16,8]249
Find_good_eval 37966325 [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]
Fb= 37966391 %%%{1,[2]%%%}+%%%{-2,[0]%%%}
Gb= 37966443 %%%{1,[2]%%%}+%%%{2,[0]%%%}
Find_good_eval 37966454 [-51,2,-47,-10,-26,-82,-34,74,54,4,88,-85,93,-6,64,19,26,65,-62]
Fb= 37968378 %%%{4976,[4]%%%}+%%%{10304,[2]%%%}+%%%{5195,[0]%%%}
Gb= 37970288 %%%{4976,[4]%%%}+%%%{197,[2]%%%}+%%%{12696,[0]%%%}
FOUND good eval37970306 [-51,2,-47,-10,-26,-82,-34,74,54,4,88,-85,93,-6,64,19,26,65,-62]
// evaled GCD deg 2
Find_good_eval 37970345 [39,-90,22,-93,-67,-74,11,-50,-74,-27,-35,57,-36,66,-83,30,-94,62,-67]
...
```

### gcd5
This is "Case 5: Completely dense non-monic quadratic inputs with dense non-monic linear GCDs." with up to 8 variables (v=7).
```
N=8
y=[]
for v in range(N):
        y.append(SR.var('y'+str(v)))
for v in range(2,N):
        D=(x+1)*prod((y[i]+1) for i in range(v))-3
        F=D*((x-2)*prod((y[i]-2) for i in range(v))+3)
        G=D*((x+2)*prod((y[i]+2) for i in range(v))-3)
        F=F.expand()
        G=G.expand()
        print('v={}, nops={}'.format(v,F.nops()))
        timeit('_=gcd(F,G)')```
```
![plot](https://github.com/rwst/misc/blob/master/newplot%20(2).png)

The Maxima times are with conversion from Sage symbolic expressions (but not back), and the Pynac+Giac times include conversion from GiNaC symbolic expressions (and back). The number of terms when expanded are 6165 for v=7 (F/G).

Both gcd3 and gcd5 show bumps at around v=7 which probably reflects the switch from small optimized monomials to standard ones.
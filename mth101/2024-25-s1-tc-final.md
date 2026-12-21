# MTH101TC 2024/25 Semester 1 Final — solutions

Solutions only. Refer to the original paper for the questions.

The published PDF has 7 pages. The cover says the paper has 10 pages. Problems 1–6 are not in that file, so they are not answered here. Problems 7–10 are complete. Pages after Problem 10 are formula sheets.

## Problem 7

```
u_x = 2 - 2y,  u_xx = 0
u_y = -2x,     u_yy = 0
```

So `u_xx + u_yy = 0`. Yes, the given function `u` is harmonic.

Cauchy–Riemann gives `v_y = u_x` and `v_x = -u_y`:

```
v_y = 2 - 2y  =>  v = 2y - y^2 + g(x)
v_x = g'(x) = 2x  =>  g(x) = x^2 + C
```

```
v(x, y) = x^2 - y^2 + 2y + C
f(z) = 2z + i z^2 + i C
```

`C` is an arbitrary real constant.

## Problem 8

The integrand is `1/(z^2 + 1)^2 = 1/((z - i)^2 (z + i)^2)`. The only pole in the upper half-plane is `z = i`, of order 2.

```
Res(i) = d/dz [ 1/(z + i)^2 ] at z = i
       = -2 / (2i)^3
       = -i/4
```

The real integral is the contour integral over the closed upper semicircle, because the arc vanishes as `R -> ∞`.

```
∫ = 2πi · (-i/4) = π/2
```

- Answer: `π/2`

## Problem 9

```
g(t) = sin t · (1 - U(t - π/2))
G(s) = (1 - s e^{-π s / 2}) / (s^2 + 1)
```

```
(s^2 + 4) Y - 1 = G
Y(s) = 1/(s^2 + 1)/3 + 2/(3(s^2 + 4))
     - e^{-π s / 2} · (1/3) [ s/(s^2 + 1) - s/(s^2 + 4) ]
```

```
y(t) = (1/3)(sin t + sin 2t)
     - (1/3) U(t - π/2) (sin t + cos 2t)
```

For `t > π/2` this simplifies to `(sin 2t - cos 2t)/3`. The solution and its derivative match at `t = π/2`, and `y(0) = 0`, `y'(0) = 1`.

## Problem 10

### (a)

Set `y = x^{1/2} u`. Then

```
y'' + x^2 y = 0
```

becomes

```
x^2 u'' + x u' - u/4 + x^4 u = 0
```

With `z = x^2 / 2`,

```
u_x = x u_z
u_xx = u_z + x^2 u_zz
```

Substitution gives

```
4 z^2 u_zz + 4 z u_z + 4 z^2 u - u/4 = 0
```

Divide by 4:

```
z^2 u'' + z u' + (z^2 - 1/16) u = 0
```

### (b)

This is Bessel’s equation of order `1/4` in the variable `z`.

```
y(x) = x^{1/2} [ c1 J_{1/4}(x^2 / 2) + c2 Y_{1/4}(x^2 / 2) ]
```

`ν = 1/4` is not an integer, so `J_{1/4}` and `J_{-1/4}` are independent. `J_{-1/4}` can replace `Y_{1/4}`.

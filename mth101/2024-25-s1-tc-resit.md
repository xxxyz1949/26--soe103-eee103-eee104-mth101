# MTH101TC 2024/25 Semester 1 Resit — solutions

Solutions only. Refer to the original paper for the questions.

The published PDF has 8 pages. The cover says the paper has 10 pages. Problems 1–6 are not in that file, so they are unanswered. Problems 7–10 are complete. Pages after Problem 10 are formula sheets.

## Problems 1–6

Unanswered.

## Problem 7

```
v_x = 2y,  v_xx = 0
v_y = 2x + 1,  v_yy = 0
```

So `v_xx + v_yy = 0`. Yes, the given function `v` is harmonic.

Cauchy–Riemann gives `u_x = v_y` and `u_y = -v_x`:

```
u_x = 2x + 1  =>  u = x^2 + x + g(y)
u_y = g'(y) = -2y  =>  g(y) = -y^2 + C
```

```
u(x, y) = x^2 - y^2 + x + C
f(z) = z^2 + z + C
```

`C` is an arbitrary real constant.

## Problem 8

The integrand is `1/(z^2 + 1)^3 = 1/((z - i)^3 (z + i)^3)`. The only pole in the upper half-plane is `z = i`, of order 3.

```
Res(i) = (1/2) d^2/dz^2 [ 1/(z + i)^3 ] at z = i
       = 6 / (2i)^5
       = 6 / (32 i)
       = -3i/16
```

The real integral is the contour integral over the closed upper semicircle, because the arc vanishes as `R -> ∞`.

```
∫ = 2πi · (-3i/16) = 3π/8
```

- Answer: `3π/8`

## Problem 9

```
f(t) = cos(4t) (1 - u(t - π))
L{f} = s (1 - e^{-π s}) / (s^2 + 16)
```

```
(s^2 + 16) Y - 1 = s (1 - e^{-π s}) / (s^2 + 16)
Y(s) = 1/(s^2 + 16) + s (1 - e^{-π s}) / (s^2 + 16)^2
```

```
L^{-1}{1/(s^2 + 16)} = (1/4) sin(4t)
L^{-1}{s/(s^2 + 16)^2} = (t/8) sin(4t)
```

```
y(t) = (1/4) sin(4t) + (t/8) sin(4t)
     - u(t - π) ((t - π)/8) sin(4t)
```

For `0 ≤ t < π` this is `(1/4 + t/8) sin(4t)`. For `t > π` it is `(1/4 + π/8) sin(4t)`. The solution and its derivative match at `t = π`, and `y(0) = 0`, `y'(0) = 1`.

## Problem 10

### (a)

Set `y = x^{1/2} u`. Then

```
y'  = (1/2) x^{-1/2} u + x^{1/2} u'
y'' = x^{1/2} u'' + x^{-1/2} u' - (1/4) x^{-3/2} u
```

Substitute into `4x^2 y'' + (16x^2 + 1) y = 0` and divide by `4 x^{1/2}`:

```
x^2 u'' + x u' + 4 x^2 u = 0
```

Now set `z = 2x`, so `u_x = 2 u_z` and `u_xx = 4 u_zz`. The equation becomes

```
z^2 u'' + z u' + z^2 u = 0
```

### (b)

This is Bessel’s equation of order `0` in the variable `z`.

```
y(x) = x^{1/2} [ c1 J_0(2x) + c2 Y_0(2x) ]
```

- `ν = 0`
- `J_{-0}` cannot replace `Y_0`, because order `0` is an integer and `J_{-0} = J_0`.

# MTH101TC 2023/24 Semester 1 Resit — solutions

Solutions only. Refer to the original paper for the questions.

The published PDF has 3 pages. Problems 1–6 are not in that file, so they are unanswered. Problems 7–10 are complete.

## Problems 1–6

Unanswered.

## Problem 7

```
(s^2 - 4s) Y = 6/(s-3) - 3/(s+1) + s - 5
Y(s) = (s^3 - 7s^2 + 10s + 30) / (s(s-4)(s-3)(s+1))
```

Partial fractions:

```
Y(s) = 5/(2s) + 11/(10(s-4)) - 2/(s-3) - 3/(5(s+1))
```

```
y(t) = 5/2 + (11/10) e^{4t} - 2 e^{3t} - (3/5) e^{-t}
```

Check: `y(0) = 1`, `y'(0) = -1`, and `y'' - 4y' = 6e^{3t} - 3e^{-t}`.

## Problem 8

### (a)

```
e^{-t} * e^t = ∫_0^t e^{-τ} e^{t-τ} dτ = e^t ∫_0^t e^{-2τ} dτ = (1/2)(e^t - e^{-t}) = sinh t
```

- Answer: `sinh t`

### (b)

```
L{e^{-t}} L{e^t} = 1/((s+1)(s-1)) = 1/(s^2 - 1)
```

- Answer: `1/(s^2 - 1)`

## Problem 9

The integrand is odd and absolutely integrable, so the Cauchy principal value equals the ordinary integral and is `0`.

The same value comes from residues. The only pole in the upper half-plane is `z = 2i`, of order 3. With `g(z) = z / (z + 2i)^3`,

```
g''(z) = (6z - 12i) / (z + 2i)^5
Res(2i) = (1/2) g''(2i) = 0
```

```
CPV ∫ = 2πi · 0 = 0
```

- Answer: `0`

## Problem 10

Set `y = x^{1/2} u`. Then

```
y'  = (1/2) x^{-1/2} u + x^{1/2} u'
y'' = x^{1/2} u'' + x^{-1/2} u' - (1/4) x^{-3/2} u
```

Substitution into `x^2 y'' + (x^2 - ν^2 + 1/4) y = 0` and division by `x^{1/2}` give Bessel’s equation of order `ν`:

```
x^2 u'' + x u' + (x^2 - ν^2) u = 0
```

```
y(x) = x^{1/2} [ c1 J_ν(x) + c2 Y_ν(x) ]
```

If `ν` is not an integer, `J_{-ν}` may replace `Y_ν`. If `ν` is an integer, it may not.

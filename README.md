# fraction.vt — Vortex Exact Rational Number Library

> A single-file exact rational number library for the Vortex scripting language. Implemented on `long`, with automatic reduction.

![License](https://img.shields.io/badge/License-MIT-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## Features

- ✅ **Exact arithmetic** — `+ - * /`, unary `-`, integer powers `**`, no floating-point error
- ✅ **Automatic reduction** — every `Fraction` is always kept in lowest terms, with the denominator always positive
- ✅ **Operator overloading** — natural syntax: `a + b`, `-a` (via top-level `operator` declarations)
- ✅ **Exact comparison** — `eq / ne / lt / le / gt / ge / cmp`
- ✅ **Parsing and formatting** — `parse("22/7")`, `to_str()` (`"3/4"`, `"7"`), `to_float()`
- ✅ **Mixed integer operations** — `add_int / sub_int / mul_int / div_int`
- ✅ **Typed exceptions** — zero denominator throws `ValueError`; `div`/`inv` on zero throws `ZeroDivisionError`
- ✅ **Single file** — no build step required; just `import fraction;`
- ✅ **Consistent across both backends** — `vortex` and `vtcc` behave identically

---

## Quick Start

`fraction.vt` is a **single-file module**; just place it in the same directory as your script:

```
my_project/
    main.vt
    fraction.vt
```

```vt
import fraction;

auto a = fraction.frac(1, 3);
auto b = fraction.frac(1, 6);

print(a.to_str());                  # 1/3
print((a + b).to_str());            # 1/2
print((a * b).to_str());            # 1/18
print((-a).to_str());               # -1/3
print(a.to_float());                # 0.333333
```

---

## API Reference

### Construction

| Function | Returns | Description |
| --- | --- | --- |
| `Fraction(n, d)` | `Fraction` | Construct. Automatically reduces and normalizes the sign; `d == 0` throws `ValueError` |
| `frac(n, d)` | `Fraction` | Shorthand for `Fraction(n, d)` |
| `from_int(n)` | `Fraction` | Integer → rational number (`n/1`) |
| `from_float(x)` | `Fraction` | Construct approximately from a double, keeping 6 decimal places |
| `from_float_prec(x, prec)` | `Fraction` | Construct approximately from a double, keeping `prec` decimal places |

```vt
auto f = fraction.frac(6, 8);          # 3/4 (automatically reduced)
auto g = fraction.from_int(5);         # 5
auto h = fraction.from_float(0.25);    # 1/4
```

### Accessors

| Function | Returns | Description |
| --- | --- | --- |
| `numerator(f)` | `long` | Numerator (carries the sign) |
| `denominator(f)` | `long` | Denominator (always positive) |

You can also read the fields directly:

```vt
auto f = fraction.frac(3, 4);
print(f.num);    # 3
print(f.den);    # 4
```

### Arithmetic (module-level)

| Function | Returns | Description |
| --- | --- | --- |
| `add(a, b)` | `Fraction` | `a + b` |
| `sub(a, b)` | `Fraction` | `a - b` |
| `mul(a, b)` | `Fraction` | `a * b` |
| `div(a, b)` | `Fraction` | `a / b`; throws `ZeroDivisionError` if `b == 0` |
| `neg(a)` | `Fraction` | `-a` |
| `abs_(a)` | `Fraction` | `\|a\|` |
| `inv(a)` | `Fraction` | `1 / a`; throws `ZeroDivisionError` if `a == 0` |
| `pow(a, n)` | `Fraction` | `a ** n` (integer exponent, negative allowed) |

### Mixed with Integers

| Function | Returns | Description |
| --- | --- | --- |
| `add_int(a, k)` | `Fraction` | `a + k` |
| `sub_int(a, k)` | `Fraction` | `a - k` |
| `mul_int(a, k)` | `Fraction` | `a * k` |
| `div_int(a, k)` | `Fraction` | `a / k`; throws `ZeroDivisionError` if `k == 0` |

### Comparison

| Function | Returns | Description |
| --- | --- | --- |
| `eq(a, b)` | `bool` | `a == b` |
| `ne(a, b)` | `bool` | `a != b` |
| `lt(a, b)` | `bool` | `a < b` |
| `le(a, b)` | `bool` | `a <= b` |
| `gt(a, b)` | `bool` | `a > b` |
| `ge(a, b)` | `bool` | `a >= b` |
| `cmp(a, b)` | `int` | `-1`, `0`, `1` |

### Conversion

| Function | Returns | Description |
| --- | --- | --- |
| `to_str(f)` | `str` | `"3/4"`; returns `"7"` when the denominator is `1` |
| `to_float(f)` | `float` | Approximate double value |
| `parse(s)` | `Fraction` | Parse `"n/d"` or `"n"`, tolerating leading and trailing spaces |

### Constants

| Name | Value |
| --- | --- |
| `fraction.ZERO` | `0/1` |
| `fraction.ONE` | `1/1` |

### Operator Overloading

Thanks to Vortex's top-level `operator` declarations, the following operations can be applied directly to `Fraction`:

| Expression | Result |
| --- | --- |
| `a + b` | `Fraction` |
| `a - b` | `Fraction` |
| `a * b` | `Fraction` |
| `a / b` | `Fraction` |
| `-a` | `Fraction` |

---

## Examples

### Basic Arithmetic

```vt
import fraction;

auto a = fraction.frac(1, 2);
auto b = fraction.frac(1, 3);

print((a + b).to_str());            # 5/6
print((a - b).to_str());            # 1/6
print((a * b).to_str());            # 1/6
print((a / b).to_str());            # 3/2
print((-a).to_str());               # -1/2
```

### Exact Exponentiation

```vt
import fraction;

auto f = fraction.frac(2, 3);
print(fraction.pow(f, 3).to_str());     # 8/27
print(fraction.pow(f, -2).to_str());    # 9/4
```

### Parsing and Comparison

```vt
import fraction;

auto p = fraction.parse("22/7");
auto q = fraction.frac(355, 113);

print("22/7 =",   p.to_float());        # 3.142857...
print("355/113 =", q.to_float());       # 3.141592...
print("355/113 > 22/7 ?", fraction.gt(q, p));   # true
print("cmp =", fraction.cmp(q, p));     # 1
```

### Mixed with Integers

```vt
import fraction;

auto f = fraction.frac(3, 4);
print(fraction.add_int(f, 1).to_str());     # 7/4
print(fraction.mul_int(f, 2).to_str());     # 3/2
```

### Error Handling

```vt
import fraction;

try {
    fraction.frac(1, 0);
} catch (ValueError e) {
    print("caught:", e);        # caught: Fraction: denominator must not be zero
}

try {
    fraction.div(fraction.frac(1, 2), fraction.ZERO);
} catch (ZeroDivisionError e) {
    print("caught:", e);        # caught: Fraction: division by zero
}
```

### Exact Summation (Harmonic Series)

```vt
import fraction;

auto s = fraction.ZERO;
long n = 10;
for (i in range(1, n + 1)) {
    s = s + fraction.frac(1, i);
}
print(s.to_str());              # 7381/2520
print(s.to_float());            # 2.928968...
```

### Building a Continued Fraction with Operator Overloading

```vt
import fraction;

# [1; 2, 2, 2, ...] — converges to sqrt(2)
auto x = fraction.from_int(1);
long terms = 10;
for (i in range(0, terms)) {
    x = fraction.from_int(1) + fraction.div(fraction.ONE, fraction.from_int(1) + x);
}
print(x.to_str());              # rational approximation of sqrt(2)
print(x.to_float());            # ≈ 1.41421356...
```

---

## Design Notes

### Invariants

Every `Fraction` produced by this library satisfies:

1. **Lowest terms** — `gcd(num, den) == 1`
2. **Positive denominator** — `den > 0`, with the sign carried by `num`

The `init` constructor enforces both invariants, and all arithmetic operations return newly constructed `Fraction`s, so the invariants cannot be broken from the outside.

### Overflow

Internally, both `num` and `den` are `long`. Intermediate products (such as `num * den` in `add` or `lt`) may exceed the `long` range when inputs are large; in that case they wrap around according to two's complement (modulo 2⁶⁴), consistent with Vortex's integer semantics.

If you need to handle larger numerators/denominators, consider using `extfloat` (Vortex's exact decimal type), or reduce in advance before combining.

### Exceptions

| Scenario | Thrown |
| --- | --- |
| `Fraction(n, 0)` | `ValueError("Fraction: denominator must not be zero")` |
| `div(a, ZERO)` | `ZeroDivisionError("Fraction: division by zero")` |
| `inv(ZERO)` | `ZeroDivisionError("Fraction: inverse of zero")` |

All are **typed exceptions** — they can be filtered with `catch (ValueError e)` / `catch (ZeroDivisionError e)`; unmatched exceptions propagate outward, consistent with the rest of Vortex.

### Compatibility

- ✅ `vortex` (interpreter)
- ✅ `vtcc` (native compiler)
- ✅ `--debug` builds
- ✅ Can be packaged via `vtpm pack` (single file, no `extdef` DLL)

Depends only on built-in modules:

- `math` — used for `math.gcd`
- `text` — used in `parse` via `text.find / len / char_at / trim`

---

## License

MIT License — see [LICENSE](LICENSE).

---

## Contributing

Issues and PRs are welcome. When submitting, please:

1. Keep `fraction.vt` as a **single file** (this is the whole point of this library)
2. Add tests in `tests/` (`foo.vt` + `foo.expected` pairs; see Vortex's [regression testing](https://www.github.com/i8doney/vortex/blob/main/USAGE.md#6-regression-testing))
3. Verify `vtcc` consistency (`runtest.ps1` automatically performs this check for `.vt` files lacking a `.expected`)

---

## See Also

- [Vortex main repository](https://www.github.com/i8doney/vortex)
- [Vortex language reference](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex usage guide](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs library repository](https://www.github.com/i8doney/vortex-libs)
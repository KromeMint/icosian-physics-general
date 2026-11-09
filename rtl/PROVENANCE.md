# ⚑ THIS IS A FRAMEWORK PRIMITIVE, NOT IMPORTED MATH

The branch commit message filed this form as "derived but not native" / a dead end on
cost. **The cost findings stand and are measured. The provenance label was wrong.**

Field equations line 285:

> `ζ⁽ʳ⁾ := Σ (φ/2)^{rn} = 1/(1 − (φ/2)ʳ)` — the SURVIVAL CASCADE at rung r: **the closed
> form of every nested geometric tower in the corpus**; the default decay is the carrier
> contraction φ/2, **with subscripted variants `ζ_X^(r) = (1 − X^r)⁻¹` for other decays.**

So a cascade at a different decay is a *named framework object*. Both forms on these
branches are `ζ_X` cascades:

| | decay | what it is |
|---|---|---|
| `zcascade` | **φ/2** — the carrier contraction | ζ at the default decay |
| `zrad3` | **x = e·cos E** | ζ at another decay, **cubed** |

And the powers are one object:

```
ζ_x^(1)      = 1/(1-x)    = Σ x^n              coefficients 1,1,1,...
ζ_x^(1)^2    = 1/(1-x)^2  = Σ (n+1) x^n        NATURALS    1,2,3,...
ζ_x^(1)^3    = 1/(1-x)^3  = Σ C(n+2,2) x^n     TRIANGULARS 1,3,6,10,15,21,28,36
```

`zrad3`'s "derived triangular series" **is** the cascade cubed — verified as the
convolution `ζ·ζ·ζ` as well as by the closed form.

**The exponent 3 is not a choice.** `Λ = 2π/3` is the metric sector (R12), `g₆` has
rotation-order 3, and field eqs 247 records that the unique order-3 class *"carries both
colour and metric gravity."* An inverse-**cube** force asks for the **third** power of a
geometric tower, and the third power of a tower has triangular coefficients.

⚑ This also makes `zharm3` (on `main`) legible: it is **not a replacement** for the
cascade. It is the *same* cascade read on the carrier's own phases — `cosⁿE` expanded into
multiple angles, which are other phases of the same tick — instead of evaluated term by
term. Same mathematics, read natively, which is why it is cheaper without being different.

⛔ Still true, and why this is not on `main`: `zcascade` folded indexes Fibonacci literals
by a runtime counter, which is a phase→value **table** — the error that cost 92.9% of a
chip — and `zcasc_u` unrolled is **54,859 CLB LUT / 8,098 CARRY8**, which is the work
order's own warning realised (*"0 DSP IS NOT A NATIVITY TEST; finder72 is 0 DSP and 42,437
LUT"*). `zrad3` is a 12-deep chain of runtime×runtime multiplies at 9,932 LUT.
**The geometry is native. These two implementations of it are not.**

# Articles

Occasional notes on mathematics, physics, the history of science, and complexity.

## Editorial Typography Guide

### 1. Monograph Environments (`Theorem`, `Proposition`, `Observation`, `Remark`, `Proof`)

Use blockquote callouts in Markdown (append `*` to omit automatic numbering, e.g. `[!THEOREM*]`):

```markdown
> [!THEOREM] Lefschetz (1,1)-Theorem
> Every Hodge class of degree $2$ on a smooth complex projective variety is algebraic.

> [!OBSERVATION] Equilibrium Vacuum Cancellation
> At zero external pressure ($P = 0$), the macroscopic thermodynamic potential $\widetilde{\epsilon}(n) = \epsilon(n) - \mu n = -P$ vanishes identically.

> [!REMARK*]
> An unnumbered remark rendered in upright roman type.

> [!PROOF]
> Automatically concludes with a Q.E.D. tombstone symbol.
```

Supported environments:
- **Italic statement body**: `THEOREM`, `PROPOSITION`, `LEMMA`, `COROLLARY`, `CONJECTURE`
- **Upright roman body**: `DEFINITION`, `OBSERVATION`, `REMARK`, `EXAMPLE`, `NOTE`, `PROOF`

### 2. Margin Sidenotes (Tufte Style)

Standard Markdown footnotes automatically render as right-margin sidenotes on wide screens (`≥ 1180px`) and expandable inline notes on mobile/narrow viewports:

```markdown
Weil mentioned in a 1947 letter to H. Cartan that he was studying Hodge's book.[^1]

[^1]: Weil admired the theory deeply, though he famously called Hodge's early notation "a horrible salad of tensors."
```

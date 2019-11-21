# Recognizing axiomatizations of Hilbert-style calculi

This problem was posed by Tarski in 1946 and first studied by Linial and Post [1].
Recent results include a strengthened formulation by Bokov [2] and Dudenhefner [3].

## Preliminaries
The definitions below are mechanized in [`Problems/HSC.v`](../blob/master/theories/Problems/HSC.v).

_Formulas_ `s`, `t` are defined as `s, t ∈ 𝔽 ::= a | s → t`,
where `a ∈ 𝔸` ranges over _atoms_. 
Formulas are mechanized as `formula`, where `𝔸` is mechanized as `nat`.

A _substitution_ `ζ : 𝔸 → 𝔽` is lifted to formulas by `ζ (s → t) = ζ (s) → ζ (t)`.

An _environment_ `Γ` is a list of formulas.

A formula `t` is _derivable_ from `Γ` in a Hilbert-style calculus, if
- there is a formula `s` in `Γ` and substitution `ζ` such that `t = ζ (s)`, or
- there is a formula `s` such that both formulae `s` and `s → t` are derivable from `Γ`.

The above is mechanized as the inductive predicate `hsc (Gamma: list formula) : formula -> Prop`.

## Problem instance (mechanized as `HSC_AX_PROBLEM`)
An instance of recognizing axiomatizations of Hilbert-style calculi is a list `[s₁, …,sₙ]` of formulas such that
`sᵢ` is derivable from `[a → (b → a)]` for `i = 1 … n`.

## Decision problem (mechanized as `HSC_AX`)
Given a problem instance `Γ`, is the formula `a → (b → a)` derivable from `Γ`?

## Reduction
Undecidability of recognizing axiomatizations of in Hilbert-style calculi is obtained by reduction from
binary modified Post correspondence problem (`BMPCP` in [`Problems/PCP.v`](../blob/master/theories/Problems/PCP.v)).
The reduction is mechanized in [`Reductions/BMPCP_to_HSC.v`](../blob/master/theories/Reductions/BMPCP_to_HSC.v) as
```coq
Theorem BMPCP_to_HSC_AX : BMPCP ⪯ HSC_AX.
```
and
```coq
Theorem HSC_AX_undec : Halt ⪯ HSC_AX.
```

### Key ideas [3]
Let formula constructor `→` associate to the right.

Fix an atom `• ∈ 𝔸`.

The binary symbols `0` and `1` are encoded by formulas `'0 := • → •` and `'1 := • → • → •` respectively.

Concatenation of a formula `s` with a binary word `v = x₁ … xₙ` is encoded by the formula `s + v := 'xₙ → … → 'x₁ → s`.

A pair `(s, t)` of formulas is encoded by the formula `'(s, t) := (• → • → •) → s → t → • → • → •`.

An instance of binary modified Post correspondence problem is a pair `(v, w)` of binary words and a list `P` of pairs of binary words; it is represented by the environment 
```
Γ = ['(a, a), '(• + v, • + w) → • → a → •] ++ (map (fun (x, y) => '(a + x, b + y) → '(a, b)) P)
```
If the formula `a → b → a` is derivable from `Γ`, then so is the formula `'(• + v, • + w)`.

The formulae `'(a + x, b + y) → '(a, b)` in `Γ` where `(x, y) ∈ P` necessitate derivability of ever longer pairs of words consistent with reachability in the given Post correspondence problem instance.
Ultimately, the formula `'(a, a)` finishes the derivation equating the first with the second element of the encoded binary word pair.

The main instrument to restrict the shape of derivations is the formula `• → • → •` appearing as the first argument of `'(s, t)`. If there is a derivation of an instance of `• → • → •`, then there is a _minimal_ derivation of an instance of `'(• + v, • + w)` with no nested derivation of a (possibly different) instance of `• → • → •`.
Therefore, such a minimal derivation, for example, can use the formula `'(a, a)` only at leaf positions.

### Mechanization remarks
The previous mechanization [3] (1700 lines of code) uses the Lean proof assistant and relies on classical reasoning.
In particular, minimal derivations are introduced via excluded middle.
The present mechanization (600 lines of code) uses a constructive, mutually inductive argument that combines proof minimization with proof reconstruction.

### Related problems
Surprisingly, the construction fails when `a → (b → a)` replaced by `a → (b → b)` because recognizing axiomatizations of `a → (b → b)` is decidable in polynomial time [3].

A fortiori, provability in Hilbert-style calculi, i. e. given an environment `Γ` and a formula `s`, is `s` derivable from `Γ`?, is undecidable.
Notably, `Theorem HSC_AX_undec` is restricted to a family of sub-intuitionistic environments and the fixed formula `a → (b → a)`.

Complementarily, there exists an environment `Γ` for which provability is undecidable ([[HSC_PRV]]).

## References
[1] Samuel Linial and Emil L. Post: Recursive unsolvability of the deducibility, Tarski’s
completeness and independence of axioms problems of propositional palculus. Bulletin
of the American Mathematical Society, 55:50, 1949.

[2] Grigoriy V. Bokov: Undecidable problems for propositional calculi with implication. 
Logic Journal of the IGPL, 24(5):792–806, 2016. doi:10.1093/jigpal/jzw013

[3] Andrej Dudenhefner, Jakob Rehof: Lower end of the Linial-Post spectrum. 
TYPES 2017: 2:1-2:15. doi: 10.4230/LIPIcs.TYPES.2017.2
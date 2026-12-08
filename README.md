# ProofScript tutorial: formal logic and algebra

A guided ProofLab book for readers learning how to build and check proofs. Start with statements about arbitrary propositions. Move from implications and quantifiers to equality, algebra over the real line, order, finite sums, and finite products.

Open **ProofScript tutorial: formal logic and algebra** in the ProofLab marketplace. This book uses the app's pinned Mathlib runtime and has no prerequisite books. The runtime supplies genuine real numbers and finite sets. ProofScript compiles each step to Lean, which checks the proof.

## Reading order

1. **Implication and named facts.** Read a goal and its context, follow a premise backward with `Apply`, and name an intermediate fact.
2. **Conjunction, disjunction, and equivalence.** Build and take apart connectives, including scoped case analysis.
3. **Negation, quantifiers, and definitions.** Prove a contradiction, distinguish constructive and classical reasoning, and reason about arbitrary points and witnesses.
4. **Equality and induction.** Substitute in the goal or a local fact, specialize rewrite rules, and prove an arbitrary indexed family by induction.
5. **Equations, normalization, and identities.** Solve linear equations, track nonzero denominators, use ring laws, and select methods appropriate to the number type.
6. **Order, sign, and absolute value.** Track the sign of a scale factor, justify a nonlinear bound with a square, and reason with the triangle inequality.
7. **Finite sums and products.** Read the index set, use the empty cases, distribute over the relevant operation, and build a comparison from termwise bounds.

Worked examples have a proof you can inspect in the editor. Read the guide, watch how the Goals panel changes, and try the neighboring exercises yourself. The tutorial explains the deterministic ProofScript commands directly. Its proofs do not depend on the optional local model.

## Reusable facts

Books that require `tutorial` can use its checked library facts as soon as the book is installed. Other propositions are available after their proofs have been checked.

| Reference | Mathematical content |
| --- | --- |
| `[tutorial_divide_equation]` | Clear a nonzero real denominator through an equivalence. |
| `[tutorial_le_antisymm]` | Opposite weak bounds on two reals imply equality. |
| `[tutorial_mul_nonneg]`, `[tutorial_mul_nonpos]` | Multiplication by a real of known sign preserves or reverses weak order. |
| `[tutorial_abs_triangle]` | A sum's absolute value is at most the sum of the two absolute values. |
| `[tutorial_sum_add]` | Distribute a finite sum over pointwise addition. |
| `[tutorial_sum_nonneg]` | A finite sum of nonnegative real terms is nonnegative. |
| `[tutorial_prod_mul]` | Distribute a finite product over pointwise multiplication. |

The book manifest is [book.json](book.json). Definitions, library proofs, examples, guides, and exercises are in [book.toml](book.toml).

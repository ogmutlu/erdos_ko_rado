# The Erdős–Ko–Rado Theorem in Isabelle/HOL

A formal proof of the Erdős–Ko–Rado theorem: if `0 < k` and `2k ≤ n`, the largest family of `k`-element subsets of an
`n`-element set in which every two sets share an element has exactly `(n - 1) choose (k - 1)` members.

```isabelle
theorem erdos_ko_rado:
  assumes "finite S" and "card S = n" and "n > 0" and "k > 0" and "2 * k ≤ n"
  shows "Max (card ` {F. F ⊆ {A. A ⊆ S ∧ card A = k} ∧ intersecting F}) = (n - 1) choose (k - 1)"
```

The upper bound follows Katona's double counting argument with circular permutations. The bound is reached by taking
all `k`-element subsets that contain one fixed element.

| File | Content |
|---|---|
| `Erdos_Ko_Rado.thy` | The double counting argument, the matching example, and the final theorem |
| `Arcs.thy` | At most `k` arcs of length `k` on a circle can pairwise intersect |
| `circular_permutations.thy` | Circular permutations and the proof that there are `(n - 1)!` of them |
| `List_Helper.thy` | Helper lemmas about positions in lists |

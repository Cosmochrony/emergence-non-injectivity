# Non-Injectivity and Strict Information Loss in Projective Effective Descriptions

This repository contains the source of the paper *Non-Injectivity and Strict Information Loss in Projective
Effective Descriptions: A Structural No-Go Theorem*.

## Main result

Let $\Omega$ be a fine-grained configuration space, $\mathcal{O}$ a space of observable states, and
$\Pi : \Omega \to \mathcal{O}$ a surjective projection whose observable structure is entirely induced by $\Pi$.
If $\mathcal{O}$ is genuinely distinct from $\Omega$, then $\Pi$ cannot be injective.
An injective projection would preserve every distinction and yield only a structural relabelling
$\mathcal{O} \cong \Omega$, not genuine emergence.

Under the paper's hypotheses, genuine emergence therefore entails descriptive redundancy and strictly positive
projection entropy, $S_\Pi(\mu) > 0$ for every non-degenerate measure $\mu$.
The argument assumes no metric, Hilbert space, Lagrangian, or dynamics.

## Notation boundary

The symbol $\Omega$ belongs to the paper's framework-independent theorem and denotes its fine-grained configuration
space.
It is not a synonym for $\chi$, which names the proposed static relational substrate in the preliminary Cosmochrony
white-paper vocabulary.
This paper neither identifies $\Omega$ with $\chi$ nor constructs a Cosmochrony-specific $\Omega$; identifying a
concrete fundamental space and projection for standard physics remains an open programme.

## Further consequences

- Non-injectivity, descriptive redundancy, and positive projection entropy are co-extensive under the stated
  assumptions.
- Compression is recursive and exactly additive across towers of emergent levels.
- Any non-trivial gauge structure requires non-trivial fibres.
- When colour-neutral observables genuinely emerge from coloured degrees of freedom, the colour projection is
  non-injective. This constrains any such emergence; it takes colour neutrality as a premise and does not explain
  why free colour is unobserved.
- The theorem admits categorical and information-theoretic formulations.

## Video

Editable sources for *One Reality, Multiple Descriptions* are in [`video/`](video/README.md).
The published video is available on
[YouTube](https://www.youtube.com/watch?v=cz4ralii728) and
[Instagram](https://www.instagram.com/reel/Da3oPm6holA/).

## Repository contents

```text
.
├── tex/       # LaTeX sources
├── out/       # Compiled paper output
└── video/     # Editable animation and narration sources
```

## Citation

> J. Beau, *Non-Injectivity and Strict Information Loss in Projective Effective Descriptions: A Structural No-Go
> Theorem*, 2026. <https://doi.org/10.5281/zenodo.19391746>

## Acknowledgements

Portions of the editorial refinement benefited from iterative interactions with large language models used as
analytical assistants. All claims, interpretations, and final formulations remain the author's responsibility.

## Current version

Version 2.10. Corrections to the measure-theoretic statements; Theorems 3 and 7 and their proofs are unchanged. Strict positivity of the projection entropy is pointwise in the non-degenerate measure, not a uniform bound; the entropic clauses are restricted to finite or countable configuration spaces, so the renormalisation-group and loop-quantum-gravity applications are stated conditionally; Corollary 6 states the finite-entropy condition for its strict inequality and why condition (E1) is not needed; the proposed algebraic route from fibre non-commutativity is marked as not established; the positivity guarantee is restricted to the combinatorial projection entropy and not extended to its sibling functionals. The Bell sentence of Section 5 now distinguishes the observable entropy $H(\nu)$ of the image measure, which the Bell analysis uses, from the projection entropy $S_\Pi$; the status of the Bell claim itself is unchanged.

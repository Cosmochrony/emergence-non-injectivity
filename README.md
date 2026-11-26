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
- By an elementary argument, any non-trivial gauge structure arising from $\Pi$, in the minimal sense of an effective action by projection-preserving automorphisms, requires non-trivial fibres; a gauge structure in the physical sense further needs a Lie structure group, a bundle and a connection, which are supplied.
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

Version 2.11. Gauge statements aligned with what the paper proves; Theorems 3 and 7 and their proofs are unchanged. A new Definition 3 states the minimal notion of a gauge structure arising from the projection, the one the proof of Proposition 4 already used: an effective action by projection-preserving automorphisms. Proposition 4 is stated for that notion, with the argument made explicit: it is immediate from Definition 3, Definition 1 is no longer among its hypotheses, and a scope paragraph records that a gauge field postulated directly on the observable level is excluded only under the transport-of-structure reading of Definition 1. A minimal and a physical sense of gauge structure are kept apart: in the minimal sense the converse holds for a non-injective projection exactly when the projection-preserving group is non-trivial, which depends on the category of automorphisms of the configuration space; in the physical sense it is not claimed. The holonomy group is a subgroup of the structure group, fixed by the connection, and non-trivial holonomy is no longer listed among the hypotheses of Corollary 5. The three-sphere realisation is stated as proposed, not derived: a fibre diffeomorphic to $S^3$ does not determine a structure group, a supplied torsor structure gives $\mathrm{SU}(2)$, and $\mathrm{SU}(2)\times\mathrm{U}(1)$ is a further supplied construction. The Discussion labels the reading of gauge symmetry as emergent redundancy as an interpretation.

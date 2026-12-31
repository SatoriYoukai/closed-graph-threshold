# A sharp inner product threshold for closed graph covers

Siyuan Li · [Paper](main.pdf) · [TeX source](main.tex) · [Checksums](SHA256SUMS)

How small must the probability of a colour clash be to guarantee a proper colouring? What changes when the colour classes have to form a closed cover?

Let the vertices form a compact metric space and the edges a closed, symmetric relation without loops. Give each vertex a probability vector on $m\ge3$ colours, varying continuously. On an edge, the inner product of its two vectors is the probability that independent samples agree. Write $J$ for the largest such probability and put

$$
c=\frac{1}{\lfloor (m+1)^2/4\rfloor}.
$$

## The threshold and the endpoint

[Theorem 1](main.pdf#page=1) gives three conclusions.

* Some assignment has $J<c$ exactly when $m$ closed independent sets can cover the space. In that case one can achieve $J=0$.
* At $J=c$, an ordinary $m$-colouring still exists. Closed independent sets may overlap, yet one may need $m+1$ of them. That many always suffice.
* For every finite graph requiring more than $m$ colours, the minimum of $J$ is strictly above $c$. Among finite graphs requiring exactly $m+1$ colours these minima approach $c$ arbitrarily closely.

The [rounding argument](main.pdf#page=2) classifies the pairs of probability vectors that can share a largest coordinate at equality. The [sharp example](main.pdf#page=3) uses the [Knaster–Kuratowski–Mazurkiewicz lemma](https://doi.org/10.4064/fm-14-1-132-137) and a product over pairs of faces of a simplex.

## Geometry

[Theorem 3](main.pdf#page=4) determines the least dimension for a continuous map taking each specified edge of the example to a unit distance. It is $m+1$, even if the map may identify vertices and create extra unit distances. The construction in that dimension has diameter one. The [four-colour case](main.pdf#page=5) uses two short intervals and a segment in the opposite face.

For five colours the threshold is $1/9$. The example needs six dimensions. [Section 5](main.pdf#page=6) gives the criterion for partitions into five parts of strictly smaller diameter and leaves the four-dimensional Borsuk problem open.

## Context and authorship

The paper relates the cover condition to [Gromov](https://www.ihes.fr/~gromov/wp/site/wp-content/uploads/2018/08/problems-sept2014-copy.pdf), [DeCorte, de Oliveira Filho and Vallentin](https://arxiv.org/abs/1804.09099v4), the zero case to [Babson and Kozlov](https://arxiv.org/abs/math/0310056v4) and finite nets to [Martinez-Figueroa](https://arxiv.org/abs/2110.06453v1). Related objectives use a sum over edges in [Schuetz et al.](https://arxiv.org/abs/2202.01606v3) and an average over planar unit pairs in [Mundinger et al.](https://proceedings.mlr.press/v267/mundinger25a.html). We make no priority claim.

Siyuan Li organised the project and set its goals and review criteria. Google Antigravity with Gemini 4 Neon proposed minimising the largest edge inner product of continuous probability vectors in a partition problem. OpenAI Codex with GPT models derived the sharp bound, the examples and the dimension theorem, wrote this paper and conducted the internal reviews. There has been no independent human verification.

## Rebuilding

All proofs are in the paper. Check the files before rebuilding. The PDF was built with Tectonic 0.17.0 and a fixed timestamp.

~~~sh
sha256sum -c SHA256SUMS
SOURCE_DATE_EPOCH=1798716548 tectonic main.tex
~~~

# A sharp inner product threshold for closed graph covers

Siyuan Li · [Closed graphs](main.pdf) · [Diameter graphs](score.pdf) · [Finite graphs](rate.pdf) · [Checksums](SHA256SUMS)

Draw a colour independently at each end of an edge according to the probability vector at that vertex. The chance of a match is the inner product of the two vectors. Let $J$ be the largest such probability over all edges. Put $J=0$ if there are no edges.

**What happens at $1/9$ with five colours?**

* On a [closed graph](main.pdf) over a compact metric space, a continuous assignment with $J=1/9$ guarantees an ordinary five-colouring. A cover by closed independent sets can still require six sets.
* On a compact set of diameter one in $\mathbb R^4$, join [all pairs at distance one](score.pdf). A Lipschitz assignment with $J\le 1/9$ guarantees a partition into at most five parts of strictly smaller diameter. Finding such an assignment for every set remains open.
* Among [finite graphs](rate.pdf) on $n\ge6$ vertices requiring more than five colours, the smallest possible $J$ exceeds $1/9$ by an amount of order $1/n$. The construction uses abstract graphs.

The [finite sample test](score.pdf#page=9) concerns a single set of diameter one in four dimensions, possibly nonclosed. Fix one row of Theorem 6 and one $L\ge1$. If every finite sample admits an assignment satisfying that bound on all distinct pairs, including those just short of the diameter, the entire set admits a partition into at most five parts of strictly smaller diameter. The assignments may vary from sample to sample.

## The general threshold

[Paper](main.pdf) · [TeX source](main.tex)

Let the vertices form a compact metric space and the edges a closed, symmetric relation without loops. With $m\ge3$ colours, let the probability vectors vary continuously and put

$$
c=\frac{1}{\lfloor (m+1)^2/4\rfloor}.
$$

### The threshold and the endpoint

[Theorem 1](main.pdf#page=1) gives three conclusions.

* Some assignment has $J<c$ exactly when $m$ closed independent sets can cover the space. In that case one can achieve $J=0$.
* At $J=c$, an ordinary $m$-colouring still exists. Closed independent sets may overlap, yet one may need $m+1$ of them. That many always suffice.
* For every finite graph requiring more than $m$ colours, the minimum of $J$ is strictly above $c$. Among finite graphs requiring exactly $m+1$ colours these minima approach $c$ arbitrarily closely.

The [rounding argument](main.pdf#page=2) classifies the pairs of probability vectors that can share a largest coordinate at equality. The [sharp example](main.pdf#page=3) uses the [Knaster–Kuratowski–Mazurkiewicz lemma](https://doi.org/10.4064/fm-14-1-132-137) and a product over pairs of faces of a simplex.

### Geometry

[Theorem 3](main.pdf#page=4) determines the least dimension for a continuous map taking each specified edge of the example to a unit distance. It is $m+1$, even if the map may identify vertices and create extra unit distances. The construction in that dimension has diameter one. The [four-colour case](main.pdf#page=5) uses two short intervals and a segment in the opposite face.

For five colours the threshold is $1/9$. The example needs six dimensions. [Section 5](main.pdf#page=6) gives the criterion for partitions into at most five parts of strictly smaller diameter and leaves the four-dimensional Borsuk problem open.

### Context and authorship

The first paper relates the cover condition to [Gromov](https://www.ihes.fr/~gromov/wp/site/wp-content/uploads/2018/08/problems-sept2014-copy.pdf), [DeCorte, de Oliveira Filho and Vallentin](https://arxiv.org/abs/1804.09099v4), the zero case to [Babson and Kozlov](https://arxiv.org/abs/math/0310056v4) and finite nets to [Martinez-Figueroa](https://arxiv.org/abs/2110.06453v1). Related objectives use a sum over edges in [Schuetz et al.](https://arxiv.org/abs/2202.01606v3) and an average over planar unit pairs in [Mundinger et al.](https://proceedings.mlr.press/v267/mundinger25a.html). We make no priority claim.

Siyuan Li organised the project and set its goals and review criteria. Google Antigravity with Gemini 4 Neon proposed minimising the largest edge inner product of continuous probability vectors in a partition problem. OpenAI Codex with GPT models derived the sharp bound, the examples and the dimension theorem, wrote the first paper and conducted the internal reviews. There has been no independent human verification.

### Rebuilding

Check the files before rebuilding. To compile the first paper with Tectonic 0.17.0, run

~~~sh
sha256sum -c SHA256SUMS
SOURCE_DATE_EPOCH=1798716548 tectonic main.tex
~~~

The next two papers give their own build commands.

## Lipschitz scores for diameter partitions in four dimensions

[Paper (PDF)](score.pdf) · [LaTeX source](score.tex)

For a compact set of diameter one in four dimensions, give each point a probability vector on five colours. Write $J$ for the largest inner product on any pair at distance one. [Theorem 1](score.pdf#page=1) shows that a partition into at most five parts of strictly smaller diameter exists exactly when some Lipschitz score achieves $J\le1/9$. In that case a different Lipschitz score can even achieve zero.

At equality the [general closed graph example](https://github.com/SatoriYoukai/closed-graph-threshold/blob/74f6ce5683f3e0aa24bd2b41fd71dfc333b38745/main.pdf) can require six closed independent sets. For diameter graphs in four dimensions, the proof uses a [perturbation on the Petersen graph](score.pdf#page=3) to force [three independent directions](score.pdf#page=5). The resulting curves cannot approximate a disk at [every small scale](score.pdf#page=6).

[Theorem 5](score.pdf#page=7) allows $J\le 1/9+\exp(-CL^5)$ for an absolute constant $C>0$ if the score is $L$-Lipschitz, $L\ge1$, after scaling to diameter one. [Theorem 6](score.pdf#page=9) permits a separate assignment on every finite sample, with no continuity or compatibility requirement, if one also controls inner products for pairs near the diameter. The same parameter $L$ must work for all samples. The result applies to nonclosed sets as well.

The paper gives no score construction for all inputs and does not determine the four-dimensional Borsuk number. Whether continuity alone suffices at equality remains open here.

Rebuild with Tectonic 0.17.0 using `SOURCE_DATE_EPOCH=1798717445 tectonic --only-cached --untrusted --keep-logs score.tex` with the required TeX files cached. The timestamp is a build constant.

Siyuan Li organised the project and set its goals and review criteria. Google Antigravity with Gemini 4 Neon proposed the maximum edge inner product as an objective and explored singular diameter directions. OpenAI Codex with GPT models developed the proofs, wrote the paper and conducted the internal reviews. There has been no independent human verification. We make no priority claim.

## The finite-size gap in probabilistic graph colouring

Siyuan Li · [Paper](rate.pdf) · [TeX source](rate.tex)

The [threshold paper](https://github.com/SatoriYoukai/closed-graph-threshold/blob/74f6ce5683f3e0aa24bd2b41fd71dfc333b38745/main.pdf) shows that every finite graph requiring more than $m$ colours stays strictly above the threshold. How close can it come with only $n$ vertices?

For each graph, minimise the largest edge inner product over assignments of probability vectors on $m$ colours. Write $j_m(n)$ for the smallest resulting value among $n$-vertex graphs requiring more than $m$ colours. For each fixed integer $m\ge3$, [Theorem 1](rate.pdf#page=1) gives

$$
j_m(n)=\frac{1}{\lfloor(m+1)^2/4\rfloor}+\Theta_m\!\left(n^{-2/\lfloor m/2\rfloor}\right).
$$

With five colours the excess over $1/9$ is of order $1/n$. Restricting the minimum to graphs of chromatic number exactly $m+1$ leaves its value unchanged for every $n\ge m+1$.

[Section 2](rate.pdf#page=2) perturbs the vectors near ties. [Section 3](rate.pdf#page=3) forces any near-optimal assignment to approximate a ball in a simplex face. [Section 4](rate.pdf#page=4) constructs matching graphs using adaptive nets and the [closed KKM lemma](https://doi.org/10.4064/fm-14-1-132-137). The graphs are abstract. The argument gives no four-dimensional diameter realisation.

Siyuan Li organised the project and set its goals and review criteria. The edge objective arose in a partition problem studied by Google Antigravity with Gemini 4 Neon. OpenAI Codex with GPT models developed the threshold, the perturbation argument and the adaptive construction, proved the rate, wrote this paper and conducted the internal reviews. There has been no independent human verification. We make no priority claim.

Rebuild with Tectonic 0.17.0.

~~~sh
SOURCE_DATE_EPOCH=1798717772 tectonic rate.tex
~~~

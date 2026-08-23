# Convex Networks Remain Hard to Certify: Dimension-Accuracy Barriers for Lipschitz Constants

## Abstract

Input-convex neural networks permit globally tractable minimization over their inputs, so one might expect their global regularity to be tractable in low input dimension. We prove exact and accuracy-sensitive barriers to this expectation. Given a bias-free one-hidden-layer ReLU network 

$$f(x)=\sum_{r=1}^n \mathrm{ReLU}(a_r^\top x)$$

 with unit positive output weights, deciding whether its global Euclidean Lipschitz constant is at least a rational threshold is NP-complete and W[1]-hard when parameterized by the input dimension $d$. The same holds on the unit ball and with integral first-layer weights having at most nine nonzeros. More sharply, no deterministic multiplicative approximation scheme runs in $g(d)\mathrm{poly}(\mathcal B,1/\varepsilon)$ time unless FPT equals W[1]. Under the Exponential Time Hypothesis, no such algorithm runs in $g(d)(\mathcal B+1/\varepsilon)^{o(d/\log d)}$ time. Thus accuracy cannot have a polynomial dependence separated from dimension. The exact result resolves the Euclidean case of an open problem posed at COLT 2025 and left open by the ICLR 2026 parameterized hardness theory for general two-layer networks. The approximation barrier is specific to generator-presented zonotopes, complementing known $(1/\varepsilon)^{O(d)}$-time schemes and an analogous barrier for halfspace-presented polytopes. Our lifted-selector reduction has an inverse-polynomial radial gap, proved through a quantitative theorem for rational cyclic zonogons. Equivalently, the results apply to Euclidean zonotope radius and positive-semidefinite binary quadratic maximization parameterized by rank. Convexity makes minimization easy, but it does not make global sensitivity fixed-parameter tractable or permit a dimension-separated fully polynomial accuracy guarantee.

## Contributions

- W[1]-hardness and NP-completeness of Euclidean norm maximization over zonotopes given by generators, parameterized by ambient dimension.
- The same hardness for exact global and unit-ball Euclidean Lipschitz constants of bias-free one-hidden-layer ICNNs with integral first-layer weights, at most nine nonzeros per hidden unit, and unit positive output weights.
- The same hardness for maximizing a positive-semidefinite binary quadratic form, parameterized by its rank, even with an integral factor and threshold.
- Under the Exponential Time Hypothesis (ETH), a $g(d)\mathcal B^{o(d/\log d)}$ running-time lower bound in the total input encoding length $\mathcal B$, nearly matching the XP upper bound in its exponent.
- No deterministic $g(d)\mathrm{poly}(\mathcal B,1/\varepsilon)$-time multiplicative approximation scheme for these three problems unless FPT equals W[1]. Under ETH, the joint lower bound is $g(d)(\mathcal B+1/\varepsilon)^{o(d/\log d)}$.
- A quantitative lifted-selector lemma that embeds arbitrary labels into a rational zonogon and gives every noncanonical endpoint an inverse-polynomial radial deficit.

The approximation statement is deliberately about variable accuracy. For every fixed $\varepsilon$, deterministic polyhedral approximation and randomized sampling give FPT algorithms. Our result shows that the dependence on $1/\varepsilon$ cannot be polynomial with an exponent independent of $d$. proved the analogous phenomenon for norm maximization over halfspace-presented polytopes. Generator-presented zonotopes require a different reduction because they are compact Minkowski sums and support fast specialized enumeration and sampling. Recent work also gives polynomial-time dimension-dependent approximations for broader containment and longest-vector-sum objectives.

## Keywords

input-convex networks, Lipschitz constant, NP-completeness, parameterized complexity, W[1]-hardness, exponential time hypothesis, neural network verification

## Files

- `main_2026-08-12.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-12.pdf.ots`.
- source: `iclr2027_conference.bst`, `iclr2027_conference.sty`, `main_2026-08-12.tex`, `references.bib`.
- also: `main_2026-08-12.bbl`.

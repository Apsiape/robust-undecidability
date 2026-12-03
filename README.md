# Undecidability that survives every small change of the noise

## One cellular automaton on Z^4 and an open ball of its noisy versions that all read off the same undecidable set in their ordered stationary states

Seth Douglas and Nidhal Mghirbi. Preprint, version 1.1.0, December 2026. [Archive DOI](https://doi.org/10.5281/zenodo.24775910) (all versions); version 1.1.0: [10.5281/zenodo.24777786](https://doi.org/10.5281/zenodo.24777786); version 1.0.0: [10.5281/zenodo.24775911](https://doi.org/10.5281/zenodo.24775911).

## Abstract

Is undecidability in physics an artefact of fine-tuning? Known undecidable properties of lattice models hold for engineered interactions, and in one case an arbitrarily small perturbation makes the problem decidable. We show that in noisy dynamics an undecidable family of two-point probabilities can survive every small change of the dynamics. We fix one cellular automaton on the four-dimensional lattice: in each plane of the first two coordinates every site takes the majority of itself and its northern and eastern neighbours, as in Toom's model, and then checks a fixed tiling rule in the other two coordinates. Consider any translation-invariant, finite-range probabilistic cellular automaton that applies this rule with probability at least 1-ε at every site, with errors that may be biased and state-dependent; for small ε these include an open ball of kernels with all transition probabilities positive. Over its stationary translation-invariant states in which one symbol dominates every voting plane, the supremum of the probability of seeing symbols a and b at distance 4^n along one axis is at least 3/8 if the n-th program never halts and below 3/16 if it halts. So deciding whether it exceeds 1/4 is equivalent to the halting problem at every automaton of the ball, for a class of states defined by the dynamics and its voting planes, with no boundary condition or prepared state. A Lindbladian version keeps the bound for halting programs under every translation-invariant finite-range perturbation that moves one local drift by less than a constant, coherent and multi-site ones included, and both bounds under small single-site perturbations, assuming a continuous-time form of Toom's theorem. The proofs use Toom's theorem, a tiling simulation theorem and a stationarity identity for macroscopic observables. Whether the restriction to ordered states can be dropped is open.

## Results

- **Theorem A (one material, every nearby kernel, one undecidable family).** There are a finite alphabet Σ with an error symbol, a deterministic cellular automaton S on Z^4 that votes in planes and then checks a tiling, a readout map from Σ to the letters a, b and the error symbol, and a number γ_* > 0 such that, for every tolerance γ in (0, γ_*], some ε_0 > 0 has the following property. Let K be any translation-invariant, finite-range probabilistic cellular automaton that writes the symbol of S with probability at least 1 − ε_0 at every site and in every configuration, and let V_n(K) be the largest probability, over the stationary translation-invariant states of K in which every voting plane has one symbol of density at least 1 − γ, of reading a at the origin and b at distance 4^n along the reading axis. Then V_n(K) ≥ 3/8 if program n never halts, and V_n(K) ≤ 1/8 + 2γ < 3/16 if it halts.
- **Theorem B (an open ball with one undecidable set).** Let K_ϑ apply S and then, independently at each site with probability ϑ ≤ ε_0, replace the symbol by a uniformly random one. Every kernel K within distance ϑ/(2|Σ|) of K_ϑ, measured by the largest total-variation distance of the one-site laws, has all its transition probabilities larger than ϑ/(2|Σ|), and for every such K the set {n : V_n(K) > 1/4} is the set of programs that never halt. This set is the same on the whole ball, it is Π^0_1-complete, and it is not decidable even relative to K unless K computes the halting problem.
- **Theorem C (an open quantum system: the halting half under every small drift deviation).** The quantum material L_0 of Section 9 is a translation-invariant, finite-range Lindbladian on Z^4 whose sites carry a letter of the tiling alphabet and a kill bit; K_0 is the projector onto kill bit 1 at the origin. For a translation-invariant finite-range Lindbladian L, the plane-ordered states are the stationary translation-invariant states whose computational-basis statistics have, almost surely, a letter of frequency at least 1 − γ and kill bits of frequency at most γ in every voting plane, and V_n(L) is the supremum over them of the probability that the readout shows a at the origin and b at distance 4^n. For every γ in (0, γ_*], every such L with the site space of L_0 and ‖L^*(K_0) − L_0^*(K_0)‖ < 3/4 − 2γ, and every program n that halts, V_n(L) ≤ 1/8 + 2γ < 3/16. Coherent, multi-site and non-additive perturbations are included, and some bound on the deviation is necessary (Remark 9.6).
- **Theorem D (an open quantum system: both halves on a ball of single-site perturbations), under Hypothesis T.** Assume Hypothesis T, a continuous-time form of Toom's stability theorem, which the paper uses as a hypothesis (Section 9). For every γ in (0, γ_*] there is ε_1 > 0 such that, for every single-site Lindbladian N of strength at most ε_1, coherent fields, non-monomial jumps and amplitude damping included, and for L the material with N added at every site, V_n(L) ≥ 3/8 for every program n that never halts. So, under Hypothesis T, the set {n : V_n(L) > 1/4} is the set of programs that never halt at every such L. For perturbations that entangle neighbouring sites this half is open (Remark 9.11).
- **The proofs.** Part (b) of Theorem A is elementary and needs only an error below 1/4 (Proposition 5.1): in every such ordered stationary state the field of plane majorities is a tiling or consists of error symbols only. Part (a) uses Toom's stability theorem. The tiling rule comes from the simulation theorem of Durand, Romashchenko and Shen; both imported theorems are stated with their hypotheses in Section 3. Theorem C rests on a stationarity identity for macroscopic observables (Lemma 9.4).
- **The restriction to ordered planes (Section 8).** The restriction is used only for halting programs. For one presentation of the tiling rule, the halting bound fails at the noise-free rule, and at kernels with faults at any rate α in (0, 1), once all invariant stationary states are allowed: these have translation-invariant stationary states in which the probability of reading a at the origin and b at distance 4^n exceeds 3/8 for every n, halting or not (Proposition 8.1); these kernels are not positive-rate. Whether the restriction can be dropped on the ball of Theorem B is open (Remark 8.2). On Z^3 the results hold under a deterministic form of the simulation theorem that is not known to hold in general (Remark 8.3).

## Archive contents

- `paper/` contains the manuscript PDF (`main.pdf`), the LaTeX sources (`main.tex` and the section files it includes), the plain-text abstract (`abstract.txt`), the build script `build.py` and build instructions (`README.txt`).
- The root contains citation metadata, licensing information and `SHA256SUMS`, the SHA-256 digest of every distributed file except the checksum list itself. Verify it from the archive root with `sha256sum -c SHA256SUMS`.

## Build the paper

From `paper/`, with Python 3.8 or later and an existing pdfLaTeX installation:

```sh
python build.py
```

The script runs pdfLaTeX three times in a new temporary directory, stops on any LaTeX warning, undefined reference, or overfull or underfull box, and copies the result to `main.pdf`. Without Python, run three pdfLaTeX passes from `paper/`:

```sh
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
```

MiKTeX users may add `-disable-installer`. No bibliography program, external images or shell escape is required; the figure is drawn with TikZ. [Build instructions](paper/README.txt)

## Changes in version 1.1.0

- Section 9 is new: an open quantum version of the construction, a Lindbladian on Z^4, with Theorems C and D, Hypothesis T and Remark 9.6. Theorem C (the halting half under every small drift deviation) is proved; Theorem D (both halves on a ball of single-site perturbations) assumes Hypothesis T, a continuous-time form of Toom's stability theorem.
- The abstract, the introduction, Table 1, the discussion (now Section 10) and the references are extended accordingly.
- Theorems A and B, their proofs and all other statements of version 1.0.0 are unchanged.

## Note on AI assistance

The language models Claude Opus 5.5, Claude Fable 5.2, GPT-6.2 Sol and GPT-6.2 Astra assisted with this work; the authors take responsibility for every claim (see "How this work was done" in the paper).

## Citation and license

Douglas, Seth, and Nidhal Mghirbi (2026). *Undecidability that survives every small change of the noise: one cellular automaton on Z^4 and an open ball of its noisy versions that all read off the same undecidable set in their ordered stationary states*. Version 1.1.0. Zenodo. https://doi.org/10.5281/zenodo.24775910 (all versions). [Citation metadata](CITATION.cff)

Paper and documentation are licensed under CC BY 4.0; the build script under MIT or Apache-2.0, at your option. [Licensing details](RIGHTS.md)

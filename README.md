# Undecidability that survives every small change of the noise

## One cellular automaton on Z^4 and an open ball of its noisy versions that all read off the same undecidable set in their ordered stationary states

Seth Douglas and Nidhal Mghirbi. Preprint, version 1.0.0, December 2026. [Archive DOI](https://doi.org/10.5281/zenodo.24775910) (all versions); version 1.0.0: [10.5281/zenodo.24775911](https://doi.org/10.5281/zenodo.24775911).

## Abstract

Is undecidability in physics an artefact of fine-tuning? Known undecidable properties of lattice models hold for engineered interactions, and in one case an arbitrarily small perturbation makes the problem decidable. We show that in noisy dynamics an undecidable family of two-point probabilities can survive every small change of the dynamics. We fix one cellular automaton on the four-dimensional lattice: in each plane of the first two coordinates every site takes the majority of itself and its northern and eastern neighbours, as in Toom's model, and then checks a fixed tiling rule in the other two coordinates, writing an error symbol on a violation. Consider any translation-invariant, finite-range probabilistic cellular automaton that applies this rule with probability at least 1-ε at every site, with errors that may be biased and state-dependent; for small ε these include a total-variation ball of kernels with all transition probabilities positive. Over its stationary translation-invariant states in which one symbol dominates every voting plane, the supremum of the probability of seeing two fixed symbols a and b at distance 4^n along one axis is at least 3/8 if the n-th program never halts and below 3/16 if it halts. So for every such automaton, deciding whether this supremum exceeds 1/4 is equivalent to the halting problem, and no algorithm approximates it within 1/16 for all n: one undecidable set is read off every automaton of the ball, at noise bounded away from zero, from a class of states defined by the dynamics and its voting planes, with no boundary condition or prepared state. The proof combines Toom's stability theorem with the tiling simulation of Durand, Romashchenko and Shen. Whether the restriction to ordered states can be dropped is open.

## Results

- **Theorem A (one material, every nearby kernel, one undecidable family).** There are a finite alphabet Σ with an error symbol, a deterministic cellular automaton S on Z^4 that votes in planes and then checks a tiling, a readout map from Σ to the letters a, b and the error symbol, and a number γ_* > 0 such that, for every tolerance γ in (0, γ_*], some ε_0 > 0 has the following property. Let K be any translation-invariant, finite-range probabilistic cellular automaton that writes the symbol of S with probability at least 1 − ε_0 at every site and in every configuration, and let V_n(K) be the largest probability, over the stationary translation-invariant states of K in which every voting plane has one symbol of density at least 1 − γ, of reading a at the origin and b at distance 4^n along the reading axis. Then V_n(K) ≥ 3/8 if program n never halts, and V_n(K) ≤ 1/8 + 2γ < 3/16 if it halts.
- **Theorem B (an open ball with one undecidable set).** Let K_ϑ apply S and then, independently at each site with probability ϑ ≤ ε_0, replace the symbol by a uniformly random one. Every kernel K within distance ϑ/(2|Σ|) of K_ϑ, measured by the largest total-variation distance of the one-site laws, has all its transition probabilities larger than ϑ/(2|Σ|), and for every such K the set {n : V_n(K) > 1/4} is the set of programs that never halt. This set is the same on the whole ball, it is Π^0_1-complete, and it is not decidable even relative to K unless K computes the halting problem.
- **The proofs.** Part (b) of Theorem A is elementary and needs only an error below 1/4 (Proposition 5.1): in every such ordered stationary state the field of plane majorities is a tiling or consists of error symbols only. Part (a) uses Toom's stability theorem. The tiling rule comes from the simulation theorem of Durand, Romashchenko and Shen; both imported theorems are stated with their hypotheses in Section 3.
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

## Note on AI assistance

The language models Claude Opus 5.5, Claude Fable 5.2, GPT-6.2 Sol and GPT-6.2 Astra assisted with this work; the authors take responsibility for every claim (see "How this work was done" in the paper).

## Citation and license

Douglas, Seth, and Nidhal Mghirbi (2026). *Undecidability that survives every small change of the noise: one cellular automaton on Z^4 and an open ball of its noisy versions that all read off the same undecidable set in their ordered stationary states*. Version 1.0.0. Zenodo. https://doi.org/10.5281/zenodo.24775911. [Citation metadata](CITATION.cff)

Paper and documentation are licensed under CC BY 4.0; the build script under MIT or Apache-2.0, at your option. [Licensing details](RIGHTS.md)

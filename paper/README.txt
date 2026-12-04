Undecidability that survives every small change of the noise
One cellular automaton on Z^3 and an open ball with the same undecidable
ordered stationary readout; quantum balls with no common range bound at every
support weight |Y|^p with p > 2, and none at p = 2
Seth Douglas and Nidhal Mghirbi
Version 4.0.0, December 2026

Theorem G gives a ball uniform over finite interaction ranges for every power
p > 2. At p = 2 every ball contains classical resets with zero readout at all
distances. The same construction works below two. Theorem 9.25, Proposition
9.26 and Corollary 9.27 give the full theorem, endpoint proof and unweighted
fixed-range lower bound. Theorem D supplies the native records. Theorem F in
full retains its quasi-local extension at its exponential weight.

Build from this directory with an existing pdfLaTeX installation:
python build.py
The script runs pdflatex three times in a new temporary directory, fails on any
LaTeX warning, undefined reference or overfull or underfull box, and copies the
result to main.pdf. Without Python, run three times:
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
No bibliography processor, shell escape, or package installation is required.

main.pdf is the built paper; main.tex and the section files it includes form
the complete source. abstract-text.tex is the LaTeX abstract and abstract.txt
its plain-text form.

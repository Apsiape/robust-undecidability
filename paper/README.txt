Undecidability that survives every small change of the noise
One cellular automaton on Z^3 and an open ball with the same undecidable
ordered stationary readout; quantum balls with fixed range, and with no common
range bound under one exponential weight in support size
Seth Douglas and Nidhal Mghirbi
Version 3.0.0, December 2026

Theorem D gives the fixed-range ball about the original generator. Theorem F
gives a ball with no common range bound for one exponential weight in support
size, with a quasi-local extension. Classical cross resets obstruct every
polynomial weight below quadratic and give a quadratic fixed-range ceiling.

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

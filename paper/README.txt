Undecidability that survives every small change of the noise
One cellular automaton on Z^3 and an open ball of its noisy versions that all
read off the same undecidable set in their ordered stationary states, with an
open quantum version
Seth Douglas and Nidhal Mghirbi
Version 2.0.0, December 2026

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

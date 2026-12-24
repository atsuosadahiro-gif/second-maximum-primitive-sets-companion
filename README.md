# The second maximum for primitive sets with additive relations and no doublings

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Verification package v1.0.0 · 24 December 2026

[Hexagon preprint 2612.07011v1](https://hexagonmath.org/2612.07011v1). The source matches the submitted main.tex. The PDF is the local build. The verification files are distributed separately from the preprint.

## Reproduce the checks

Run `sha256sum -c SHA256SUMS` in the extracted ZIP directory before starting.

- main.tex and main.pdf are the English manuscript. Run pdflatex main.tex twice with a current TeX Live installation including Latin Modern and microtype.
- checks contains the finite tests. From this directory run bash checks/reproduce.sh with Bash, Python 3.10 or later and g++ with C++17. Use the normal Python interpreter with assertions enabled. No third-party Python packages are needed. The bounded search may take several minutes.
- verification.log records the main checks. The order-six and order-seven table was also regenerated with small.py and compared with sets.csv. That comparison is included in the script.
- cert.py checks the initial Gram configurations. check183.py checks the difference cases. check184.py and chain.py check the recurrence and the two closures. base.py supplies shared integer routines. audit.py provides a second implementation of local tests at a stronger cutoff.
- alt.cpp produces the order-eight sets and searches the constrained predecessors of order nine. The reference table is alt.csv and the traversal counts are in alt.log. check181.py checks the extensions and the small-order conclusions.
- The mathematical dependencies include the first-maximum theorem and reductions in reference [3]. The companion paper is available at https://hexagonmath.org/2612.06973v1. There is no claim of independent validation.
- minors.py reconstructs the primitive vectors by cofactor expansion on the additive rows. It includes a case outside the second-maximum cutoff that attains the third distinct value.
- To compare a fresh run with the included transcript, run bash checks/reproduce.sh > fresh.log and then cmp fresh.log verification.log from the root of the extracted archive.

## Attribution

ChatGPT generated the arguments, text and verification programs under the author’s direction. These finite checks do not establish the general proof independently. See the disclosure in the manuscript.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.

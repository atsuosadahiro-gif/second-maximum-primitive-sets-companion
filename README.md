# The second maximum for primitive sets with additive relations and no doublings

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · UNIT P3 · Verification package v2.0.0 · 27 December 2026

[Hexagon 2612.07011v2](https://hexagonmath.org/2612.07011v2) · [Previous release](https://github.com/atsuosadahiro-gif/second-maximum-primitive-sets-companion/releases/tag/v1.0.0)

Revised the determinant reductions using the first maximum after deletion. Distinguished proper deletions from exhaustive paths and provided the sharp bound for multiply represented maxima. The second maximum and equality cases are unchanged.

The three revised papers are available at [P2 v2](https://hexagonmath.org/2612.06973v2) · [P3 v2](https://hexagonmath.org/2612.07011v2) · [P4 v2](https://hexagonmath.org/2612.07059v2). The submitted main.tex and ancillary script are unchanged, including references to earlier editions. The replay uses an identical copy of the ancillary script at `checks/revision.py`.

## Reproduction

Use Python 3.10 or later with assertions enabled and Bash on Linux. No Python packages are required. The full run also needs g++ with C++17 and an executable temporary directory. From the extracted folder run one of the following commands.

- `bash replay.sh` verifies the manifest, runs every calculation including the two bounded searches, and compares the transcript. Allow several minutes.
- `bash replay.sh quick` verifies the manifest and uses the archived order-eight list and empty order-nine hit list. It repeats the other checks, including candidate extensions, but does not rerun the C++ searches.

The checks directory contains the following material.

- revision.py and revision.csv give exact rational bounds for the revised proof. cert.py checks the Gram configurations. check183.py and check184.py cover the difference and recurrence cases. audit.py repeats the local tests at the stronger cutoff. minors.py reconstructs primitive vectors by cofactors.
- small.py enumerates orders six and seven. alt.cpp searches all admissible sets of order eight and the restricted order-nine predecessors, with results in alt.csv and counts in alt.log. check181.py tests the extensions and order-specific conclusions.
- verification.log in the parent folder records the full run. Build main.tex with two passes of pdflatex -no-shell-escape -halt-on-error main.tex using TeX Live with Latin Modern and microtype. No external figures or bibliography are needed.

The manuscript and checks were generated with substantial ChatGPT assistance under the author's direction. The computations validate finite cases, not the general argument. No formal proof or external review is claimed.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.

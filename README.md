# Recovering a Common Priority Order from Partial Arbiter Observations

Jiajun Xie

## This preprint has not been peer reviewed. 本预印本未经同行审阅。

[Read the preprint (PDF)](manuscript.pdf)

Several arbiters may report partial information about which enabled request came first or last. This paper asks whether one enable assignment and one priority order explain all the observed bits, and how to recover such an assignment and order.

**Keywords**  Constraint propagation, monotone circuits, parameterized algorithms, priority orders, witness recovery

## Rebuild the manuscript

The [LaTeX source](main.tex) uses the standard single-column `article` class. The four numerical tables read their rows from [measurements.tex](measurements.tex). With pdfLaTeX, Latin Modern, the AMS packages, TikZ, geometry, booktabs, caption and hyperref installed, run the following command three times from this directory to resolve the cross-references.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -jobname=manuscript main.tex
```

## Reproduce the tables and check the witnesses

Extract [replication.zip](replication.zip) into a separate directory. With Python 3.10 or later, run these commands from the extracted directory.

```sh
python -B -X utf8 replay.py --tables measurements.tex
python -B -X utf8 check_appendix.py
```

The first script checks the opening example and the hardware traces and regenerates the 24 rows of Tables 1–4. Compare its output file with the `measurements.tex` beside the manuscript source. The second checks the accepting paths and recovered witnesses in Appendix A against exhaustive orders on four small networks. The supplement's `README.txt` describes the benchmark inputs, measurement conditions and third-party sources.

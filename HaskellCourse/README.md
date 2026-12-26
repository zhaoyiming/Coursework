# Discrete mathematics · Haskell and Python

**English** · [简体中文](README_zh.md)

Exercises from *Discrete Mathematics Using a Computer*, plus a Python implementation of the EL description logic.

| Topic | Source | Language |
| --- | --- | --- |
| Tableau satisfiability | [SATbytableau.hs](SATbytableau.hs) | Haskell |
| Distributivity and De Morgan’s laws | [distributes&demorgan.hs](distributes&demorgan.hs) | Haskell |
| Rational numbers and sets | [rationalnset.hs](rationalnset.hs) | Haskell |
| EL concepts and axioms | [EL.py](EL.py) | Python |

## Try the tableau solver

The interactive entry point uses GHC, Haskeline and Parsec. From the repository root, run

```bash
runghc SATbytableau.hs
```

The Python exercise is independent. Read [EL.py](EL.py) for examples of existential restrictions and conjunctions.

For a GHC 9.x toolchain, use `ghc --version`, `ghc-pkg latest haskeline` and `ghc-pkg latest parsec` to check the prerequisites. Run `ghc -fno-code SATbytableau.hs` to type-check without building an executable.

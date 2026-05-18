# Multinomial Logistic Regression — Theoretical Assessment

A short technical document providing a mathematical analysis of the multinomial logistic regression model: why minimizing its objective function is reasonable, what properties make it convenient, and how to address overfitting.

## Contents

The document is structured in four sections plus an appendix:

1. **Alternative form of J(W)** — rewrites the objective from product to sum form via logarithms, introducing the cross-entropy cost function.
2. **Reasonableness of minimising J(W)** — shows that minimizing J is equivalent to maximizing the likelihood of the training data, with both probabilistic and non-probabilistic interpretations.
3. **Advantages of J(W)** — the probabilities p_nc have a proper conditional class interpretation (via softmax), and J is smooth and convex, guaranteeing a unique global minimum and efficient numerical optimization.
4. **Limitations and regularization** — discusses overfitting when high-degree interaction terms are included, and analyzes L₀, L₁, and L₂ regularization as remedies.
5. **Appendix** — derives the model probabilities from a log-odds linearity assumption.

## Project Structure

```
.
├── document.tex          # Main LaTeX source
├── document.pdf          # Compiled output
├── preambles/
│   ├── packages.tex      # LaTeX package imports
│   ├── aliases.tex       # Custom mathematical commands
│   └── draft.tex         # Debugging utilities
└── figures/
    ├── plot_exp.pdf       # Plot of f(x) = eˣ
    ├── plot_log.pdf       # Plot of f(x) = −log(x)
    └── plots.nb           # Mathematica source for figures
```

## Requirements

- A LaTeX distribution (e.g. TeX Live, MiKTeX)
- Wolfram Mathematica (only needed to regenerate figures from `plots.nb`)

## Compiling

```bash
pdflatex document.tex
```

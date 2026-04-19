# Differential Calculus Explorer

An interactive tour of single-variable differential calculus — from epsilon–delta limits to tangent lines and concavity.

### [Launch App](https://brendanjameslynskey.github.io/Differential_Calculus_Explorer/)

---

## What is this?

A single-page interactive tool for visualising the core ideas of differential calculus in one variable. Six sections, each with their own live Plotly chart and controls: adjust sliders and pick examples to see the definitions in action.

## Sections

| # | Topic | What you can do |
|---|-------|-----------------|
| **1** | **Limits** | Pick a function, drag the ε slider, watch the δ-strip that satisfies the epsilon–delta definition |
| **2** | **The derivative as a limit** | Slide h from big to tiny; the secant line rotates onto the tangent and the slope converges to f'(a) |
| **3** | **Rules of differentiation** | Sum, product, quotient and chain rule — f and f' overlaid in contrasting colours |
| **4** | **L'Hôpital's rule** | Compare the original ratio with the ratio of derivatives near an indeterminate point |
| **5** | **Extrema and concavity** | Critical points in red, inflection points in orange, shaded rising/falling regions |
| **6** | **Differentials and linearisation** | Tangent-line approximation with a live error plot |

## Features

- **Six interactive sections** on one scrollable page with sticky tab navigation
- **Real-time Plotly visualisations** — pan, zoom, hover tooltips
- **KaTeX-rendered mathematics** for crisp formulas
- **Dark theme** UI, fully responsive
- **Pure HTML/CSS/JS** — no build step

## Built with

- [Plotly.js](https://plotly.com/javascript/) for interactive plotting
- [KaTeX](https://katex.org/) for mathematical typesetting
- Vanilla HTML/CSS/JS — no build step, no dependencies to install

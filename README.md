# 🧪 Chemistry Titration Curves

> Modelling **acid–base titrations** in Python and plotting the pH curve as titrant is added — for the three classic cases: strong+strong, weak acid + strong base, and weak base + strong acid. Built to visualise the **pH topic in G.C.E. Advanced Level Chemistry**.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C) ![Topic](https://img.shields.io/badge/G.C.E._A%2FL-Chemistry_·_pH-8A1538)

A small chemistry/maths project from my **G.C.E. A/L Chemistry** days: instead of just memorising the shapes of titration curves for the pH topic, I computed the pH step by step as one solution is titrated into another and drew the curves myself — including the sharp jump around the equivalence point.

## The notebooks

| Notebook | Case | Curve |
|---|---|---|
| [`Strong acid + Strong base .ipynb`](Strong%20acid%20+%20Strong%20base%20.ipynb) | Strong acid titrated with strong base | ![SA+SB](SA%20+%20SB.png) |
| [`powerful-base-weak-acid.ipynb`](powerful-base-weak-acid.ipynb) | Weak acid (HA) titrated with strong base (NaOH) | ![HA+NaOH](HA+NaOH.png) |
| [`powerful-acid-weak-base.ipynb`](powerful-acid-weak-base.ipynb) | Weak base (BOH) titrated with strong acid (HCl) | ![BOH+HCl](BOH+HCl.png) |

## How it works

Each notebook builds the titration curve numerically:

- Steps through added titrant volume.
- At each step works out whether the mixture is in excess acid, excess base, or near the equivalence point, and computes the **pH** accordingly (using the relevant equilibrium — strong-ion balance, or `Ka`/`Kb` for the weak partner).
- Plots **pH vs. volume added** with Matplotlib and saves the figure as a PNG.

## Running it

```bash
pip install matplotlib numpy
jupyter notebook
```

Open any notebook and run all cells to reproduce its curve.

---

<sub>A for-fun project turning G.C.E. A/L Chemistry titration theory into code and plots.</sub>

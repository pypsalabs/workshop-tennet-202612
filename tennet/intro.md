# PyPSA Workshop TenneT

**8–9 December 2026**<br>
**TenneT · Bayreuth · Germany**<br>
*In-house training for [TenneT](https://www.tennet.eu/).*

![A small PyPSA network built, optimised, and explored in Python.](pypsa-terminal.png)

---

## Course outline

This two-day workshop introduces [PyPSA](https://docs.pypsa.org/), an
open-source Python package for energy system modelling and energy infrastructure
planning. It also explores [PyPSA-Eur](https://pypsa-eur.readthedocs.io/), a
European energy system model and data pipeline maintained at TU Berlin.


### What you will learn

- **PyPSA fundamentals:** components and data structures, and how PyPSA formulates optimisation problems
- **Dispatch, plots and statistics:** dispatch problems, custom constraints, plotting, statistics module
- **Capacity expansion and sector coupling:** investment planning across electricity, hydrogen and heat sectors
- **Stochastic and risk-averse optimisation:** planning under uncertainty and managing risk with CVaR
- **PyPSA-Eur:** a tour of the European energy system model, its workflow and data pipeline
- **AI for energy system modelling:** tools, tips and experience

## Proposed agenda

The topics below are a suggestion, and the timetable is preliminary.

:::{div}
:class: workshop-agenda-day

### Day 1 — Tuesday, 8 December 2026

| Time | Session |
|---|---|
| 09:00–09:45 | **[Introduction to the PyPSA ecosystem](pypsa-ecosystem.md)** |
| 09:45–10:00 | *Break* |
| 10:00–11:00 | **[Introduction: PyPSA & linopy](01-pypsa-intro.ipynb)** |
| 11:00–11:15 | *Break* |
| 11:15–12:20 | **[Modelling with PyPSA: Dispatch problems, Plots & Statistics](02-pypsa-dispatch-problems.ipynb)** |
| 12:20–13:00 | *Lunch* |
| 13:00–14:15 | **[Modelling with PyPSA: Expansion Planning & Sector Coupling](03-pypsa-sectors-expansion.ipynb)** |
| 14:15–14:30 | *Break* |
| 14:30–15:45 | **[Modelling with PyPSA: Stochastic & Risk-Averse Optimization](04-pypsa-stochastic.ipynb)** |
| 15:45–16:00 | *Break* |
| 16:00–17:00 | **Q&A and free discussion** |

:::

:::{div}
:class: workshop-agenda-day

### Day 2 — Wednesday, 9 December 2026

| Time | Session |
|---|---|
| 09:00–10:30 | **[PyPSA-Eur: model workflow and data pipeline](pypsa-eur-model.md)** |
| 10:30–10:45 | *Break* |
| 10:45–11:45 | **[Other topics suggested by the TenneT team](other-topics.md)** |
| 11:45–12:00 | *Break* |
| 12:00–13:00 | **[AI for energy system modelling: tools, tips and experience](pypsa-ai.md)** |
| 13:00–13:45 | *Lunch* |
| From 13:45 | **Open-end Q&A and free discussion** |

:::

## Instructor

[Dr. Iegor Riepin](https://iriepin.com/) is a postdoctoral researcher at the
[Department of Digital Transformation in Energy Systems](https://www.tu.berlin/en/ensys)
at [Technische Universität Berlin](https://www.tu.berlin/en). Iegor's research focuses on identifying cost-effective pathways to climate neutrality, leveraging energy modelling to inform policy and public discourse.

Iegor is also a co-founder of [PyPSA Labs](https://pypsalabs.org/).



## Technical setup

### Workshop JupyterHub (recommended)

Run everything in your browser with all packages pre-installed, on the workshop JupyterHub:

1. Open the hub your presenter assigns you: [workshop1.pypsalabs.org](https://workshop1.pypsalabs.org) or [workshop2.pypsalabs.org](https://workshop2.pypsalabs.org).
2. Log in with any username you like and the **workshop password** shown by the presenter.
3. The workshop notebooks are already in your workspace. Open `01-pypsa-intro.ipynb` to begin.

Your files are saved between the two workshop days. Use the same hub and the same username on both days.

### Google Colab (fallback)

No hub access? You can also run the notebooks in [Google Colab](https://colab.research.google.com/): on any notebook page, click **🚀 Open this notebook in Google Colab** (a Google account is required). On Colab you install the packages yourself, as noted at the top of each notebook.

### Local installation

If you prefer to run the notebooks on your own computer, follow the instructions on the next page. You will need to install `pixi`, which sets up Python and all required packages for you.

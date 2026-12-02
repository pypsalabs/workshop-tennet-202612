# Other topics suggested by the TenneT team

## FBMC

PyPSA examples:

- [Flow-Based Market Coupling](https://docs.pypsa.org/latest/examples/fbmc-simple-example/) clears a three-zone market against a given flow-based domain. It covers net positions, zonal prices, CNEC shadow prices and external borders (standard vs. advanced hybrid coupling).
- [Calculating Flow-Based Domains](https://docs.pypsa.org/latest/examples/fbmc-building-domain/) derives the domain from a nodal network: nodal PTDFs, generation shift keys, zonal PTDFs, CNEC selection, remaining available margins and N-1 contingencies.

PyPSA user guide:

- [Flow-Based Market Coupling](https://docs.pypsa.org/latest/user-guide/optimization/global-constraints/#flow-based-market-coupling) gives the mathematical formulation, including HVDC corridors (advanced hybrid coupling and evolved flow-based).
- [Flow-Based Domain](https://docs.pypsa.org/latest/user-guide/components/global-constraints/#flow-based-domain) describes the data layout: static or time-varying zonal PTDFs and RAMs, and [several domains side by side](https://docs.pypsa.org/latest/user-guide/components/global-constraints/#several-domains-side-by-side) (e.g. Core and Nordic).

Good to know:

- The built-in global constraint type `flow_based` and `n.c.global_constraints.add_flow_based(zonal_ptdf, ram)` are part of the development version of PyPSA and not yet released. With released versions, the domain is added as a custom `linopy` constraint, as in Part 2 of the first example.
- PyPSA takes the domain as input. It can be a published domain or one computed from a nodal model with `calculate_PTDF()` and `calculate_BODF()`, as in the second example.
- PyPSA-Eur has no flow-based option. It offers a nodal network with linearised power flow (default) or a zonal transport model with net transfer capacities from the TYNDP reference grid ([`electricity: base_network: tyndp`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#electricity_cf)). Networks can also be clustered to bidding zones ([`clustering: administrative: level: bz`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#clustering_cf)).

## Consideration of several weather years

PyPSA-Eur configuration:

- The weather year is set in two places that must match: [`snapshots`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#snapshots_cf) defines the modelled hours, and [`atlite: default_cutout`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#atlite_cf) names the weather data that covers them. Both accept lists, so one model can span several consecutive or non-consecutive weather years.
- [Weather Data](https://pypsa-eur.readthedocs.io/en/latest/data-cutouts/) lists the pre-built cutouts: 13 weather years between 1995 and 2025.
- [`run: scenarios`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#run_cf) runs one model per weather year side by side, each with its own `snapshots` and cutout.

PyPSA:

- [Stochastic Optimization](https://docs.pypsa.org/latest/user-guide/optimization/stochastic/) can treat weather years as scenarios with probabilities: one investment decision, separate operation in each weather year. See the [example](https://docs.pypsa.org/latest/examples/stochastic-optimization/) and the [stochastic notebook](04-pypsa-stochastic.ipynb) of this workshop.
- [Network Collection](https://docs.pypsa.org/latest/user-guide/collection/) compares several solved networks, e.g. one per weather year, with joint statistics and plots.
- [Time Series Aggregation](https://docs.pypsa.org/latest/examples/time-series-aggregation/) compares ways to reduce the number of time steps, which helps to keep multi-year models solvable. PyPSA-Eur exposes them in [`clustering: temporal`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#clustering_cf).

Good to know:

- Several weather years can be considered in different ways, for example: one model per year (a sensitivity analysis with different capacities per year), one model spanning all years (one set of capacities) or a stochastic model (one set of capacities that minimises investment cost plus the expected operating cost across weather years).

Example study with PyPSA-Eur:

:::{figure} weather-years-system-cost.png
:alt: Stacked bars of total system cost by technology, one bar per weather year, sorted from the cheapest to the most expensive year.

Total system cost by technology for each weather year, sorted from the cheapest to the most expensive year. Source: Gøtske et al. (2024), [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
:::

Gøtske, E. K., Andresen, G. B., Neumann, F., & Victoria, M. (2024). [Designing a sector-coupled European energy system robust to 60 years of historical weather data](https://doi.org/10.1038/s41467-024-54853-3). Nature Communications, 15, 10680.

This study examines how 60 years of historical weather data impacts the design of Europe's future sector-coupled energy system. Findings reveal that robust system designs, capable of withstanding compound weather events, require strategic backup generation and transmission infrastructure.

## Robust optimisation and resilience

PyPSA, planning under uncertainty:

- [Stochastic Optimization](https://docs.pypsa.org/latest/user-guide/optimization/stochastic/) finds one set of capacities that performs well across several scenarios, e.g. fuel prices, weather years or outages. It was introduced with the pull request [New Optimization Module & Stochastic Networks](https://github.com/PyPSA/PyPSA/pull/1154).
- [Risk Preferences with CVaR](https://docs.pypsa.org/latest/user-guide/optimization/stochastic/#risk-preferences-with-conditional-value-at-risk-cvar) adds risk aversion with `n.set_risk_preference(alpha, omega)`. The plan then hedges against the most expensive scenarios, up to the single worst case. It was introduced with the pull request [Add risk-averse optimization](https://github.com/PyPSA/PyPSA/pull/1345). Both topics are covered in the [stochastic notebook](04-pypsa-stochastic.ipynb) of this workshop.
- [Modelling to Generate Alternatives](https://docs.pypsa.org/latest/user-guide/optimization/modelling-to-generate-alternatives/) explores system designs that cost only slightly more than the optimum. See the examples on [alternatives](https://docs.pypsa.org/latest/examples/mga/) and [near-optimal spaces](https://docs.pypsa.org/latest/examples/near-opt-space/).

RESILIENT project:

- [RESILIENT](https://resilient-project.github.io/) developed open-source methods for energy infrastructure planning under uncertainty. The website collects its research papers, case studies and code contributions to PyPSA and PyPSA-Eur.
- [RESILIENT Final Workshop](https://resilient-project.github.io/final-workshop/): Planning Europe's Energy Infrastructure under Uncertainty (20 November 2026, Berlin).

On adaptive robust optimisation:

:::{figure} cost-of-self-sufficiency.png
:alt: Overview of an adaptive robust optimisation model. Capacity is invested first, an adversary then picks the worst transmission outage window, and dispatch adapts. Further panels show regions operating as islands during the outage, the column-and-constraint generation algorithm and the case study for Germany.

Adaptive robust optimisation with a transmission blackout as the uncertainty: capacity is invested first, the worst outage window is found within the model, and dispatch adapts. Source: Xiong, Riepin and Brown (2026).
:::

[The cost of self-sufficiency: Robust energy system planning under prolonged transmission blackouts](https://github.com/resilient-project/project-material/blob/824db1b733fa5d6cd11deb15bef31d18da6ef95f/slides/20261021_ecemp_2026_resilient_islands.pdf): slides by Bobby Xiong, Iegor Riepin and Tom Brown, presented at ECEMP 2026 (ongoing work).

:::{figure} adaptive-robust-optimisation.png
:alt: Nested optimisation problem with three levels. The outer level minimises investment costs, the middle level maximises over the uncertain parameters, and the inner level minimises operating costs.

Structure of an adaptive robust optimisation problem: investment decisions `x`, the worst-case realisation of the uncertain parameters `u` within the uncertainty set `U`, and operational decisions `y`. Source: Riepin et al. (2022).
:::

Riepin, I., Schmidt, M., Baringo, L., & Müsgens, F. (2022). [Adaptive robust optimization for European strategic gas infrastructure planning](https://iriepin.com/publication/p_2021_oo_arogas/). Applied Energy, 324, 119686.

On near-optimal spaces:

:::{figure} near-optimal-graphical-abstract.jpg
:alt: Contour plot of near-optimal onshore wind capacity against the system cost addition relative to least-cost solutions, with shaded quantiles for cost uncertainty.
:width: 70%

Graphical abstract: ranges of near-optimal onshore wind capacity against the system cost addition relative to least-cost solutions, with quantiles for technology cost uncertainty. Source: Neumann and Brown (2023), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
:::

Neumann, F., & Brown, T. (2023). [Broad ranges of investment configurations for renewable power systems, robust to cost uncertainty and near-optimality](https://doi.org/10.1016/j.isci.2023.106702). iScience, 26, 106702.

There exists a wide spectrum of cost-effective renewable electricity system designs that are robust to uncertain technology cost projections.

## Modelling higher spatial granularity (~40 nodes instead of ~5 for Germany)

## Overview of major developments that were added to PyPSA in the last 2-3 years

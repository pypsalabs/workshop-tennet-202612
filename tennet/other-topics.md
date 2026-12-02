# Other topics suggested by the TenneT team

::::{div}
:class: workshop-topics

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

## Robust optimization, also in the context of resilience

## Modelling higher spatial granularity (~40 nodes instead of ~5 for Germany)

## Overview of major developments that were added to PyPSA in the last 2-3 years

::::

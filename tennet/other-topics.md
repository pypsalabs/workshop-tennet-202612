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

:::{figure} time-series-aggregation.png
:alt: Multi-panel comparison of segmentation and averaging against an hourly sector-coupled model: system cost, solving time and memory by aggregation level, cost and capacity differences by technology, storage filling levels, and electricity balances in a winter and a summer week.

Time series aggregation compared with an hourly sector-coupled model. Figure credit [fneum](https://github.com/fneum).
:::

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

## Spatial resolution and network clustering

PyPSA-Eur configuration:

- [`clustering: cluster_network`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#clustering_cf) sets the number of nodes (`n_clusters`) and the algorithm. `kmeans` (default) groups substations by location, weighted by load. `hac` (hierarchical agglomerative clustering) groups connected substations with similar wind and solar conditions. The [rule documentation](https://pypsa-eur.readthedocs.io/en/latest/rules/grid/#cluster_network) shows example networks with 37 to 512 nodes.
- [`clustering: focus_weights`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#clustering_cf) controls how the nodes are split between countries. By default, the split follows each country's share of load. With `DE: 0.8`, Germany receives 80% of all nodes.
- [`clustering: mode: administrative`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#clustering_cf) clusters to administrative regions: countries (`level: 0`) or NUTS1 to NUTS3. The level can differ by country. For example, `level: 0` with `countries: {DE: 2}` keeps one node per country and resolves Germany into its 38 NUTS2 regions. It was introduced with the pull request [Cluster network by shapes (NUTS0, NUTS1, NUTS2, NUTS3, and ADM1)](https://github.com/PyPSA/pypsa-eur/pull/1502).
- The level can also differ within a country: `countries: {DE: 1, DEA: 3}` resolves North Rhine-Westphalia at NUTS3 and the rest of Germany at NUTS1. See the pull requests [Allow subregional NUTS selection](https://github.com/PyPSA/pypsa-eur/pull/2146) (with example map) and [allow subregional NUTS levels in administrative clustering](https://github.com/PyPSA/pypsa-eur/pull/2320).
- [`clustering: administrative: level: bz`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#clustering_cf) clusters to bidding zones. It was introduced with the pull request [Bidding zones representation + custom busmap](https://github.com/PyPSA/pypsa-eur/pull/1578).
- [`clustering: mode: custom_busshapes`](https://pypsa-eur.readthedocs.io/en/latest/configuration/#clustering_cf) clusters to user-defined regions from a GeoJSON file, e.g. TSO control areas.

Studies on spatial resolution:

- Frysztacki, M. M., Hörsch, J., Hagenmeyer, V., & Brown, T. (2021). [The strong effect of network resolution on electricity system models with high shares of wind and solar](https://doi.org/10.1016/j.apenergy.2021.116726). Applied Energy, 291, 116726. Between 37 and 1024 nodes, two effects compete: better siting of wind and solar lowers system costs by up to 10%, while grid bottlenecks raise them by up to 23%.
- Frysztacki, M. M., Recht, G., & Brown, T. (2022). [A comparison of clustering methods for the spatial reduction of renewable electricity optimisation models of Europe](https://doi.org/10.1186/s42162-022-00187-7). Energy Informatics, 5, 4. All tested methods perform better than clustering by country borders, and hierarchical clustering gives better estimates than k-means on network coordinates.
- Frysztacki, M. M., Hagenmeyer, V., & Brown, T. (2023). [Inverse methods: How feasible are spatially low-resolved capacity expansion modelling results when disaggregated at high spatial resolution?](https://doi.org/10.1016/j.energy.2023.128133). Energy, 281, 128133. When results from models of Europe with 100 to 200 regions are disaggregated and operated at high resolution, 3% to 7% of load is shed.

## PyPSA roadmap and recent developments

Roadmap:

- [PyPSA Roadmap](https://pypsa.org/roadmap) lists the planned features and a timeline of shipped features back to the first commit in 2015.
- [PyPSA - Roadmap](https://github.com/orgs/PyPSA/projects/15) is the project board on GitHub. It tracks the issues and pull requests behind the roadmap with their status and priority.
- [PyPSA User Survey 2026](https://pypsa.org/survey) helps to decide what is built next. It is open until 20 December 2026.

Release notes:

- [PyPSA Release Notes](https://docs.pypsa.org/latest/release-notes/) list all changes by version.
- [What's new in PyPSA v1.0](https://docs.pypsa.org/latest/user-guide/v1-guide/) summarises the first stable release.
- [PyPSA-Eur Release Notes](https://pypsa-eur.readthedocs.io/en/latest/release_notes/) list all changes to the European model.

:::{iframe} ../pypsa-slides.pdf
:width: 100%
:title: PyPSA roadmap and recent developments slides

Slide deck credit [fneum](https://github.com/fneum)
:::

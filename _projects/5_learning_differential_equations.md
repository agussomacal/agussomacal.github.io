---
layout: page
title: Learning differential equations from data
description: Discovering dynamical systems when some variables are not observed.
importance: 5
category: research
github: https://github.com/agussomacal/L-ODEfind
related_publications: true
---

An extension of SINDy that learns systems of differential equations when some variables are hidden, by regressing a higher order
time derivative of an observed variable onto a dictionary that includes its lower order derivatives. Tested on synthetic data and on
temperature time series from RTE, it gives high quality short-term forecasts and is orders of magnitude faster than competing methods
{% cite somacalUncoveringDifferentialEquations2022 %}. Related work on the same data: clustering of high dimensional meteorological
scenarios {% cite barreraClusteringHighDimensional2021 %}.

Code: [L-ODEfind](https://github.com/agussomacal/L-ODEfind).

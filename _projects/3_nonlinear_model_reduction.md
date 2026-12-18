---
layout: page
title: Nonlinear model reduction
description: Reduced models for parametric PDEs beyond linear spaces, for forward simulation and inverse problems.
importance: 3
category: research
github: https://github.com/agussomacal/NonLinearRBA4PDEs
related_publications: true
---

Linear model reduction methods (POD, reduced basis) are very effective when the solution family has fast-decaying Kolmogorov widths,
but fail for problems such as transport equations with parameter-dependent shocks. This was the topic of my PhD thesis
{% cite somacalModelReduction2024 %}: nonlinear reconstructions from the first coordinates of a linear reduced model
{% cite cohenNonlinearCompressiveReduced2023 %}, and reduced models for elliptic problems with arbitrarily high contrast diffusion
coefficients, with error estimates independent of the contrast level {% cite cohenReducedOrderModeling2023 %}.

Code: [NonLinearRBA4PDEs](https://github.com/agussomacal/NonLinearRBA4PDEs) · [ROMHighContrast](https://github.com/agussomacal/ROMHighContrast).

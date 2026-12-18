---
title: "Natural gradient descent with momentum"
date: 2026-01-13
date_precision: day # day, month or year: how much of the date the talks page shows
type: "Seminar"
event: "Séminaire de mathématiques appliquées, Laboratoire de Mathématiques Jean Leray"
event_url: "https://www.math.sciences.univ-nantes.fr/exposes/993686"
location: "Nantes, France"
slides: "https://github.com/agussomacal/presentations/blob/main/2026%20-%2001%20-%20Nantes%20-%20MomentumNGD/SomacalNantesSeminar.pdf"
coauthors: "Anthony Nouy, Joel Soffo"
description: "Séminaire de mathématiques appliquées, Laboratoire de Mathématiques Jean Leray · Nantes, France · 13 Jan 2026"
---

Joint work with Anthony Nouy, Joel Soffo.

**Abstract.** Natural gradient descent (NGD) can be seen as a preconditioned update where parameter changes are driven by a functional perspective. In a spirit similar to Newton's method, the NGD update uses, instead of the Hessian, the Gram matrix of the generating system of the tangent space to the approximation manifold at the current iterate, with respect to a suitable metric. Although its assemblage and inversion is prohibitively expensive in the context of large machine learning models, it becomes not only feasible but necessary when we look at scientific machine learning problems using models not requiring as many parameters. Still, both gradient and natural gradient descent will get stuck at any local minima. Furthermore, when the approximation class is a non-linear manifold (i.e. neural networks) or the loss function is other than the L² distance (KL-divergence for a classification problem, PDE residual as in physics informed learning) even the natural gradient might yield non-optimal directions at each step. The talk will focus on how we can tackle these situations by introducing a natural version of classical inertial dynamic methods like Nesterov or heavy-ball.

[Slides (PDF)](https://github.com/agussomacal/presentations/blob/main/2026%20-%2001%20-%20Nantes%20-%20MomentumNGD/SomacalNantesSeminar.pdf) · [Event page](https://www.math.sciences.univ-nantes.fr/exposes/993686)

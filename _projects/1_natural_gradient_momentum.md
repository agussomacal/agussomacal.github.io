---
layout: page
title: Natural gradient descent with momentum
description: Accelerated natural gradient methods for scientific machine learning and physics-informed learning.
importance: 1
category: research
related_publications: true
---

Natural gradient descent (NGD) can be seen as a preconditioned update where parameter changes are driven by a functional perspective:
instead of the Hessian, it uses the Gram matrix of the tangent space to the approximation manifold at the current iterate.
While too expensive for large machine learning models, it becomes feasible — and necessary — for scientific machine learning problems,
such as solving parametric PDEs with physics-informed neural networks, where standard optimizers like Adam or L-BFGS struggle.

Both gradient and natural gradient descent still get stuck in local minima, and for losses other than the L² distance
(e.g. PDE residuals) even the natural gradient may give non-optimal directions.
This project introduces natural versions of classical inertial methods such as Nesterov and heavy-ball momentum. Joint work with Anthony Nouy {% cite nouySomacalMomentumNGD2026 %}.

See the [talks page]({{ '/talks/' | relative_url }}) for slides of recent presentations.

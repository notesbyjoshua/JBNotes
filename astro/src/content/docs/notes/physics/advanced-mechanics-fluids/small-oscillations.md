---
title: "Small Oscillations"
description: "Physics Olympiad notes on finding equilibrium, expanding a potential, checking stability, and calculating small-oscillation frequencies."
sidebar:
  order: 3
---

## Small oscillations and normal modes

Near a stable equilibrium, almost every system behaves like one or more harmonic oscillators.

### Oscillations about equilibrium

Expand the potential about a stable equilibrium $$x_0$$ (where $$V'(x_0)=0$$, $$V''(x_0)>0$$):

$$
V(x)\approx V(x_0)+\tfrac12 V''(x_0)(x-x_0)^2 .
$$

The linear term vanishes by definition of equilibrium, so to leading order the restoring force is Hooke's law with effective stiffness $$k_{\text{eff}}=V''(x_0)$$, giving

$$
\omega=\sqrt{\frac{V''(x_0)}{m}} .
$$

For a general coordinate, replace $$m$$ by the effective inertia multiplying $$\tfrac12\dot q^2$$ in the kinetic energy. This reduces "find the small-oscillation frequency" to two derivatives: locate the minimum, then evaluate the curvature there.

<div class="theorem-box">

**Example.** A particle of mass $$m$$ moves radially in the effective potential

$$
V(x)=\frac{\alpha}{x^2}-\frac{\beta}{x},\qquad \alpha,\beta>0,\ x>0,
$$

the shape that governs orbital radial motion and many central-force problems. Find the equilibrium radius and the frequency of small radial oscillations about it.

First the equilibrium, $$V'(x_0)=0$$:

$$
V'(x)=-\frac{2\alpha}{x^3}+\frac{\beta}{x^2}=0
\quad\Longrightarrow\quad
\frac{\beta}{x^2}=\frac{2\alpha}{x^3}
\quad\Longrightarrow\quad
x_0=\frac{2\alpha}{\beta}.
$$

Now the curvature:

$$
V''(x)=\frac{6\alpha}{x^4}-\frac{2\beta}{x^3}.
$$

Evaluate at $$x_0=2\alpha/\beta$$. Using $$x_0^3=8\alpha^3/\beta^3$$ and $$x_0^4=16\alpha^4/\beta^4$$,

$$
V''(x_0)=\frac{6\alpha\,\beta^4}{16\alpha^4}-\frac{2\beta\,\beta^3}{8\alpha^3}
=\frac{3\beta^4}{8\alpha^3}-\frac{\beta^4}{4\alpha^3}
=\frac{3\beta^4-2\beta^4}{8\alpha^3}
=\frac{\beta^4}{8\alpha^3}>0,
$$

so the equilibrium is stable. The small-oscillation frequency is

$$
\omega=\sqrt{\frac{V''(x_0)}{m}}=\frac{\beta^2}{\sqrt{8m\,\alpha^3}}
=\frac{\beta^2}{2\alpha\sqrt{2m\alpha}} .
$$

Only $$V''$$ at one point was needed; the global shape of the well never entered.

</div>

---

:::equations
| Idea | Equation and conditions |
| --- | --- |
| Equilibrium | $$V'(x_0)=0$$ |
| Quadratic approximation | $$V(x)\approx V(x_0)+\tfrac12V''(x_0)(x-x_0)^2$$ near equilibrium |
| Small-oscillation frequency | $$\omega=\sqrt{V''(x_0)/m_{\rm eff}}$$, $$V''(x_0)>0$$ and positive effective inertia evaluated at equilibrium |
:::

---

[Advanced Mechanics overview](/notes/physics/advanced-mechanics-fluids/advmech/) · [Previous: Central-Force Motion and Orbits](/notes/physics/advanced-mechanics-fluids/central-force-motion/) · [Next: Rigid-Body Dynamics](/notes/physics/advanced-mechanics-fluids/rigid-body-dynamics/)

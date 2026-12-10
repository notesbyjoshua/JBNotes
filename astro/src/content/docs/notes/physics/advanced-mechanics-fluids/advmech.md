---
title: "Advanced Mechanics"
description: "A guide to Physics Olympiad mechanics notes on Lagrangians, central forces, small oscillations, rigid bodies, and non-inertial frames."
sidebar:
  order: 1
---

## Topics

| Page | Main tools |
| --- | --- |
| [Lagrangian Mechanics](/notes/physics/advanced-mechanics-fluids/lagrangian-mechanics/) | Generalized coordinates, Euler–Lagrange equations, cyclic coordinates |
| [Central-Force Motion and Orbits](/notes/physics/advanced-mechanics-fluids/central-force-motion/) | Reduced mass, effective potentials, orbital energy and angular momentum |
| [Small Oscillations](/notes/physics/advanced-mechanics-fluids/small-oscillations/) | Potential curvature, stable equilibrium, effective inertia |
| [Rigid-Body Dynamics](/notes/physics/advanced-mechanics-fluids/rigid-body-dynamics/) | Inertia tensor, principal axes, precession, Euler equations |
| [Non-Inertial Frames and Relative Motion](/notes/physics/advanced-mechanics-fluids/non-inertial-frames/) | Transport theorem, centrifugal and Coriolis forces, effective gravity |

Start with Lagrangian mechanics for constrained motion, then use the other pages as the problem requires. The strategy below compares the methods.

---

## Problem-solving strategy

The hardest part of an advanced-mechanics problem is usually choosing the right framework before any algebra. A decision tree:

:::strategy
1. **Constraints, weird geometry, or you don't want to find constraint forces**: Reach for **Lagrangian mechanics**. Pick generalized coordinates that build the constraints in, write $$L=T-V$$, and *before* expanding the equations look for cyclic coordinates (conserved canonical momenta) and the conserved energy function $$h$$. Half of all "find the equation of motion" and "find the small-oscillation frequency" problems fall to two derivatives this way.
2. **Two bodies under a central force, or motion in a $$1/r$$ potential / $$1/r^2$$ force**: Reduce to a one-body problem with the reduced mass, then use **conservation of $$E$$ and $$L$$**. Read the *qualitative* behavior off the effective potential $$V_{\text{eff}}=L^2/2\mu r^2+V(r)$$ (circular orbit at its minimum, bound motion between turning points), and get *numbers* from vis-viva and Kepler's laws. Do not integrate the trajectory when energy and angular momentum already pin down what you need.
3. **Stable equilibrium — "find the frequency of small oscillations"**: Expand the potential to second order: $$\omega=\sqrt{V''(x_0)/m_{\text{eff}}}$$ for one coordinate. For several coupled coordinates, build the mass and stiffness matrices and solve $$\det(\mathbf K-\omega^2\mathbf M)=0$$ for the **normal modes**; exploit symmetry to guess the mode shapes first. Watch for zero-frequency modes — they signal an unconstrained translation or rotation, not an error.
4. **Spinning, tumbling, or rolling rigid body**: Use $$\vec\tau=d\vec L/dt$$ as a *vector* equation with the inertia tensor. Spin about a principal axis keeps $$\vec L\parallel\vec\omega$$; off-axis spin needs the full tensor and produces bearing torques. For a fast spin under a perpendicular torque, expect **precession** $$\Omega_p=\tau/(L\sin\theta)$$ rather than toppling; for torque-free asymmetric motion, expect **free precession** governed by Euler's equations. Rolling and impact problems usually require the translational law $$\vec F=M\vec a_{\text{cm}}$$ *and* the rotational law together.
5. **Rotating or accelerating frame natural (a turntable, a co-rotating orbit, Earth's surface)**: Move into that frame and add the pseudo-forces. The position-dependent **centrifugal** term acts like a potential and sets the equilibria; the velocity-dependent **Coriolis** term does no work but bends paths and decides stability. Steady rotation often turns a dynamics problem into a *statics* problem under $$\vec g_{\text{eff}}$$.
:::

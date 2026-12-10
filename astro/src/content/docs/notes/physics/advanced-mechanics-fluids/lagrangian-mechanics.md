---
title: "Lagrangian Mechanics"
description: "Physics Olympiad notes on generalized coordinates, Euler–Lagrange equations, constrained motion, cyclic coordinates, and conservation laws."
sidebar:
  order: 1
---

## Lagrangian mechanics

Newton's laws are written in terms of forces and vectors. For systems with constraints — a bead on a wire, a pendulum, a rolling disk — forces of constraint are unknown and annoying: you must introduce a normal force or tension, solve for it, and then discard it. The **Lagrangian** formulation sidesteps all of that by working with **energy** and a set of *freely chosen* coordinates.

### Generalized coordinates and degrees of freedom

A system's configuration is specified by a set of **generalized coordinates** $$q_1,\dots,q_n$$ (e.g. polar, spherical, etc.) that define convenient parameters (lengths, angles, arc lengths) that pin down where everything is. The number $$n$$ of independent coordinates is the number of **degrees of freedom**: the total number of coordinates minus the number of independent (holonomic) constraints. A pendulum bob in a plane has two Cartesian coordinates but one constraint (fixed string length), so $$n=1$$, and the natural coordinate is the angle $$\theta$$.

The whole point is to choose coordinates that build the constraints in automatically, so constraint forces never appear. A bead confined to a wire of shape $$y=f(x)$$ has one degree of freedom; instead of carrying $$x$$ and $$y$$ plus a normal force, you carry the single arc length (or $$x$$) and the constraint is *already enforced* by the parametrization. This is the structural advantage over Newton: constraints are absorbed into the choice of coordinates rather than fought as unknown forces.

### The Euler–Lagrange equations

Define the **Lagrangian** as kinetic minus potential energy,

$$
L(q,\dot q,t)=T-V,
$$

expressed entirely in terms of the generalized coordinates and their time derivatives.

<div class="theorem-box">

**Theorem (Euler–Lagrange equations).** The motion is governed by one Euler–Lagrange equation per coordinate:

$$
\ \frac{d}{dt}\!\left(\frac{\partial L}{\partial \dot q_i}\right)-\frac{\partial L}{\partial q_i}=0\ .
$$

</div>

Why the *difference* $$T-V$$ rather than the more natural-looking sum? Heuristically, $$\partial L/\partial \dot q_i$$ plays the role of a momentum and $$\partial L/\partial q_i$$ plays the role of a force; for $$L=\tfrac12 m\dot x^2 - V(x)$$ the equation is literally $$\tfrac{d}{dt}(m\dot x) = -V'(x)$$, i.e. $$ma=F$$. The minus sign is exactly what makes the potential act as a restoring "force" $$-\partial V/\partial q$$ while the kinetic term supplies the inertia. The formula derives from the **principle of least action**, which states that any process aims to minimize a quantity called **action**.

<div class="theorem-box">

**Proof (Euler-Lagrange equation).** Define the **action** as the time integral of the Lagrangian along a path $$q(t)$$ between fixed endpoints $$q(t_1)$$ and $$q(t_2)$$:

$$
S[q]=\int_{t_1}^{t_2}L(q,\dot q,t)\,dt.
$$

Physically, $$S$$ assigns a single number to each *entire trajectory*, not to an instant. Nature selects the path that makes $$S$$ **stationary** ($$\delta S=0$$) under small variations $$q(t)\to q(t)+\delta q(t)$$ that vanish at the endpoints — the path is an extremum (usually a minimum for short times), so neighboring wiggled paths cost the same $$S$$ to first order. Expanding,

$$
\delta S=\int_{t_1}^{t_2}\left(\frac{\partial L}{\partial q}\,\delta q+\frac{\partial L}{\partial \dot q}\,\delta\dot q\right)dt.
$$

Integrate the second term by parts, using $$\delta\dot q=\tfrac{d}{dt}\delta q$$ and $$\delta q=0$$ at the endpoints:

$$
\delta S=\int_{t_1}^{t_2}\left(\frac{\partial L}{\partial q}-\frac{d}{dt}\frac{\partial L}{\partial \dot q}\right)\delta q\,dt.
$$

For this to vanish for **every** allowed $$\delta q$$, the bracket must be zero everywhere — that is the Euler–Lagrange equation. For a single particle with $$L=\tfrac12 m\dot x^2-V(x)$$ it reduces to $$m\ddot x=-V'(x)$$, ordinary Newton. I highly recommend watching the Veritasium videos on the principle of least action.

</div>

### General process

:::strategy
1. Pick generalized coordinates that respect the constraints.
2. Write $$T$$ and $$V$$ in those coordinates; form $$L=T-V$$.
3. For each coordinate, compute $$\partial L/\partial \dot q_i$$ and $$\partial L/\partial q_i$$ and assemble the Euler–Lagrange equation.
4. Read off conserved quantities (next section) before grinding through the algebra.
:::

The hardest step in practice is almost always step 2: getting $$T$$ right when the coordinates are curvilinear or the constraint is moving. The reliable method is to write each particle's Cartesian position in terms of the $$q_i$$, differentiate to get $$\dot x,\dot y,\dot z$$, and then form $$T=\tfrac12 m(\dot x^2+\dot y^2+\dot z^2)$$.

<div class="theorem-box">

**Example.** A bead of mass $$m$$ slides without friction on a circular hoop of radius $$R$$ that is forced to spin about its vertical diameter at constant angular speed $$\Omega$$. Find the angular frequency of the bead's oscillation $$\omega$$, assuming it is at a stable equilibrium.

Let $$\theta$$ be the angle measured from the bottom of the hoop. Since the hoop's rotation is *imposed*, the azimuthal angle is not a free coordinate ($$\phi=\Omega t$$ is prescribed), so there is just **one** degree of freedom, $$\theta$$.

*Setup.* Place the origin at the center. The bead sits at radius $$R\sin\theta$$ from the vertical axis and height $$-R\cos\theta$$ below center. It has two velocity contributions: motion *along* the hoop, of speed $$R\dot\theta$$, and motion *around* the axis carried by the spin, of speed $$(R\sin\theta)\Omega$$. These are perpendicular, so

$$
T=\tfrac12 m\left(R^2\dot\theta^2+R^2\sin^2\theta\,\Omega^2\right),\qquad
V=-mgR\cos\theta .
$$

*Equation of motion.* With $$L=T-V$$,

$$
\frac{\partial L}{\partial \dot\theta}=mR^2\dot\theta,\qquad
\frac{\partial L}{\partial \theta}=mR^2\Omega^2\sin\theta\cos\theta-mgR\sin\theta,
$$

so the Euler–Lagrange equation is

$$
mR^2\ddot\theta=mR^2\Omega^2\sin\theta\cos\theta-mgR\sin\theta
\quad\Longrightarrow\quad
\ddot\theta=\sin\theta\left(\Omega^2\cos\theta-\frac{g}{R}\right).
$$

The "centrifugal" term $$\Omega^2\cos\theta$$ emerged automatically from the kinetic energy — no pseudo-forces required, because we worked in the lab frame.

*Equilibria.* Set $$\ddot\theta=0$$. Either $$\sin\theta=0$$ (so $$\theta=0$$ at the bottom, or $$\theta=\pi$$ at the top), or

$$
\cos\theta^\star=\frac{g}{R\Omega^2}.
$$

This off-bottom equilibrium exists only when $$g/(R\Omega^2)\le 1$$, i.e. $$\Omega^2>g/R$$. Below that critical spin the bottom is the only stable point; above it the bottom becomes unstable and the bead climbs to $$\theta^\star=\arccos\!\big(g/(R\Omega^2)\big)$$ — a pitchfork bifurcation.

*Small oscillations about $$\theta^\star$$ (for $$\Omega^2>g/R$$).* Write $$\theta=\theta^\star+\epsilon$$ and define $$f(\theta)=\sin\theta\,(\Omega^2\cos\theta-g/R)$$ so that $$\ddot\epsilon=f(\theta^\star+\epsilon)\approx f'(\theta^\star)\,\epsilon$$. Differentiate:

$$
f'(\theta)=\cos\theta\left(\Omega^2\cos\theta-\frac{g}{R}\right)+\sin\theta\,(-\Omega^2\sin\theta).
$$

At the equilibrium the *first* bracket vanishes (that was the equilibrium condition), leaving

$$
f'(\theta^\star)=-\Omega^2\sin^2\theta^\star=-\Omega^2\left(1-\cos^2\theta^\star\right)
=-\Omega^2\left(1-\frac{g^2}{R^2\Omega^4}\right).
$$

Since this is negative, $$\theta^\star$$ is stable, and $$\ddot\epsilon=-\omega^2\epsilon$$ with

$$
\;\omega^2=\Omega^2-\frac{g^2}{R^2\Omega^2}\;
$$

This is the oscillation angular frequency of wobble about the tilted equilibrium. Note $$\omega\to 0$$ as $$\Omega^2\to g/R$$ (the bifurcation is "soft": the restoring effect vanishes right at threshold), and $$\omega\to\Omega$$ for very fast spin.

</div>

<div class="theorem-box">

**Example.** Two pendula are hung in series: a bob $$m_1$$ on a rigid massless rod of length $$\ell_1$$ from a fixed pivot, and a second bob $$m_2$$ on a rod of length $$\ell_2$$ hung from $$m_1$$. Use the two angles from vertical, $$\theta_1$$ and $$\theta_2$$, as generalized coordinates ($$n=2$$) and write a differential equation in terms of the two angles (you need not solve it out).

*Positions.* Measuring $$y$$ downward-negative from the pivot,

$$
x_1=\ell_1\sin\theta_1,\qquad y_1=-\ell_1\cos\theta_1,
$$

$$
x_2=\ell_1\sin\theta_1+\ell_2\sin\theta_2,\qquad y_2=-\ell_1\cos\theta_1-\ell_2\cos\theta_2.
$$

*Velocities.* Differentiating,

$$
\dot x_1=\ell_1\dot\theta_1\cos\theta_1,\quad \dot y_1=\ell_1\dot\theta_1\sin\theta_1
\;\Rightarrow\; v_1^2=\ell_1^2\dot\theta_1^2.
$$

$$
\dot x_2=\ell_1\dot\theta_1\cos\theta_1+\ell_2\dot\theta_2\cos\theta_2,\qquad
\dot y_2=\ell_1\dot\theta_1\sin\theta_1+\ell_2\dot\theta_2\sin\theta_2.
$$

Squaring and adding $$\dot x_2^2+\dot y_2^2$$, the cross term combines via $$\cos\theta_1\cos\theta_2+\sin\theta_1\sin\theta_2=\cos(\theta_1-\theta_2)$$:

$$
v_2^2=\ell_1^2\dot\theta_1^2+\ell_2^2\dot\theta_2^2+2\ell_1\ell_2\dot\theta_1\dot\theta_2\cos(\theta_1-\theta_2).
$$

*Lagrangian.*

$$
T=\tfrac12(m_1+m_2)\ell_1^2\dot\theta_1^2+\tfrac12 m_2\ell_2^2\dot\theta_2^2
+m_2\ell_1\ell_2\dot\theta_1\dot\theta_2\cos(\theta_1-\theta_2),
$$

$$
V=-(m_1+m_2)g\ell_1\cos\theta_1-m_2 g\ell_2\cos\theta_2,
$$

and $$L=T-V$$.

*Equations of motion.* For $$\theta_1$$, with $$\Delta\equiv\theta_1-\theta_2$$:

$$
\frac{\partial L}{\partial\dot\theta_1}=(m_1+m_2)\ell_1^2\dot\theta_1+m_2\ell_1\ell_2\dot\theta_2\cos\Delta,
$$

$$
\frac{d}{dt}\frac{\partial L}{\partial\dot\theta_1}=(m_1+m_2)\ell_1^2\ddot\theta_1+m_2\ell_1\ell_2\ddot\theta_2\cos\Delta-m_2\ell_1\ell_2\dot\theta_2\sin\Delta\,(\dot\theta_1-\dot\theta_2),
$$

$$
\frac{\partial L}{\partial\theta_1}=-m_2\ell_1\ell_2\dot\theta_1\dot\theta_2\sin\Delta-(m_1+m_2)g\ell_1\sin\theta_1.
$$

Subtracting and dividing by $$\ell_1$$ gives the first equation; the $$\theta_2$$ calculation is symmetric. The result is the standard coupled pair

$$
(m_1+m_2)\ell_1\ddot\theta_1+m_2\ell_2\ddot\theta_2\cos\Delta+m_2\ell_2\dot\theta_2^2\sin\Delta+(m_1+m_2)g\sin\theta_1=0,
$$

$$
\ell_2\ddot\theta_2+\ell_1\ddot\theta_1\cos\Delta-\ell_1\dot\theta_1^2\sin\Delta+g\sin\theta_2=0.
$$

*Interpretation.* These are nonlinear and famously chaotic. In the **small-angle limit** ($$\sin\theta\approx\theta$$, $$\cos\Delta\approx1$$, drop quadratic-velocity terms) they linearize to a coupled mass–spring system $$\mathbf{M}\ddot{\boldsymbol\theta}=-\mathbf{K}\boldsymbol\theta$$, whose two normal-mode frequencies are found exactly as for coupled oscillators.

</div>

### Cyclic coordinates and conservation laws

The Lagrangian formulation makes conservation laws transparent. Define the **generalized (canonical) momentum** conjugate to $$q_i$$:

$$
p_i=\frac{\partial L}{\partial \dot q_i}.
$$

Despite the name, $$p_i$$ does not have units of $$\text{kg·m/s}$$: conjugate to an angle it is an *angular* momentum, conjugate to an area-like coordinate it is something else again. It is whatever quantity the Euler–Lagrange equation says is changed by the corresponding generalized force.

If a coordinate does **not appear** explicitly in $$L$$ (only its derivative does), it is called **cyclic** or **ignorable**, and its Euler–Lagrange equation immediately gives

$$
\frac{dp_i}{dt}=\frac{\partial L}{\partial q_i}=0
\quad\Longrightarrow\quad
p_i=\text{const}.
$$

Physically, a cyclic coordinate signals a *symmetry*: if shifting $$q_i$$ leaves $$L$$ unchanged, the system "doesn't care" about that direction, and the associated momentum cannot change. This is the mechanical core of **Noether's theorem**: each continuous symmetry of $$L$$ yields a conserved quantity. Translational invariance $$\longrightarrow$$ linear momentum; rotational invariance (no $$\phi$$ dependence) $$\longrightarrow$$ angular momentum. Look for cyclic coordinates before solving the equations: each gives a first-order conservation law that can replace a second-order ODE.

<div class="theorem-box">

**Example.** A bob of mass $$m$$ swings on a rigid massless rod of length $$\ell$$ from a fixed pivot, free to move in all three dimensions (not confined to a plane). Find a generalized differential equation for the scenario that does NOT include the azimuthal angle and only depends on $$m$$, $$l$$, the downward vertical angle $$\theta$$, and momentum.

Use spherical angles: $$\theta$$ measured from the downward vertical, and azimuth $$\phi$$ about the vertical. There are $$n=2$$ degrees of freedom.

*Lagrangian.* The bob speed has a polar part $$\ell\dot\theta$$ and an azimuthal part $$\ell\sin\theta\,\dot\phi$$ (the radius of the circle of latitude is $$\ell\sin\theta$$), giving

$$
T=\tfrac12 m\ell^2\big(\dot\theta^2+\sin^2\theta\,\dot\phi^2\big),\qquad
V=-mg\ell\cos\theta,
$$

$$
L=\tfrac12 m\ell^2\big(\dot\theta^2+\sin^2\theta\,\dot\phi^2\big)+mg\ell\cos\theta.
$$

*Cyclic coordinate.* The angle $$\phi$$ appears only through $$\dot\phi$$ — it is **cyclic** (rotating the whole apparatus about the vertical changes nothing). Hence its conjugate momentum is conserved:

$$
p_\phi=\frac{\partial L}{\partial\dot\phi}=m\ell^2\sin^2\theta\,\dot\phi=\text{const}.
$$

This is exactly the component of angular momentum about the vertical axis, $$L_z$$ — a quantity Newton would have you extract from torque balance, but which here just *falls out* of the structure of $$L$$.

*Reduction to 1D.* Solve the conservation law for $$\dot\phi=p_\phi/(m\ell^2\sin^2\theta)$$ and substitute into the $$\theta$$ equation. The Euler–Lagrange equation for $$\theta$$,

$$
m\ell^2\ddot\theta=m\ell^2\sin\theta\cos\theta\,\dot\phi^2-mg\ell\sin\theta,
$$

becomes, after eliminating $$\dot\phi$$,

$$
m\ell^2\ddot\theta=\frac{p_\phi^2\cos\theta}{m\ell^2\sin^3\theta}-mg\ell\sin\theta.
$$

This is a single equation for $$\theta(t)$$ alone, equivalent to 1D motion in the **effective potential**

$$
V_{\rm eff}(\theta)=\frac{p_\phi^2}{2m\ell^2\sin^2\theta}-mg\ell\cos\theta,
$$

whose first term is the **centrifugal barrier** that keeps the bob from reaching the poles. A minimum of $$V_{\rm eff}$$ is a *conical pendulum* (steady circular motion at fixed $$\theta$$); small oscillations about it give the precessing, nodding motion. Using a cyclic coordinate plus energy conservation has reduced a two-angle problem to a one-dimensional one — the same "effective potential" reduction that powers central-force and orbit problems.

</div>

---

:::equations
| Idea | Equation and conditions |
| --- | --- |
| Lagrangian | $$L=T-V$$ |
| Euler–Lagrange | $$\dfrac d{dt}\dfrac{\partial L}{\partial\dot q_i}-\dfrac{\partial L}{\partial q_i}=0$$ for the conservative systems treated here |
| Canonical momentum | $$p_i=\partial L/\partial\dot q_i$$; constant when $$\partial L/\partial q_i=0$$ |
:::

---

[Advanced Mechanics overview](/notes/physics/advanced-mechanics-fluids/advmech/) · [Next: Central-Force Motion and Orbits](/notes/physics/advanced-mechanics-fluids/central-force-motion/)

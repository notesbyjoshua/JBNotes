---
title: "Central-Force Motion and Orbits"
description: "Physics Olympiad notes on reduced mass, effective potentials, Kepler orbits, orbital energy, angular momentum, and sudden changes to orbits."
sidebar:
  order: 2
---

## Central-force motion and orbits

A **central force** points along the line joining two bodies and depends only on their separation, $$\vec F=F(r)\hat r$$. Gravity and the Coulomb force are the most famous cases. Two features make these problems tractable: the two-body problem reduces to one body, and the motion is confined to a plane (since $$\vec L$$ is conserved, $$\vec r$$ and $$\vec v$$ always lie in the plane perpendicular to it).

### Reduction to one body and the effective potential

A two-body system interacting through a central force reduces to a single particle of **reduced mass** $$\mu=m_1m_2/(m_1+m_2)$$ moving in the potential $$V(r)$$ about a fixed center. The trick is to use the center-of-mass and relative coordinates $$\vec r=\vec r_1-\vec r_2$$: the kinetic energy splits into a free-particle CM piece plus $$\tfrac12\mu\dot{\vec r}^{\,2}$$, and the internal dynamics depend only on $$\vec r$$. For a light body of mass $$m$$ orbiting a much heavier one of mass $$M$$, $$\mu\to m$$ and the heavy body is effectively fixed.

Angular momentum $$L=\mu r^2\dot\theta$$ is conserved (the force exerts no torque about the center), which is **Kepler's second law**: $$dA/dt=L/2\mu$$ is constant, so the radius sweeps equal areas in equal times. Using $$L$$ to eliminate $$\dot\theta$$, the energy becomes a one-dimensional problem in $$r$$ alone:

$$
E=\tfrac12\mu\dot r^2+\underbrace{\frac{L^2}{2\mu r^2}+V(r)}_{V_{\text{eff}}(r)} .
$$

The **effective potential** bundles the real potential with a repulsive **centrifugal barrier** $$L^2/2\mu r^2$$. It converts a 2D orbit problem into the 1D motion of a "particle" of energy $$E$$ rolling in the well $$V_{\text{eff}}(r)$$:

- A **minimum** of $$V_{\text{eff}}$$ is a **circular orbit** ($$\dot r=0$$ for all time, so $$r$$ sits at the bottom of the well). The condition $$V_{\text{eff}}'(r_0)=0$$ just says the inward real force supplies exactly the centripetal requirement.
- If $$E$$ lies between the well bottom and zero, the "particle" oscillates between two **turning points** $$r_{\min}$$ and $$r_{\max}$$ (where $$\dot r=0$$, i.e. $$E=V_{\text{eff}}$$). These are the **perihelion** and **aphelion**; the orbit is **bound**.
- If $$E$$ exceeds the barrier (or the well has no bound region), there is a single turning point and the body escapes to infinity: an **unbound** orbit.

A subtle point: a bound orbit oscillates radially between $$r_{\min}$$ and $$r_{\max}$$, but it need not be **closed**. The orbit closes only if the angle swept during one radial oscillation (the **apsidal angle**) is a rational multiple of $$2\pi$$. **Bertrand's theorem** states that the *only* central potentials for which every bound orbit closes are the inverse-square force ($$V\propto -1/r$$) and the harmonic force ($$V\propto r^2$$). That gravity is one of these two is the reason planetary ellipses do not precess in the idealized two-body problem.

A useful trick for central-force problems is to assume that the two objects are in elliptical orbits, where the major axis is the distance between the objects and the minor axis is $$0$$. Still, all of Kepler's laws still apply if the force is an inverse-square force.

<div class="theorem-box">

**Example.** A point charge $$+Q$$ with mass $$M$$ and another point charge $$-q$$ with mass $$m$$ are separated by a distance $$R$$, and then released from rest at $$t=0$$. When do these two charges collide? Neglect the gravitational interaction, and assume that the Coulomb’s law still applies in this case.

**Method 1 (Reduced mass)**

Since the pair is released from rest, the total momentum is zero and the center of mass never moves; the charges meet when the relative coordinate $$r=r_1-r_2$$ shrinks from $$R$$ to $$0$$. The relative motion is that of a single particle of reduced mass

$$
\mu=\frac{mM}{M+m}
$$

in the attractive potential $$U(r)=-\dfrac{k}{r}$$, where $$k=\dfrac{Qq}{4\pi\varepsilon_0}$$.

The particle is released from rest at $$r=R$$, so its total energy is $$E=U(R)=-k/R$$. At a later separation $$r$$,

$$
\tfrac12\mu\dot r^2-\frac{k}{r}=-\frac{k}{R}
\quad\Longrightarrow\quad
\dot r^2=\frac{2k}{\mu}\left(\frac1r-\frac1R\right).
$$

Since $$r$$ is decreasing, $$\dot r=-\sqrt{\dfrac{2k}{\mu}\dfrac{R-r}{rR}}$$. Separating variables and integrating over the whole collapse $$r:R\to 0$$ gives the collision time

$$
t=\sqrt{\frac{\mu R}{2k}}\int_0^{R}\sqrt{\frac{r}{R-r}}\,dr .
$$

The substitution $$r=R\sin^2\phi$$ turns the integral into $$2R\displaystyle\int_0^{\pi/2}\sin^2\phi\,d\phi=\dfrac{\pi R}{2}$$, so

$$
t=\frac{\pi}{2}\sqrt{\frac{\mu R^3}{2k}}
=\pi\sqrt{\frac{\pi\varepsilon_0\,\mu R^3}{2Qq}}
=\pi\sqrt{\frac{\pi\varepsilon_0\,mMR^3}{2Qq(M+m)}} ,
$$

substituting $$k=Qq/4\pi\varepsilon_0$$ and $$\mu=mM/(M+m)$$.

**Method 2 (Squashed orbits)**

First consider the situation where $$M \longrightarrow +\infty$$, and the system becomes a point mass and moves in an attractive central force field that follows the inverse-square-law. Therefore, the motion of the mass follows the Kepler’s laws. If the mass is released at rest, its
trajectory is a straight line going towards M. This straight-line can be treated as an
extremely thin elliptical orbit with $$a=\frac{R}{2}$$ and $$b=0$$. The time it takes to collide
with $$M$$ is half of the period of this orbit. According to Kepler’s 3rd law, the period
of an elliptical orbit depends only on $$a$$, not $$b$$. Therefore, we can use a circular orbit
with a radius $$R/2$$ to calculate the period of the elliptical orbit with $$a = R/2$$. Using the
dynamics equations of a circular orbit, we set the Coulomb force equal to the centripetal force at radius $$R/2$$:

$$
\frac{1}{4\pi\varepsilon_0}\frac{Qq}{\left(\frac{R}{2}\right)^2}=m\,\frac{R}{2}\,\omega^2 .
$$

Solving for $$\omega$$ and using $$T=2\pi/\omega$$ gives the period of the orbit,

$$
T=\frac{2\pi}{\omega}=2\pi\sqrt{\frac{\pi\varepsilon_0 mR^3}{2Qq}} .
$$

The collision happens after half a period, so

$$
t=\frac{T}{2}=\pi\sqrt{\frac{\pi\varepsilon_0 mR^3}{2Qq}} .
$$

If $$M$$ is finite, we just replace $$m$$ in the result with the reduced mass $$\mu=\dfrac{mM}{M+m}$$:

$$
t=\frac{T}{2}=\pi\sqrt{\frac{\pi\varepsilon_0 mMR^3}{2Qq(M+m)}} .
$$

</div>

### Kepler orbits

For gravity, $$V(r)=-k/r$$ with $$k=Gm_1m_2$$. The orbit equation follows from rewriting the radial dynamics in terms of $$u=1/r$$ as the independent-variable function $$u(\theta)$$.

<div class="theorem-box">

**Proof (Binet equation).** Start from the radial equation of motion for the reduced particle,

$$
\mu\ddot r-\mu r\dot\theta^2=F(r),
$$

where the second term on the left is the centrifugal contribution. We eliminate time using conservation of $$L=\mu r^2\dot\theta$$, so that $$\dot\theta=L/\mu r^2$$. Substitute $$u=1/r$$, i.e. $$r=1/u$$. Then by the chain rule,

$$
\dot r=\frac{dr}{d\theta}\dot\theta=-\frac{1}{u^2}\frac{du}{d\theta}\cdot\frac{L}{\mu r^2}
=-\frac{1}{u^2}\frac{du}{d\theta}\cdot\frac{Lu^2}{\mu}
=-\frac{L}{\mu}\frac{du}{d\theta}.
$$

Differentiate again, again converting $$d/dt=\dot\theta\,d/d\theta=(Lu^2/\mu)\,d/d\theta$$:

$$
\ddot r=\frac{d}{dt}\!\left(-\frac{L}{\mu}\frac{du}{d\theta}\right)
=-\frac{L}{\mu}\frac{d^2u}{d\theta^2}\cdot\frac{Lu^2}{\mu}
=-\frac{L^2u^2}{\mu^2}\frac{d^2u}{d\theta^2}.
$$

Also $$r\dot\theta^2=\dfrac{1}{u}\left(\dfrac{Lu^2}{\mu}\right)^2=\dfrac{L^2u^3}{\mu^2}$$. Plug both into the radial equation:

$$
\mu\left(-\frac{L^2u^2}{\mu^2}\frac{d^2u}{d\theta^2}\right)-\mu\cdot\frac{L^2u^3}{\mu^2}=F(1/u).
$$

Divide through by $$-L^2u^2/\mu$$ to obtain the general **Binet equation**

$$
\frac{d^2u}{d\theta^2}+u=-\frac{\mu}{L^2u^2}\,F(1/u).
$$

For gravity, $$F(r)=-k/r^2=-ku^2$$, so the right side becomes $$+\mu k/L^2$$, a constant:

$$
\ \frac{d^2u}{d\theta^2}+u=\frac{\mu k}{L^2}\ .
$$

This is the equation of a harmonic oscillator in $$\theta$$ with a constant drive — its solution is a sinusoid offset by a constant, which is precisely a conic section.

</div>

The general solution of Binet's equation is $$u=\mu k/L^2+A\cos(\theta-\theta_0)$$. Choosing $$\theta_0=0$$ (perihelion at $$\theta=0$$) and writing $$A$$ in terms of the constants of motion gives a conic section (Luke jumpscare):

$$
r(\theta)=\frac{p}{1+e\cos\theta},\qquad
p=\frac{L^2}{\mu k},\qquad
e=\sqrt{1+\frac{2EL^2}{\mu k^2}} .
$$

The eccentricity $$e$$ sorts the orbit by energy:

| Energy | Eccentricity | Orbit |
|---|---|---|
| $$E<0$$ | $$0\le e<1$$ | ellipse (circle if $$e=0$$) |
| $$E=0$$ | $$e=1$$ | parabola (just unbound) |
| $$E>0$$ | $$e>1$$ | hyperbola |

The eccentricity has a physical meaning beyond the normal definition seen in precalculus: it measures how far the energy sits above the circular-orbit minimum for a given $$L$$. A circle ($$e=0$$) is the lowest-energy orbit at fixed $$L$$ (the bottom of the well); raising $$E$$ toward zero stretches the ellipse until at $$E=0$$ the far turning point runs off to infinity and the orbit unbinds.

For a bound orbit the semi-major axis depends only on energy, $$a=-k/2E$$, and **Kepler's third law** follows from the area law (period = total area $$\pi ab$$ divided by the constant areal rate $$L/2\mu$$):

$$
T^2=\frac{4\pi^2}{G(m_1+m_2)}\,a^3 .
$$

The **vis-viva equation** relates orbital speed to position and follows from energy conservation with $$a=-k/2E$$:

$$
v^2=GM\!\left(\frac{2}{r}-\frac{1}{a}\right).
$$

(for a light body orbiting mass $$M$$).

### Pinning down an orbit from local data

A common olympiad task gives you the speed and distance at one point and asks for the whole orbit. Two conserved quantities (energy and angular momentum) are enough, because at the apsides the velocity is purely tangential and the geometry collapses.

<div class="theorem-box">

**Example.** A comet orbits the Sun (mass $$M$$). At perihelion it is at distance $$r_p$$ moving at speed $$v_p$$; the only other thing known is that its aphelion distance is $$r_a$$. Show how to find $$v_p$$ from $$r_p$$ and $$r_a$$ alone, then find the aphelion speed $$v_a$$ and the eccentricity.

At both apsides the velocity is perpendicular to the radius, so $$L=\mu r v$$ with no angle factor. Conservation of angular momentum between perihelion and aphelion gives immediately

$$
r_p v_p=r_a v_a\quad\Rightarrow\quad v_a=\frac{r_p}{r_a}\,v_p.
$$

Now impose energy conservation, $$\tfrac12 v_p^2-\dfrac{GM}{r_p}=\tfrac12 v_a^2-\dfrac{GM}{r_a}$$ (dividing the reduced-mass energy by $$\mu$$ since $$\mu$$ cancels for a test body). Substitute $$v_a=(r_p/r_a)v_p$$:

$$
\tfrac12 v_p^2\!\left(1-\frac{r_p^2}{r_a^2}\right)=GM\!\left(\frac{1}{r_p}-\frac{1}{r_a}\right).
$$

Factor the left side as $$\tfrac12 v_p^2\,\dfrac{(r_a-r_p)(r_a+r_p)}{r_a^2}$$ and the right side as $$GM\,\dfrac{r_a-r_p}{r_p r_a}$$. The common factor $$(r_a-r_p)$$ cancels, leaving

$$
v_p^2=\frac{2GM}{r_a+r_p}\cdot\frac{r_a}{r_p}
=\frac{2GM\,r_a}{r_p(r_a+r_p)}.
$$

This is exactly vis-viva with $$a=(r_p+r_a)/2$$, since $$\dfrac{2}{r_p}-\dfrac{1}{a}=\dfrac{2}{r_p}-\dfrac{2}{r_p+r_a}=\dfrac{2r_a}{r_p(r_p+r_a)}$$ — a useful self-check. The aphelion speed is then $$v_a=(r_p/r_a)v_p=\sqrt{\dfrac{2GM\,r_p}{r_a(r_a+r_p)}}$$, and the eccentricity follows from the apsidal distances directly:

$$
r_p=a(1-e),\quad r_a=a(1+e)\ \Rightarrow\ e=\frac{r_a-r_p}{r_a+r_p}.
$$

The whole orbit is fixed by two distances; speeds drop out as a consequence.

</div>

### Sudden changes to the orbit

Many problems hinge on what an *impulsive* event does: a thruster fires for a negligible time, or the central force abruptly changes. Because the burn is instantaneous, $$r$$ and any velocity component perpendicular to the impulse are unchanged at that instant; only the new $$\{E,L\}$$ — hence the new $$a$$ and $$e$$ — must be recomputed.

<div class="theorem-box">

**Example.** A particle is in a circular orbit of radius $$r_0$$ about a star, so its speed is $$v_0=\sqrt{GM/r_0}$$ and its energy is $$E_0=-\tfrac12 GMm/r_0$$ (with $$a=r_0$$). The star suddenly loses a fraction of its mass, $$M\to M'=\alpha M$$ with $$0<\alpha<1$$, while the particle's instantaneous position and velocity are unchanged. Describe the new orbit, and find the condition for the particle to escape.

Just after the event, $$r=r_0$$ and $$v=v_0=\sqrt{GM/r_0}$$ still, but the new potential is $$V'=-GM'm/r=-\alpha GMm/r$$. The velocity is still tangential, so $$r_0$$ is an apsis of the new orbit. The new energy per unit mass is

$$
\frac{E'}{m}=\tfrac12 v_0^2-\frac{GM'}{r_0}=\frac{GM}{2r_0}-\frac{\alpha GM}{r_0}=\frac{GM}{r_0}\left(\tfrac12-\alpha\right).
$$

**Escape condition.** The particle is unbound when $$E'\ge0$$, i.e. $$\alpha\le\tfrac12$$: **if the star loses at least half its mass, the planet flies off**. This matches the familiar fact that circular speed is exactly $$1/\sqrt2$$ times escape speed, so halving $$M$$ halves the depth of the well and turns the present speed into the escape speed.

**Bound case ($$\alpha>\tfrac12$$).** The new semi-major axis comes from $$E'=-GM'm/2a'$$:

$$
a'=-\frac{GM'm}{2E'}=\frac{\alpha\,GM m}{2\cdot\frac{GM m}{r_0}\left(\alpha-\tfrac12\right)}=\frac{\alpha\,r_0}{2\alpha-1}.
$$

Since $$r_0$$ is the apsis where the burn happened and $$v_0$$ now exceeds the new circular speed $$\sqrt{\alpha GM/r_0}$$, the point $$r_0$$ is the **perihelion** of a larger ellipse; the eccentricity follows from $$r_0=a'(1-e)$$:

$$
e=1-\frac{r_0}{a'}=1-\frac{2\alpha-1}{\alpha}=\frac{1-\alpha}{\alpha}.
$$

As $$\alpha\to1$$ (no mass lost) we recover $$e\to0$$, the original circle; as $$\alpha\to\tfrac12^+$$, $$a'\to\infty$$ and $$e\to1$$, the orbit stretching into an escaping parabola. The entire post-event orbit is read off from one energy evaluation and the rule that the impulse point is an apsis.

</div>

---

:::equations
| Idea | Equation and conditions |
| --- | --- |
| Reduced mass | $$\mu=m_1m_2/(m_1+m_2)$$ |
| Angular momentum | $$L=\mu r^2\dot\theta$$, conserved for a central interaction |
| Effective potential | $$V_{\rm eff}=L^2/(2\mu r^2)+V(r)$$; $$E=\mu\dot r^2/2+V_{\rm eff}$$ |
| Circular stability | $$V_{\rm eff}'(r_0)=0$$ and $$V_{\rm eff}''(r_0)>0$$ for a strict quadratic minimum |
:::

---

[Advanced Mechanics overview](/notes/physics/advanced-mechanics-fluids/advmech/) · [Previous: Lagrangian Mechanics](/notes/physics/advanced-mechanics-fluids/lagrangian-mechanics/) · [Next: Small Oscillations](/notes/physics/advanced-mechanics-fluids/small-oscillations/)

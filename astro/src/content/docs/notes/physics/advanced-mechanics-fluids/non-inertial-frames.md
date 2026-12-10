---
title: "Non-Inertial Frames and Relative Motion"
description: "Physics Olympiad notes on accelerating and rotating frames, centrifugal and Coriolis forces, effective gravity, and rotating-frame examples."
sidebar:
  order: 5
---

## Non-inertial frames and relative motion

Switching to a moving frame is often the difference between a one-line answer and a page of algebra. Here we build the full kinematics of relative motion, because olympiad problems frequently combine translation *and* rotation of the observer. The strategic payoff is always the same: a clever choice of frame can turn a hard *dynamics* problem (find the trajectory) into an easy *statics* problem (find where the forces balance).

### Translating frames

Let a frame $$S'$$ have its origin at $$\vec R_O(t)$$ relative to an inertial frame $$S$$, with no rotation. A particle's position, velocity, and acceleration relate by simple addition:

$$
\vec r=\vec R_O+\vec r',\qquad
\vec v=\vec V_O+\vec v',\qquad
\vec a=\vec A_O+\vec a' .
$$

If $$S'$$ accelerates ($$\vec A_O\ne 0$$), then in $$S'$$ Newton's law reads $$m\vec a'=\vec F_{\text{real}}-m\vec A_O$$: every object feels a uniform **pseudo-force** $$-m\vec A_O$$, exactly as if gravity had gained a component. The pseudo-force is proportional to the object's own mass, which is precisely why it imitates gravity — the inertial mass that resists $$\vec A_O$$ is the same mass that couples to $$\vec g$$, so the two are indistinguishable to an observer inside the box. This is the seed of the equivalence principle, and at the practical level it means you can fold $$-\vec A_O$$ straight into gravity. A pendulum in a forward-accelerating car hangs back at angle $$\tan\theta=A_O/g$$, settling along the **effective gravity**

$$
\vec g_{\text{eff}}=\vec g-\vec A_O .
$$

Once you have $$\vec g_{\text{eff}}$$ you may treat the accelerating box as a stationary lab with a tilted, rescaled gravity: a fluid surface lies perpendicular to $$\vec g_{\text{eff}}$$, a ball rolls "downhill" along it, and oscillation periods use $$g_{\text{eff}}=\lvert \vec g-\vec A_O \rvert$$.

### The transport theorem (rotating frames)

The one identity that generates everything about rotating frames: for **any** vector $$\vec A$$, its rates of change as seen in the inertial frame and in a frame rotating at $$\vec\omega$$ differ by $$\vec\omega\times\vec A$$,

$$
\ \left(\frac{d\vec A}{dt}\right)_{\text{in}}=\left(\frac{d\vec A}{dt}\right)_{\text{rot}}+\vec\omega\times\vec A\ .
$$

Why this is the *master* identity: any vector can be written in the rotating basis as $$\vec A=A_x\hat e_x+A_y\hat e_y+A_z\hat e_z$$. Differentiating, the product rule splits into two pieces — the components $$\dot A_i$$ changing (which is what the rotating observer sees, the first term), plus the basis vectors $$\hat e_i$$ themselves swinging around. But a unit vector rigidly attached to a body spinning at $$\vec\omega$$ obeys $$\dot{\hat e}_i=\vec\omega\times\hat e_i$$, so $$\sum_i A_i\,\dot{\hat e}_i=\vec\omega\times\vec A$$. That is the entire content of the theorem: **the first term is how the numbers change, the $$\vec\omega\times\vec A$$ term is how the rulers turn.** Since it holds for *every* vector, you apply it to $$\vec r$$ to get velocities, then apply it again to get accelerations — and that single repeated application produces all three pseudo-forces with no extra physics.

<div class="theorem-box">

**Proof (velocity and acceleration in a rotating frame).** Apply the transport theorem to $$\vec r$$:

$$
\vec v_{\text{in}}=\vec v_{\text{rot}}+\vec\omega\times\vec r .
$$

Differentiate again in the inertial frame. The left side becomes $$\vec a_{\text{in}}$$. On the right, apply the transport theorem to each rotating-frame vector — $$\vec v_{\text{rot}}$$ and $$\vec r$$ — since each is naturally expressed in the rotating basis:

$$
\vec a_{\text{in}}=\big(\vec a_{\text{rot}}+\vec\omega\times\vec v_{\text{rot}}\big)+\dot{\vec\omega}\times\vec r+\vec\omega\times\big(\vec v_{\text{rot}}+\vec\omega\times\vec r\big).
$$

Collecting terms,

$$
\vec a_{\text{in}}=\vec a_{\text{rot}}+2\,\vec\omega\times\vec v_{\text{rot}}+\vec\omega\times(\vec\omega\times\vec r)+\dot{\vec\omega}\times\vec r .
$$

The factor of $$2$$ on the Coriolis term is not a coincidence: one factor of $$\vec\omega\times$$ comes from differentiating the explicit $$\vec\omega\times\vec r$$ in the velocity, and an identical one comes from the rotation of $$\vec v_{\text{rot}}$$'s basis. Solving for the acceleration measured in the rotating frame and multiplying by $$m$$ gives the pseudo-force law below.

</div>

For a frame that both translates and rotates, the full chain is

$$
\vec a_{\text{in}}=\vec A_O+\vec a_{\text{rot}}+2\,\vec\omega\times\vec v_{\text{rot}}+\vec\omega\times(\vec\omega\times\vec r)+\dot{\vec\omega}\times\vec r .
$$

### The pseudo-forces

Moving the kinematic terms to the force side, Newton's law in the rotating frame becomes

$$
m\vec a_{\text{rot}}=\vec F_{\text{real}}
\underbrace{-m\,\vec\omega\times(\vec\omega\times\vec r)}_{\text{centrifugal}}
\underbrace{-2m\,\vec\omega\times\vec v_{\text{rot}}}_{\text{Coriolis}}
\underbrace{-m\,\dot{\vec\omega}\times\vec r}_{\text{Euler}}
-m\vec A_O .
$$

- **Centrifugal:** $$-m\,\vec\omega\times(\vec\omega\times\vec r)$$ points outward from the axis with magnitude $$m\omega^2\rho$$ ($$\rho$$ = distance to the axis). It depends only on position, so it is a *conservative* pseudo-force derivable from a potential $$\Phi_{\text{cf}}=-\tfrac12\omega^2\rho^2$$ (force per mass $$=-\nabla\Phi_{\text{cf}}=+\omega^2\vec\rho$$). Because it acts like an extra potential, you can add it to the real potential energy and use *energy conservation in the rotating frame*. This is what flattens planets, sets a rotating fluid's parabolic surface, and lets you treat a steadily rotating system as a **statics** problem under $$\vec g_{\text{eff}}$$.
- **Coriolis:** $$-2m\,\vec\omega\times\vec v_{\text{rot}}$$ acts only on bodies *moving* in the rotating frame, always perpendicular to their velocity. Being perpendicular to $$\vec v_{\text{rot}}$$, it satisfies $$\vec F_{\text{Cor}}\cdot\vec v_{\text{rot}}=0$$, so **it does no work and cannot change rotating-frame kinetic energy** — it only bends paths, never speeds them up. This is why a Coriolis-only energy argument is consistent, and why you can ignore Coriolis entirely when you only care about energetics. It governs cyclones, ocean gyres, the Foucault pendulum, and the eastward deflection of falling bodies.
- **Euler:** $$-m\,\dot{\vec\omega}\times\vec r$$ appears only when the spin rate changes; usually zero for steady rotation. It is the rotational analogue of the translational $$-m\vec A_O$$ — the "jerk-back" you feel when a merry-go-round speeds up.

The simplification is this: for **steady** rotation ($$\dot{\vec\omega}=0$$) the only velocity-dependent term is Coriolis, which does no work, so the centrifugal-augmented potential

$$
U_{\text{eff}}=U_{\text{real}}-\tfrac12 m\omega^2\rho^2
$$

controls all the energetics. Equilibria of the rotating system are exactly the stationary points of $$U_{\text{eff}}$$. Whether such an equilibrium is *stable* is then decided by Coriolis, because it is the only force left to push back on a small displacement that has acquired a velocity — a theme that culminates in the Lagrange points below.

<div class="theorem-box">

**Example.** Drop a mass from rest at height $$h$$ at latitude $$\lambda$$. Find the deflection of the object, assuming it's dropped on Earth.

Choose local axes with $$\hat x$$ east, $$\hat y$$ north, $$\hat z$$ up; then $$\vec\omega=\omega(0,\cos\lambda,\sin\lambda)$$. To leading order the body falls with $$\vec v\approx -gt\,\hat z$$. The Coriolis acceleration is

$$
-2\vec\omega\times\vec v=-2\,\omega(0,\cos\lambda,\sin\lambda)\times(0,0,-gt)=-2\omega g t\cos\lambda\,(\hat y\times\hat z\text{-component})=+2\omega g t\cos\lambda\,\hat x,
$$

i.e. magnitude $$2\omega g t\cos\lambda$$ pointing **east**. Integrating twice from rest,

$$
x_{\text{east}}=\int_0^{t_f}\!\!\int_0^{t}2\omega g t'\cos\lambda\,dt'\,dt=\tfrac13\,\omega g\cos\lambda\,t_f^3,\qquad t_f=\sqrt{\tfrac{2h}{g}},
$$

so the deflection is

$$
x_{\text{east}}=\frac{\omega\cos\lambda}{3}\sqrt{\frac{8h^3}{g}}
$$

Note it is *eastward* in both hemispheres (it depends on $$\cos\lambda$$, which is positive everywhere).

</div>

### Worked examples in rotating frames

When a problem is naturally circular — a bead in a rotating tube, a mass near a Lagrange point, a satellite viewed from a co-rotating frame — moving into the rotating frame replaces "what is the trajectory?" with "where does the effective force balance?" The following examples work through that change of frame.

<div class="theorem-box">

**Example.** A frictionless tube lies in a horizontal plane and rotates about a vertical axis through one end at constant angular speed $$\omega$$. A bead of mass $$m$$ slides inside it. At $$t=0$$ the bead is at radius $$r_0$$, at rest *relative to the tube*. Find $$r(t)$$ and the normal force the tube exerts.

Work in the frame co-rotating with the tube. Let $$r$$ be the distance along the tube (the radial coordinate). Because rotation is steady, $$\dot{\vec\omega}=0$$ and there is no Euler term. The real forces are gravity (vertical, irrelevant in the horizontal plane) and the tube's normal force $$\vec N$$, which is perpendicular to the tube — it has no radial component. The pseudo-forces are centrifugal (radial, outward) and Coriolis (perpendicular to $$\vec v_{\text{rot}}$$, hence perpendicular to the tube).

**Radial equation.** Along the tube, only centrifugal survives:

$$
m\ddot r=+m\omega^2 r\quad\Longrightarrow\quad \ddot r=\omega^2 r .
$$

This is the *outward*-pushing analogue of SHM — note the $$+$$ sign — so it has exponential, not oscillatory, solutions. The general solution is $$r(t)=A\cosh(\omega t)+B\sinh(\omega t)$$. Apply $$r(0)=r_0$$ and $$\dot r(0)=0$$: $$A=r_0$$, $$B=0$$. Thus

$$
\,r(t)=r_0\cosh(\omega t)\,,\qquad \dot r(t)=r_0\,\omega\sinh(\omega t).
$$

The bead flies outward exponentially; there is no stable equilibrium because the centrifugal "potential" $$-\tfrac12 m\omega^2 r^2$$ is a downward parabola — any displacement runs away. This is the rotating-frame statement of the familiar fact that a bead in a spinning tube is flung out.

**Normal force (the Coriolis reaction).** The transverse direction is perpendicular to the tube. In that direction the bead's rotating-frame acceleration is zero (it stays on the tube line), so the transverse forces balance:

$$
N - 2m\omega \dot r = 0 \quad\Longrightarrow\quad N = 2m\omega\dot r = 2m\omega^2 r_0\sinh(\omega t).
$$

Here $$2m\omega\dot r$$ is the magnitude of the Coriolis term $$\lvert {-2m\,\vec\omega\times\vec v_{\text{rot}}} \rvert$$ with $$\vec v_{\text{rot}}=\dot r\,\hat r$$ (radial), which points transversely. The tube must push sideways with exactly this force to keep the bead on the line. **Cross-check in the inertial frame:** the bead has angular momentum $$L=mr^2\dot\theta=mr^2\omega$$ about the axis, and the only torque is $$rN$$, so $$\dot L=rN$$. Compute $$\dot L=m\omega\,\frac{d}{dt}(r^2)=m\omega\cdot 2r\dot r$$, giving $$N=\dot L/r=2m\omega\dot r$$ — identical. The Coriolis pseudo-force in the rotating frame *is* the inertial-frame statement that the tube must supply the torque to spin up the bead's growing angular momentum.

</div>

<div class="theorem-box">

**Example.** A turntable rotates at constant $$\omega$$ (counterclockwise, $$\vec\omega=\omega\hat z$$). At $$t=0$$ a frictionless puck is launched from the center with inertial-frame velocity $$v_0\,\hat x$$. Describe its path (a) in the inertial frame and (b) in the rotating frame, and verify the rotating-frame path with the pseudo-forces.

**(a) Inertial frame.** Nothing touches the puck, so it moves in a *straight line at constant speed*: $$\vec r_{\text{in}}(t)=(v_0 t,\,0)$$. This is the whole point — the "true" motion is trivial.

**(b) Rotating frame.** The rotating axes have turned by angle $$\theta=\omega t$$, so to express the same point in rotating coordinates we rotate by $$-\omega t$$:

$$
\begin{aligned}
x_{\text{rot}}&=\phantom{-}x_{\text{in}}\cos\omega t+y_{\text{in}}\sin\omega t=v_0 t\cos\omega t,\\
y_{\text{rot}}&=-x_{\text{in}}\sin\omega t+y_{\text{in}}\cos\omega t=-v_0 t\sin\omega t.
\end{aligned}
$$

So in the rotating frame the puck spirals: $$\rho(t)=\sqrt{x_{\text{rot}}^2+y_{\text{rot}}^2}=v_0 t$$ (radius grows linearly) while the polar angle is $$\phi=-\omega t$$ (winding backward, i.e. clockwise — opposite the table's spin). This is an **Archimedean spiral** $$\rho=-\,(v_0/\omega)\,\phi$$. A straight inertial path looks curved to the rotating observer; the curvature is the visible signature of the pseudo-forces.

**Verify with pseudo-forces.** Differentiate the rotating coordinates. With $$\rho=v_0 t$$, $$\dot\rho=v_0$$, $$\ddot\rho=0$$, $$\dot\phi=-\omega$$:

$$
a_{\text{rot},\rho}=\ddot\rho-\rho\dot\phi^2=0-(v_0t)\omega^2=-\omega^2\rho,\qquad
a_{\text{rot},\phi}=\rho\ddot\phi+2\dot\rho\dot\phi=0+2v_0(-\omega)=-2\omega v_0 .
$$

There are no real horizontal forces ($$\vec F_{\text{real}}=0$$), so the rotating-frame law $$m\vec a_{\text{rot}}=\vec F_{\text{cf}}+\vec F_{\text{Cor}}$$ must reproduce these. Centrifugal gives $$+\omega^2\rho$$ outward; but we found $$a_{\text{rot},\rho}=-\omega^2\rho$$. The resolution: centrifugal is *over*-supplied radially, and the radial component of the velocity-dependent Coriolis term reverses the sign. Using $$\vec v_{\text{rot}}=\dot\rho\,\hat\rho+\rho\dot\phi\,\hat\phi=(v_0,\,-\omega\rho)$$ in polar components, the Coriolis acceleration $$-2\vec\omega\times\vec v_{\text{rot}}$$ has radial part $$-2\omega\rho\dot\phi=-2\omega^2\rho$$ and transverse part $$-2\omega\dot\rho=-2\omega v_0$$. Adding the contributions component by component:

$$
\text{centrifugal} + \text{Coriolis}:\quad
a_\rho=\underbrace{\omega^2\rho}_{\text{cf}}\underbrace{-2\omega^2\rho}_{\text{Cor, radial}}=-\omega^2\rho,\qquad
a_\phi=\underbrace{0}_{\text{cf}}\underbrace{-2\omega v_0}_{\text{Cor, transv}}=-2\omega v_0,
$$

matching the kinematics exactly. So the apparent inward bending near large $$\rho$$ is Coriolis overpowering centrifugal, and the transverse sweep that curls the path backward is pure Coriolis — the same force that organizes cyclones.

</div>

<div class="theorem-box">

**Example.** Two large masses $$M_1>M_2$$ orbit their common center of mass on circular orbits with separation $$a$$ and angular velocity $$\omega$$, where Kepler gives $$\omega^2=G(M_1+M_2)/a^3$$. A test particle of negligible mass moves in their gravity. Work in the frame co-rotating at $$\omega$$, in which $$M_1$$ and $$M_2$$ are fixed. Find the equilibrium points and characterize their stability.

Because rotation is steady, the energetics are governed entirely by the **effective potential** (per unit mass) combining the two gravitational wells and the centrifugal term:

$$
\,\Phi_{\text{eff}}(\vec\rho)=-\frac{GM_1}{r_1}-\frac{GM_2}{r_2}-\tfrac12\,\omega^2\rho^2\,,
$$

where $$r_1,r_2$$ are distances to the two masses and $$\rho$$ is distance to the rotation axis through the barycenter. Equilibria (places a particle can sit at rest in the rotating frame) are stationary points $$\nabla\Phi_{\text{eff}}=0$$, because Coriolis $$\propto\vec v_{\text{rot}}$$ vanishes for a particle momentarily at rest. There are five, the **Lagrange points**.

**Collinear points (L1, L2, L3).** On the line through the two masses, by symmetry the gradient is purely along that line; setting it to zero gives a quintic, but the geometry is clear: L1 sits between the masses, L2 beyond the smaller mass $$M_2$$, L3 beyond the larger mass $$M_1$$. For the small mass ratio $$\mu=M_2/(M_1+M_2)\ll1$$, L1 and L2 lie at distance $$\approx a\,(\mu/3)^{1/3}$$ from $$M_2$$ (the Hill radius), and L3 lies almost diametrically opposite $$M_2$$ at $$r_1\approx a\,(1+\tfrac{5}{12}\mu)$$. Along the line, $$\Phi_{\text{eff}}$$ has a *maximum* (the two wells plus the inverted centrifugal parabola all curve down outward there), so the collinear points are **saddles**: stable against transverse displacement but unstable along the line. They are equilibria you can park at only with active station-keeping (e.g. the JWST at Sun–Earth L2).

**Equilateral points (L4, L5).** Remarkably, the two points forming *equilateral triangles* with $$M_1$$ and $$M_2$$ ($$r_1=r_2=a$$) are always equilibria, independent of the masses. Quick check: at $$r_1=r_2=a$$ each gravitational pull has magnitude $$GM_i/a^2$$ directed toward $$M_i$$; their vector sum points toward the barycenter with magnitude $$G(M_1+M_2)/a^2\cdot(\rho/a)$$ after geometry, which is exactly $$\omega^2\rho$$ — balancing centrifugal. So $$\nabla\Phi_{\text{eff}}=0$$ there.

**The Coriolis paradox at L4/L5.** Examining the second derivatives shows L4 and L5 are *maxima* of $$\Phi_{\text{eff}}$$ — yet they are observed to be **stable** (the Trojan asteroids of Jupiter, the Sun–Jupiter L4/L5 clouds). How can a particle sit stably at a potential maximum? Because $$\Phi_{\text{eff}}$$ governs only the conservative part; the moment the particle drifts and acquires velocity, **Coriolis** $$-2m\,\vec\omega\times\vec v_{\text{rot}}$$ deflects it sideways and curls its path into a small loop instead of letting it roll off the hilltop. This is the same velocity-dependent steering seen in the cyclotron motion of a charge in a magnetic field ($$\vec\omega$$ playing the role of $$\vec B$$). Linearizing about L4 gives the stability condition

$$
\frac{M_1}{M_2}\ \gtrsim\ \frac{1}{2}\left(25+\sqrt{621}\right)\approx 24.96,
$$

i.e. L4/L5 are stable whenever one body is at least $$\sim25$$ times heavier than the other — comfortably satisfied by Sun–Jupiter ($$\sim1047$$) and Earth–Moon ($$\sim81$$). It is a beautiful, exam-worthy illustration of the closing theme: **centrifugal sets where the equilibria are, Coriolis decides whether they hold.**

</div>

---

:::equations
| Idea | Equation and conditions |
| --- | --- |
| Transport theorem | $$(d\vec A/dt)_{\rm inertial}=(d\vec A/dt)_{\rm rot}+\vec\omega\times\vec A$$ |
| Translational pseudo-force | $$-m\vec a_O$$ |
| Centrifugal pseudo-force | $$-m\vec\omega\times(\vec\omega\times\vec r)$$ |
| Coriolis pseudo-force | $$-2m\vec\omega\times\vec v_{\rm rot}$$ |
| Euler pseudo-force | $$-m\dot{\vec\omega}\times\vec r$$ |
:::

---

[Advanced Mechanics overview](/notes/physics/advanced-mechanics-fluids/advmech/) · [Previous: Rigid-Body Dynamics](/notes/physics/advanced-mechanics-fluids/rigid-body-dynamics/)

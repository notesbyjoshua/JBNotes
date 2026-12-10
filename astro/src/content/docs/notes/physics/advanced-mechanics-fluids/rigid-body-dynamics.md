---
title: "Rigid-Body Dynamics"
description: "Physics Olympiad notes on inertia tensors, principal axes, Euler equations, precession, torque-free motion, and rigid-body impacts."
sidebar:
  order: 4
---

## Rigid-body dynamics

### The inertia tensor and principal axes

For a body rotating with angular velocity $$\vec\omega$$ about a point $$O$$, each mass element at $$\vec r$$ moves with $$\vec v=\vec\omega\times\vec r$$ and carries angular momentum $$\vec r\times m\vec v$$. Summing and expanding the double cross product $$\vec r\times(\vec\omega\times\vec r)=\omega r^2-\vec r(\vec r\cdot\vec\omega)$$ gives a **linear** map from $$\vec\omega$$ to $$\vec L$$:

$$
L_i=\sum_j I_{ij}\,\omega_j,\qquad
I_{ij}=\sum_m m\left(r^2\delta_{ij}-r_i r_j\right),
$$

a real symmetric matrix called the **inertia tensor** $$\mathbf I$$. The diagonal entries $$I_{xx}=\sum m(y^2+z^2)$$ are the ordinary moments of inertia about each axis; the off-diagonal entries $$I_{xy}=-\sum m\,xy$$ are the **products of inertia**.

Unlike the fixed-axis cases emphasized in AP physics, **$$\vec L$$ is generally not parallel to $$\vec\omega$$.** A matrix sends a vector to a parallel vector only along its eigenvectors, so $$\vec L\parallel\vec\omega$$ only for special spin directions.

*What the products of inertia mean physically.* Imagine a rigid body spinning at constant $$\vec\omega$$ on a fixed shaft. If $$I_{xy}\neq0$$ for the shaft axis, then $$\vec L$$ is tilted off the axis and, since the body carries $$\vec L$$ around with it, $$\vec L$$ sweeps out a cone once per revolution. But $$\vec L$$ is constant in the body and rotating in space means $$d\vec L/dt=\vec\omega\times\vec L\neq0$$, which by $$\vec\tau=d\vec L/dt$$ demands a *torque* — supplied by the bearings as a rotating sideways force. This is dynamic imbalance: a wheel can be statically balanced (center of mass on the axis) yet still shake the bearings because its products of inertia don't vanish. Tire shops fix it by adding small weights to zero out $$I_{xz}$$ and $$I_{yz}$$.

*Principal axes.* Since $$\mathbf I$$ is real symmetric, it has three mutually orthogonal eigenvectors, the **principal axes**, with real eigenvalues $$I_1,I_2,I_3$$, the **principal moments**. In that frame the tensor is diagonal,

$$
\mathbf I=\begin{pmatrix}I_1&0&0\\0&I_2&0\\0&0&I_3\end{pmatrix},\qquad \vec L=(I_1\omega_1,\,I_2\omega_2,\,I_3\omega_3).
$$

Spin purely about a principal axis and $$\vec L\parallel\vec\omega$$: the products of inertia vanish, the bearings feel no rotating load, and the spin is "balanced." Any axis of symmetry is automatically principal, which lets you read off principal axes by inspection for symmetric bodies. The **parallel-axis theorem** $$I=I_{\text{cm}}+Md^2$$ (proved on the AP pages) shifts the reference point for a single moment; its tensor version is $$I_{ij}=I_{ij}^{\text{cm}}+M(d^2\delta_{ij}-d_id_j)$$. For **rolling without slipping** the contact constraint $$v_{\text{cm}}=\omega R$$ links translation and rotation, with kinetic energy $$\tfrac12 Mv_{\text{cm}}^2+\tfrac12 I_{\text{cm}}\omega^2$$.

<div class="theorem-box">

**Example.** A uniform cube of mass $$M$$ and side $$a$$ has its corner at the origin and edges along $$\hat x,\hat y,\hat z$$. Find its inertia tensor about the corner, then compute $$\vec L$$ when it spins about the edge $$\hat x$$ and when it spins about the body diagonal, and in each case find the angle between $$\vec L$$ and $$\vec\omega$$.

By symmetry of the cube under permuting axes, all three diagonal entries are equal. With uniform density $$\rho=M/a^3$$,

$$
I_{xx}=\rho\!\int_0^a\!\!\int_0^a\!\!\int_0^a (y^2+z^2)\,dx\,dy\,dz=\rho\,a\!\left(\frac{a^3}{3}a+a\frac{a^3}{3}\right)=\frac{2}{3}Ma^2.
$$

Each product of inertia is equal by the same symmetry; take

$$
I_{xy}=-\rho\!\int_0^a\!\!\int_0^a\!\!\int_0^a xy\,dx\,dy\,dz=-\rho\,a\cdot\frac{a^2}{2}\cdot\frac{a^2}{2}=-\frac{1}{4}Ma^2.
$$

So about the corner,

$$
\mathbf I=Ma^2\begin{pmatrix}\tfrac23&-\tfrac14&-\tfrac14\\[2pt]-\tfrac14&\tfrac23&-\tfrac14\\[2pt]-\tfrac14&-\tfrac14&\tfrac23\end{pmatrix}.
$$

**Spin about the edge** $$\vec\omega=\omega\hat x$$. Then $$\vec L=\mathbf I\vec\omega=Ma^2\omega\left(\tfrac23,-\tfrac14,-\tfrac14\right)$$. This is *not* along $$\hat x$$ — the edge is not a principal axis, so spinning a cube on one of its edges is dynamically unbalanced. The angle between $$\vec L$$ and $$\vec\omega=\hat x$$ is

$$
\cos\beta=\frac{\vec L\cdot\hat x\lvert \vec L \rvert}=\frac{2/3}{\sqrt{(2/3)^2+2(1/4)^2}}=\frac{0.6667}{\sqrt{0.4444+0.125}}=\frac{0.6667}{0.7546}=0.8835,
$$

so $$\beta\approx27.9^\circ$$. The bearings must supply a torque to drag this off-axis $$\vec L$$ around.

**Spin about the body diagonal** $$\vec\omega=\dfrac{\omega}{\sqrt3}(1,1,1)$$. Now

$$
\mathbf I\begin{pmatrix}1\\1\\1\end{pmatrix}=Ma^2\begin{pmatrix}\tfrac23-\tfrac14-\tfrac14\\\tfrac23-\tfrac14-\tfrac14\\\tfrac23-\tfrac14-\tfrac14\end{pmatrix}=Ma^2\cdot\frac{1}{6}\begin{pmatrix}1\\1\\1\end{pmatrix}.
$$

The body diagonal is an **eigenvector**: $$\vec L=\tfrac16 Ma^2\,\vec\omega$$ is exactly parallel to $$\vec\omega$$, with principal moment $$I=\tfrac16 Ma^2$$. Physically, the cube has threefold symmetry about its body diagonal, which forces it to be a principal axis (in fact, by symmetry, *any* axis through the corner lying in the plane perpendicular to the diagonal shares the eigenvalue $$\tfrac{2}{3}+\tfrac14=\tfrac{11}{12}$$... — more precisely the other two principal moments are degenerate at $$\tfrac{11}{12}Ma^2$$, since the trace $$2Ma^2=\tfrac16+2\cdot\tfrac{11}{12}$$ checks out). Spinning a cube on a body-diagonal point would be perfectly balanced.

</div>

### Gyroscopic precession

The key rigid-body equation is still $$\vec\tau=d\vec L/dt$$ — but when $$\vec L$$ is large and the torque is *perpendicular* to it, the torque **turns** $$\vec L$$ rather than lengthening it. This explains why a fast-spinning top can precess under gravity instead of toppling.

A non-spinning top falls because gravity's torque creates angular momentum *in the direction of the torque* so it starts to tip. A fast-spinning top already has a huge $$\vec L$$ along its axis. Gravity's torque $$\tau=mgr\sin\theta$$ is horizontal, perpendicular to $$\vec L$$, so $$d\vec L=\vec\tau\,dt$$ adds a horizontal sliver perpendicular to $$\vec L$$. Adding a perpendicular vector to $$\vec L$$ *rotates* it without changing its length: the axis swings sideways (azimuthally) instead of dropping. The "falling" tendency is continuously converted into sideways circulation. The faster the spin, the smaller the fractional change $$d\vec L/L$$ per unit time, hence the slower the precession. This explains all of the viral reels/videos about how spinning wheels can withstand gravitational effects while non-spinning wheels can't.

### Euler's equations and torque-free motion

To handle a body whose axis itself moves, write $$\vec\tau=d\vec L/dt$$ in a frame *rotating with the body*, where $$\mathbf I$$ is constant. Using $$\left(d\vec L/dt\right)_{\text{space}}=\left(d\vec L/dt\right)_{\text{body}}+\vec\omega\times\vec L$$ and aligning axes with the principal axes ($$L_i=I_i\omega_i$$) gives **Euler's equations**:

$$
I_1\dot\omega_1=(I_2-I_3)\,\omega_2\omega_3,\qquad
I_2\dot\omega_2=(I_3-I_1)\,\omega_3\omega_1,\qquad
I_3\dot\omega_3=(I_1-I_2)\,\omega_1\omega_2,
$$

(plus external torque on the right when present). For **torque-free** motion ($$\vec\tau=0$$) of a non-spherical body, $$\vec L$$ is fixed in space, but $$\vec\omega$$ — generally not parallel to $$\vec L$$ — traces a cone. This is **free precession**, and it is what makes a tumbling phone, a wobbling thrown frisbee, or a misshapen planet behave the way they do.

<div class="theorem-box">

**Example.** A torque-free symmetric body has $$I_1=I_2\equiv I_\perp$$ and symmetry axis moment $$I_3$$. Find the rate at which the spin axis $$\vec\omega$$ wobbles about the symmetry axis (the "body cone"), and the rate the symmetry axis sweeps about the fixed $$\vec L$$ (the "space cone").

With $$I_1=I_2$$, the third Euler equation gives $$I_3\dot\omega_3=(I_1-I_2)\omega_1\omega_2=0$$, so $$\omega_3=\text{const}$$. The first two become

$$
\dot\omega_1=\frac{I_\perp-I_3}{I_\perp}\,\omega_3\,\omega_2,\qquad
\dot\omega_2=-\frac{I_\perp-I_3}{I_\perp}\,\omega_3\,\omega_1.
$$

Define $$\Omega_{\text{body}}\equiv\dfrac{(I_3-I_\perp)}{I_\perp}\,\omega_3$$. Then $$\dot\omega_1=-\Omega_{\text{body}}\,\omega_2$$ and $$\dot\omega_2=\Omega_{\text{body}}\,\omega_1$$, which is simple harmonic: the transverse part $$(\omega_1,\omega_2)$$ rotates at constant magnitude with angular rate $$\Omega_{\text{body}}$$. So **in the body frame**, $$\vec\omega$$ traces a cone about the symmetry axis at rate

$$
\Omega_{\text{body}}=\frac{I_3-I_\perp}{I_\perp}\,\omega_3.
$$

**In space**, $$\vec L$$ is fixed; the symmetry axis precesses about $$\vec L$$. Resolve $$\vec L=I_\perp\vec\omega_\perp+I_3\omega_3\hat e_3$$. The symmetry axis $$\hat e_3$$, the spin $$\vec\omega$$, and $$\vec L$$ are always coplanar, and that plane rotates about $$\vec L$$ at

$$
\Omega_{\text{space}}=\frac{L}{I_\perp},
$$

obtained by noting the transverse component of $$\vec L$$ is $$L_\perp=I_\perp\omega_\perp$$ and the symmetry axis circulates so as to keep $$\vec L$$ fixed. For Earth ($$I_3-I_\perp)/I_\perp\approx 1/305$$, the predicted free-precession (Chandler-wobble) period is $$\sim305$$ days, famously off from the observed $$\sim433$$ days because Earth is not perfectly rigid — a beautiful example of theory exposing the elastic correction.

</div>

The "fast spin → slow effect" theme recurs: with $$I_3\approx I_\perp$$ the body cone is slow, and the symmetry axis nearly coincides with $$\vec\omega$$ and $$\vec L$$, so a well-thrown frisbee or football flies clean; a wobble appears only when spun about an axis off its symmetry axis.

### The tennis-racket (intermediate-axis) theorem

Order the principal moments $$I_1<I_2<I_3$$. Rotation is *stable* about the largest and smallest principal axes but *unstable* about the intermediate one: flip a phone or a tennis racket spun about its middle axis and it tumbles, doing a half-twist. The proof is a linearization of Euler's equations.

<div class="theorem-box">

**Proof (intermediate-axis instability).** Spin nominally about axis 2 (the intermediate axis): $$\omega_2=\Omega$$ large and constant, with tiny perturbations $$\omega_1,\omega_3$$. Euler's torque-free equations are

$$
I_1\dot\omega_1=(I_2-I_3)\omega_2\omega_3,\quad
I_2\dot\omega_2=(I_3-I_1)\omega_3\omega_1,\quad
I_3\dot\omega_3=(I_1-I_2)\omega_1\omega_2.
$$

To first order $$\omega_2\approx\Omega$$ (its equation is second-order small since $$\omega_3\omega_1$$ is a product of small terms). The other two linearize to

$$
\dot\omega_1=\frac{(I_2-I_3)\Omega}{I_1}\,\omega_3,\qquad
\dot\omega_3=\frac{(I_1-I_2)\Omega}{I_3}\,\omega_1.
$$

Differentiate the first and substitute the second:

$$
\ddot\omega_1=\frac{(I_2-I_3)\Omega}{I_1}\,\dot\omega_3
=\frac{(I_2-I_3)(I_1-I_2)\Omega^2}{I_1 I_3}\,\omega_1\equiv\sigma\,\omega_1.
$$

With the **intermediate** axis, $$I_2-I_3<0$$ and $$I_1-I_2<0$$, so their product is **positive** and $$\sigma>0$$: solutions are $$\omega_1\sim e^{\pm\sqrt{\sigma}\,t}$$, **exponential growth** — the tumble. The growth rate is

$$
\sqrt\sigma=\Omega\sqrt{\frac{(I_2-I_3)(I_2-I_1)}{I_1 I_3}}.
$$

For the **largest** axis ($$I_3$$, set $$\omega_3=\Omega$$) or the **smallest** ($$I_1$$), the analogous coefficient is *negative*: $$\sigma<0$$ gives $$\omega\sim e^{\pm i\sqrt{\lvert \sigma \rvert}t}$$, a bounded **oscillation** — the perturbation merely orbits and the spin is stable. Hence stability about the extreme axes, instability about the middle one.

</div>

This same linearization is the rigorous engine behind every "self-righting" toy and the reason satellites are spin-stabilized about their axis of maximum (or minimum) inertia, never the intermediate one.

### Impulsive and rolling rigid-body dynamics

Olympiad problems often combine the translational momentum law $$\vec F=M\dot{\vec v}_{\text{cm}}$$ with the rotational law $$\vec\tau_{\text{cm}}=d\vec L_{\text{cm}}/dt$$. Keeping *both* books simultaneously is the whole game.

<div class="theorem-box">

**Example.** A uniform ball of mass $$M$$, radius $$R$$, moment $$I=\tfrac25 MR^2$$ rests on a table. A horizontal cue strikes it with impulse $$J$$ at a height $$h$$ *above the table*. Find the $$h$$ for which the ball immediately rolls without slipping, taking no impulse from friction.

The horizontal impulse sets the center-of-mass speed:

$$
J=Mv_{\text{cm}}\;\Rightarrow\;v_{\text{cm}}=\frac{J}{M}.
$$

The impulse acts a height $$h-R$$ above the *center*, so its angular impulse about the center is $$J(h-R)$$, setting the spin:

$$
J(h-R)=I\omega=\tfrac25 MR^2\,\omega\;\Rightarrow\;\omega=\frac{5J(h-R)}{2MR^2}.
$$

Immediate rolling without any frictional correction requires $$v_{\text{cm}}=\omega R$$ at the instant of the strike:

$$
\frac{J}{M}=\frac{5J(h-R)}{2MR^2}\cdot R=\frac{5J(h-R)}{2MR}.
$$

Cancel $$J/M$$:

$$
1=\frac{5(h-R)}{2R}\;\Rightarrow\;h-R=\frac{2R}{5}\;\Rightarrow\;h=\frac{7}{5}R.
$$

So the cue must strike at $$\tfrac75R$$ above the cloth — equivalently $$\tfrac25R$$ above center. Hit lower and the ball slides forward (friction must then spin it up); hit higher and it overspins ("topspin," friction slows the surplus). The special height $$h-R=I/(MR)=k^2/R$$, the radius of gyration squared over $$R$$, is the **center of percussion** about the contact point: striking there delivers no jolt to the contact.

</div>

When the strike is *not* at the magic height, friction must reconcile spin and translation.

<div class="theorem-box">

**Example.** A ball ($$I=\tfrac25 MR^2$$) is launched along a table with speed $$v_0$$ and zero spin (a "stun shot"). Kinetic friction $$\mu$$ acts backward until rolling begins. Find the final speed, the time to roll, and the distance slid.

While sliding, the contact point moves forward, so kinetic friction $$f=\mu Mg$$ acts **backward**. Translation:

$$
M\dot v=-\mu Mg\;\Rightarrow\;v(t)=v_0-\mu g\,t.
$$

Friction also torques the ball about its center (lever arm $$R$$), spinning it up forward:

$$
I\dot\omega=fR=\mu MgR\;\Rightarrow\;\dot\omega=\frac{\mu MgR}{\tfrac25 MR^2}=\frac{5\mu g}{2R},\qquad \omega(t)=\frac{5\mu g}{2R}\,t.
$$

Rolling begins when $$v=\omega R$$:

$$
v_0-\mu g\,t=\frac{5\mu g}{2R}\,t\,R=\frac{5}{2}\mu g\,t
\;\Rightarrow\;v_0=\frac{7}{2}\mu g\,t\;\Rightarrow\;t^*=\frac{2v_0}{7\mu g}.
$$

The final (rolling) speed:

$$
v_f=v_0-\mu g\,t^*=v_0-\mu g\cdot\frac{2v_0}{7\mu g}=\frac{5}{7}v_0.
$$

The sliding distance:

$$
d=v_0 t^*-\tfrac12\mu g\,t^{*2}
=v_0\frac{2v_0}{7\mu g}-\tfrac12\mu g\frac{4v_0^2}{49\mu^2g^2}
=\frac{2v_0^2}{7\mu g}-\frac{2v_0^2}{49\mu g}=\frac{12\,v_0^2}{49\,\mu g}.
$$

</div>

---

:::equations
| Idea | Equation and conditions |
| --- | --- |
| Angular momentum | $$\vec L=\mathbf I\vec\omega$$, evaluated about the stated point |
| Rotational energy | $$T_{\rm rot}=\tfrac12\vec\omega\cdot\mathbf I\vec\omega$$ |
| Torque | $$\vec\tau=d\vec L/dt$$ in an inertial frame about a fixed point or the center of mass |
| Steady fast-spin precession | $$\Omega_p=\tau/(L\sin\theta)$$ in the approximation used here |
:::

---

[Advanced Mechanics overview](/notes/physics/advanced-mechanics-fluids/advmech/) · [Previous: Small Oscillations](/notes/physics/advanced-mechanics-fluids/small-oscillations/) · [Next: Non-Inertial Frames and Relative Motion](/notes/physics/advanced-mechanics-fluids/non-inertial-frames/)

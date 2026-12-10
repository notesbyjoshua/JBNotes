---
title: "Unit 4: Linear Momentum and Impulse"
description: "AP Physics C Mechanics notes on linear momentum, impulse, collisions, center of mass, conservation laws, and systems."
sidebar:
  order: 4
---

:::variables
- $$\vec{p}$$ = linear momentum (Units: $$\text{kg}\cdot\text{m/s}$$)
- $$\vec{J}$$ = impulse (Units: $$\text{N}\cdot\text{s}$$)
- $$\vec{F}_{\text{net}}$$ = net external force
- $$M$$ = total mass of a system
- $$\vec{r}_{\text{cm}}$$ = center-of-mass position
- $$\vec{v}_{\text{cm}}$$ = center-of-mass velocity
:::

---

## Linear Momentum

<div class="theorem-box">

**Definition.** The linear momentum of a particle is defined to be

$$
\vec{p} = m\vec{v}.
$$

</div>

Momentum is defined to be a vector (since $$\vec{v}$$ is one), so the components must be conserved independently by axis, much like how force or velocity are. Using the property that $$a=\frac{dv}{dt}$$, Newton's second law alternatively be written as

$$
\vec{F}_{\text{net}} = m\vec{a}=\frac{m d\vec{v}}{dt}=\frac{d(m\vec{v})}{dt}=\frac{d\vec{p}}{dt}.
$$

For constant mass, this reduces to $$\vec{F}_{\text{net}} = m\frac{d\vec{v}}{dt}$$. However, the momentum form is the more fundamental statement of Newton's second law (in fact, it was the original statement of the law!), and it is essential whenever mass is not constant, such as a rocket burning fuel or a rope piling onto the ground.

Intuitively, momentum measures how hard it is to stop something because of **both mass and velocity**. A slow truck and a fast baseball can both have large momentum, but for different reasons.

<div class="theorem-box">

**Example.** A $$0.15\ \text{kg}$$ baseball moving at $$40\ \text{m/s}$$ and a $$1200\ \text{kg}$$ car moving at $$0.0050\ \text{m/s}$$ have the same speed? The same kinetic energy? The same momentum? Compare their momenta and kinetic energy.

The baseball's momentum is

$$
p_{\text{ball}}=mv=(0.15)(40)=6.0\ \text{kg}\cdot\text{m/s}.
$$

The car's momentum is

$$
p_{\text{car}}=(1200)(0.0050)=6.0\ \text{kg}\cdot\text{m/s}.
$$

They have the same momentum even though their speeds are very different. Momentum depends on both mass and velocity, so both matter when analyzing a collision.

Their kinetic energies are very different:

$$
K_{\text{ball}}=\frac{1}{2}(0.15)(40)^2=120\ \text{J},
$$

while

$$
K_{\text{car}}=\frac{1}{2}(1200)(0.0050)^2=0.015\ \text{J}.
$$

So equal momentum does **not** mean equal kinetic energy.

</div>

---

## Impulse

<div class="theorem-box">

**Impulse** is defined to be the change in momentum caused by a force acting over time:

$$
\vec{J} = \Delta \vec{p}
$$

</div>

<div class="theorem-box">

**Theorem (Impulse-Momentum Theorem).**: The impulse of an object is equal to the force accumulating over time, or equivalently:

$$
\int_{t_i}^{t_f}\vec{F}_{\text{net}}\,dt
=\Delta \vec p.
$$

</div>

<div class="theorem-box">

**Proof (Impulse-Momentum Theorem).** Start with Newton's second law in momentum form:

$$
\vec{F}_{\text{net}}=\frac{d\vec{p}}{dt}.
$$

Multiply by $$dt$$:

$$
\vec{F}_{\text{net}}\,dt=d\vec{p}.
$$

Integrate over the time interval of the interaction:

$$
\int_{t_i}^{t_f}\vec{F}_{\text{net}}\,dt
=\int_{\vec p_i}^{\vec p_f}d\vec p.
$$

The right side is just the change in momentum:

$$
\int_{t_i}^{t_f}\vec{F}_{\text{net}}\,dt
=\vec p_f-\vec p_i
=\Delta \vec p.
$$

By definition, the integral of force over time is impulse, so $$\vec J=\Delta\vec p$$.

</div>

Equivalently, over a period of time,

$$
\vec{J} = \vec{F}_{\text{avg}}\Delta t.
$$

On a force-time graph, impulse is the signed area under the curve. This is the time-domain analog of how work is the area under a force-position graph in [Unit 3](/notes/ap/ap-physics-c-mechanics/work/). During a collision, the peak force may be hard to model, but the impulse can often be found from the initial and final momenta, since $$\vec{J}=\Delta\vec{p}$$ does not care about the detailed shape of $$\vec{F}(t)$$.

```tikz
\usepackage{pgfplots}
\pgfplotsset{compat=1.16}
\begin{tikzpicture}
\begin{axis}[axis lines=left,width=8cm,height=5cm,xmin=0,xmax=6,ymin=0,ymax=5,xlabel={$t$},xtick=\empty,ytick=\empty]
\addplot[fill=blue!18, draw=none, domain=0:5.5, samples=120] {0.35+3.7*exp(-0.55*(x-2.8)^2)} \closedcycle;
\addplot[blue,very thick,domain=0:5.5,samples=120] {0.35+3.7*exp(-0.55*(x-2.8)^2)};
\draw[dashed] (axis cs:5.5,0) -- (axis cs:5.5,0.55);
\node at (axis cs:2.8,1.4) {impulse};
\node[anchor=north west] at (axis cs:0,5) {$F$};
\end{axis}
\end{tikzpicture}
```

It is also useful to define the **average force** over a collision:

$$
\vec{F}_{\text{avg}} = \frac{\vec{J}}{\Delta t} = \frac{\Delta \vec{p}}{\Delta t}.
$$

The average force is the constant force that would deliver the same impulse over the same time, even if the actual force varies.

:::tip
A longer contact time (a "follow-through," an airbag, bent knees on landing) reduces the peak force for a fixed change in momentum, thus effectively "softening" the impact.
:::

<div class="theorem-box">

**Example.** A $$0.50\ \text{kg}$$ ball moving at $$4.0\ \text{m/s}$$ to the right strikes a wall. The wall pushes back with a force that rises linearly from $$0$$ to a peak of $$200\ \text{N}$$ over $$0.010\ \text{s}$$, then falls linearly back to $$0$$ over the next $$0.010\ \text{s}$$. Find the ball's velocity after contact and the average force.

The impulse is the area under the $$F$$-$$t$$ graph, which is a triangle of base $$0.020\ \text{s}$$ and height $$200\ \text{N}$$:

$$
J = \tfrac{1}{2}(0.020)(200) = 2.0\ \text{N}\cdot\text{s}.
$$

Take rightward as positive. The wall pushes left, so the impulse on the ball is $$J = -2.0\ \text{N}\cdot\text{s}$$. Using $$J=\Delta p = m(v_f - v_i)$$,

$$
v_f = v_i + \frac{J}{m} = 4.0 + \frac{-2.0}{0.50} = 4.0 - 4.0 = 0\ \text{m/s}.
$$

The ball is brought exactly to rest. The average force is

$$
F_{\text{avg}} = \frac{J}{\Delta t} = \frac{-2.0}{0.020} = -100\ \text{N},
$$

half the peak force, as expected for a triangular pulse. The instantaneous force reached $$200\ \text{N}$$, but the *average* force is what determines the net momentum change.

</div>

<div class="theorem-box">

**Example.** A stream of identical balls, each of mass $$m = 0.10\ \text{kg}$$, flies horizontally at $$v = 20\ \text{m/s}$$ and strikes a wall. The balls hit at a rate of $$n = 5$$ balls per second and rebound straight back with the same speed (elastic bounce). Find the average force the wall exerts on the stream, and the force the stream exerts on the wall.

Each ball reverses its velocity, so the change in momentum of one ball is

$$
\Delta p_{\text{one}} = m(-v) - m(v) = -2mv = -2(0.10)(20) = -4.0\ \text{kg}\cdot\text{m/s}.
$$

In one second, $$n = 5$$ balls bounce, so the total momentum change delivered by the wall per second is

$$
\frac{\Delta p_{\text{total}}}{\Delta t} = n\,\Delta p_{\text{one}} = 5(-4.0) = -20\ \text{N}.
$$

The wall pushes back on the stream with an average force of $$20\ \text{N}$$ opposing the incoming motion. By Newton's third law, the stream pushes on the wall with $$20\ \text{N}$$ in the direction of incoming travel. Note that if the balls instead *stuck* to the wall (no rebound), each $$\Delta p_{\text{one}}$$ would be only $$-mv$$, giving half the force: rebounding transfers twice the momentum of sticking. This same reasoning, written as $$F = \dot{m}\,v$$ for a continuous mass flow rate, handles water from a hose or gas from a thruster.

</div>

### Variable-Mass Systems

In a variable-mass momentum problem, the mass of the object you are tracking changes with time. When differentiating momentum, remember that it is a product:

$$
\vec p=m\vec v.
$$

So if $$m$$ changes,

$$
\frac{d\vec p}{dt}
=m\frac{d\vec v}{dt}+\vec v\frac{dm}{dt}
$$

by the product rule. That extra $$\vec v\,dm/dt$$ term is the part that is easy to forget. It represents momentum changing because mass is being added or removed, even if the velocity of the object itself is not changing at that instant.

However, for an **open system**, $$\vec F_{\text{ext}}=d(m\vec v)/dt$$ is not automatically enough unless you are careful about the velocity of the entering or leaving mass. A good strategy is:

:::strategy
1. Decide what object/system you are tracking.
2. Write the momentum of that system as $$m(t)\vec v(t)$$.
3. Use the product rule: $$d(m\vec v)/dt=m\,d\vec v/dt+\vec v\,dm/dt$$.
4. Account for the momentum carried in or out by entering/leaving mass.
5. Keep signs consistent: mass entering has $$dm/dt>0$$ for your chosen system; mass leaving has $$dm/dt<0$$.
:::

For example, if a cart collects falling sand that has no horizontal velocity before landing, there is no external horizontal force, but the cart's horizontal momentum is spread over more mass. If a rocket ejects exhaust backward, the rocket gains forward momentum because the exhaust carries backward momentum away.

<div class="theorem-box">

**Example.** A cart of initial mass $$m_0$$ moves frictionlessly at speed $$v_0$$. It passes under a hopper that drops sand vertically into the cart at constant rate $$\lambda$$, so the sand has zero horizontal velocity before landing. Find the cart's speed $$v(t)$$ after time $$t$$.

Track the cart plus the sand already inside it. The mass is

$$
m(t)=m_0+\lambda t.
$$

There is no external horizontal force, and the incoming sand brings in zero horizontal momentum. Therefore the horizontal momentum of the cart-plus-collected-sand stays constant:

$$
m(t)v(t)=m_0v_0.
$$

So

$$
v(t)=\frac{m_0v_0}{m_0+\lambda t}.
$$

You can also see this from the product rule. Since horizontal momentum is constant,

$$
\frac{d}{dt}(mv)=0.
$$

Using the product rule,

$$
m\frac{dv}{dt}+v\frac{dm}{dt}=0.
$$

Here $$dm/dt=\lambda$$, so

$$
\frac{dv}{dt}=-\frac{\lambda}{m}v.
$$

The cart slows down not because an external horizontal force pulls it backward, but because it must share its horizontal momentum with newly added mass.

</div>

<div class="theorem-box">

**Example.** Suppose a rocket in space (so assume there is no gravity or other effects) ejects fuel backward at constant relative speed $$u$$. If the rocket's mass changes from $$m_0$$ to $$m_f$$, find its change in speed $$\Delta v$$.

Take the rocket's forward direction as positive. At some instant, the rocket has mass $$m$$ and speed $$v$$. It ejects a small positive amount of fuel $$dM$$ backward relative to the rocket, so the rocket's mass becomes $$m-dM$$ and its speed becomes $$v+dv$$. The exhaust moves at speed $$v-u$$ in the inertial frame.

With no external force, conserve momentum over this tiny interval:

$$
mv=(m-dM)(v+dv)+dM(v-u).
$$

Expand the right side:

$$
mv=mv+m\,dv-v\,dM-dM\,dv+dM\,v-u\,dM.
$$

The terms $$-v\,dM$$, $$dM\,v$$, and $$mv$$ cancel. The product $$dM\,dv$$ is second-order small, so we can ignore it:

$$
m\,dv=u\,dM.
$$

Since $$dM=-dm$$, where $$dm$$ is the change in rocket mass,

$$
m\,dv=-u\,dm.
$$

Separate variables:

$$
dv=-u\frac{dm}{m}.
$$

Integrate from initial mass $$m_0$$ to final mass $$m_f$$:

$$
\Delta v
=-u\int_{m_0}^{m_f}\frac{dm}{m}
=u\ln\left(\frac{m_0}{m_f}\right).
$$

So the ideal rocket equation is

$$
\Delta v=u\ln\left(\frac{m_0}{m_f}\right).
$$

The logarithm appears because each bit of fuel gives a larger speed gain later, when the rocket has less remaining mass.

</div>

---

## Conservation of Momentum

For a system of particles,

$$
\frac{d\vec{P}_{\text{sys}}}{dt} = \sum \vec{F}_{\text{ext}}.
$$

If the net external force on the system is zero, or if its impulse is negligible during the event,

$$
\vec{P}_{i} = \vec{P}_{f}.
$$

Internal forces cancel in pairs by Newton's third law, so they cannot change the total momentum of the system. They can, however, redistribute momentum among the objects inside the system.

<div class="theorem-box">

**Proof (Conservation of Momentum).** For a system of particles, the total momentum is

$$
\vec{P}_{\text{sys}}=\sum_i \vec{p}_i.
$$

Differentiate:

$$
\frac{d\vec{P}_{\text{sys}}}{dt}=\sum_i \frac{d\vec{p}_i}{dt}.
$$

For each particle, Newton's second law says

$$
\frac{d\vec{p}_i}{dt}=\vec{F}_{i,\text{net}}.
$$

The forces on all particles can be split into external forces and internal forces. Internal forces occur in equal-and-opposite pairs:

$$
\vec{F}_{i\text{ on }j}=-\vec{F}_{j\text{ on }i}.
$$

When summed over the whole system, those internal pairs cancel. Therefore

$$
\frac{d\vec{P}_{\text{sys}}}{dt}=\sum \vec{F}_{\text{ext}}.
$$

If $$\sum \vec{F}_{\text{ext}}=0$$, then $$d\vec{P}_{\text{sys}}/dt=0$$, so total momentum is constant:

$$
\vec{P}_i=\vec{P}_f.
$$

</div>

### Isolated and non-isolated systems

An **isolated system** exchanges neither matter nor interactions with its surroundings. For momentum calculations, the condition we need is specifically zero **net external impulse** over the interval. Individual external forces can be present and cancel, or their combined impulse can be negligible during a short collision. This is the sense in which a system is often called isolated in a collision model.

A **non-isolated system** receives an external impulse, so its momentum changes by

$$
\vec P_f-\vec P_i=\vec J_{\rm ext}.
$$

An internal push can redistribute momentum between objects but cannot change the total. Changing the system boundary changes which forces are external: a spring force is external to one cart but internal to two carts connected by that spring. For an open system, also track the momentum carried across the boundary by mass.

### Momentum and Collisions in Two Dimensions

In two dimensions (or even three), conserve components separately:

$$
\sum p_{x,i} = \sum p_{x,f}, \qquad \sum p_{y,i} = \sum p_{y,f}.
$$

Momentum may be conserved in one direction but not another. Check the external impulse in each component before writing a conservation equation.

<div class="theorem-box">

**Example.** A cart of mass $$M$$ travels horizontally at speed $$v_0$$ on a frictionless level track. A water packet of mass $$m$$ falls vertically into it with downward speed $$w$$ and stays in the cart. Find the cart's final speed and explain which momentum components are conserved during capture.

For the fixed system consisting of the cart and this water packet, horizontal external impulse is zero, so

$$
Mv_0=(M+m)v_f\quad\Longrightarrow\quad v_f=\frac{Mv_0}{M+m}.
$$

Taking upward positive, initial vertical momentum is $$-mw$$ and final vertical momentum is zero. The track supplies an upward impulse in addition to balancing weight, so vertical momentum is not conserved. The net vertical external impulse is $$+mw$$. Horizontal conservation does not imply full vector conservation.

</div>

<div class="theorem-box">

**Example.** A $$0.20\ \text{kg}$$ puck moving east at $$5.0\ \text{m/s}$$ strikes a stationary $$0.30\ \text{kg}$$ puck. After the collision the $$0.20\ \text{kg}$$ puck moves at $$3.0\ \text{m/s}$$ at $$37^\circ$$ north of east. Find the velocity (magnitude and direction) of the $$0.30\ \text{kg}$$ puck.

Conserve momentum in each direction. Initial momentum is entirely along $$x$$ (east): $$p_x = (0.20)(5.0) = 1.0\ \text{kg}\cdot\text{m/s}$$, $$p_y = 0$$.

The $$0.20\ \text{kg}$$ puck afterward has components

$$
p_{1fx} = (0.20)(3.0)\cos 37^\circ = (0.20)(3.0)(0.799) = 0.479,
$$

$$
p_{1fy} = (0.20)(3.0)\sin 37^\circ = (0.20)(3.0)(0.602) = 0.361.
$$

For the $$0.30\ \text{kg}$$ puck, conservation gives

$$
p_{2fx} = 1.0 - 0.479 = 0.521, \qquad p_{2fy} = 0 - 0.361 = -0.361.
$$

Its velocity components are $$v_{2fx} = 0.521/0.30 = 1.74\ \text{m/s}$$ and $$v_{2fy} = -0.361/0.30 = -1.20\ \text{m/s}$$. The speed is

$$
v_{2f} = \sqrt{1.74^2 + 1.20^2} = \sqrt{3.03 + 1.44} = 2.11\ \text{m/s},
$$

at an angle below the east axis of

$$
\theta = \tan^{-1}\!\left(\frac{1.20}{1.74}\right) = 34.6^\circ \text{ south of east}.
$$

The struck puck recoils to the opposite side, balancing the $$y$$-momentum that the first puck gained.

</div>

To test the variable-mass argument yourself, Practice FRQ 4 asks you to derive the rocket equation from the exhaust velocity in the ground frame, then include gravity during a finite burn.

---

## Collisions

Collisions often occur over a short enough time that the net external impulse is negligible. Then total momentum is conserved for the colliding system, although kinetic energy may or may not be conserved. Always check the external impulse rather than assuming every collision is isolated.

### Elastic collisions

An **elastic collision** conserves both momentum and kinetic energy:

$$
\vec{P}_i = \vec{P}_f, \qquad K_i = K_f.
$$

For a one-dimensional elastic collision between masses $$m_1$$ and $$m_2$$, conservation of momentum and kinetic energy imply that the relative speed reverses:

$$
v_{1i}-v_{2i}=-(v_{1f}-v_{2f}).
$$

Solving with momentum conservation gives

$$
v_{1f}=\frac{m_1-m_2}{m_1+m_2}v_{1i}+\frac{2m_2}{m_1+m_2}v_{2i},
$$

$$
v_{2f}=\frac{2m_1}{m_1+m_2}v_{1i}+\frac{m_2-m_1}{m_1+m_2}v_{2i}.
$$

The proof for the final velocities is left to the reader as an exercise.

<div class="theorem-box">

**Proof (Relative Speed Reversal in a 1D Elastic Collision).** Momentum conservation gives

$$
m_1v_{1i}+m_2v_{2i}=m_1v_{1f}+m_2v_{2f}.
$$

Rearrange:

$$
m_1(v_{1i}-v_{1f})=m_2(v_{2f}-v_{2i}).
$$

Kinetic energy conservation gives

$$
\frac{1}{2}m_1v_{1i}^2+\frac{1}{2}m_2v_{2i}^2
=
\frac{1}{2}m_1v_{1f}^2+\frac{1}{2}m_2v_{2f}^2.
$$

Rearrange and factor:

$$
m_1(v_{1i}^2-v_{1f}^2)=m_2(v_{2f}^2-v_{2i}^2),
$$

$$
m_1(v_{1i}-v_{1f})(v_{1i}+v_{1f})
=
m_2(v_{2f}-v_{2i})(v_{2f}+v_{2i}).
$$

Divide this equation by the rearranged momentum equation:

$$
v_{1i}+v_{1f}=v_{2f}+v_{2i}.
$$

Move terms:

$$
v_{1i}-v_{2i}=-(v_{1f}-v_{2f}).
$$

So the relative velocity after the collision is the negative of the relative velocity before the collision.

</div>

:::strategy
1. Conserve momentum in one dimension.
2. Use the relative-speed reversal $$v_{1i}-v_{2i}=-(v_{1f}-v_{2f})$$ instead of expanding kinetic energy.
3. Solve the two linear equations.
:::

Useful shortcuts:

- Equal masses in 1D exchange velocities.
- If a light object elastically hits a much heavier stationary object (usually denoted by $$m << M$$), the light object rebounds with nearly the same speed.
- If a heavy object elastically hits a much lighter stationary object, the heavy object barely changes speed and the light object leaves at nearly twice the heavy object's speed.

<div class="theorem-box">

**Example.** A $$3.0\ \text{kg}$$ cart moving right at $$5.0\ \text{m/s}$$ elastically collides with a $$1.0\ \text{kg}$$ cart moving left at $$2.0\ \text{m/s}$$. Find both final velocities.

Use the 1D elastic formulas:

$$
v_{1f}=\frac{m_1-m_2}{m_1+m_2}v_{1i}+\frac{2m_2}{m_1+m_2}v_{2i},
$$

$$
v_{2f}=\frac{2m_1}{m_1+m_2}v_{1i}+\frac{m_2-m_1}{m_1+m_2}v_{2i}.
$$

With $$m_1=3.0$$, $$m_2=1.0$$, $$v_{1i}=5.0$$, and $$v_{2i}=-2.0$$,

$$
v_{1f}=\frac{2}{4}(5.0)+\frac{2}{4}(-2.0)=2.5-1.0=1.5\ \text{m/s},
$$

$$
v_{2f}=\frac{6}{4}(5.0)+\frac{-2}{4}(-2.0)=7.5+1.0=8.5\ \text{m/s}.
$$

The lighter cart shoots right quickly because it receives momentum and kinetic energy from the heavier incoming cart.

</div>

<div class="theorem-box">

**Example.** Three identical smooth disks lie on a frictionless table. Two disks are initially at rest and touching. A third disk is launched with speed $$v$$ directly toward the midpoint of the two stationary disks, so all three disks collide simultaneously and elastically. Find the final velocity of the originally moving disk.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,calc}
\begin{tikzpicture}[>=Stealth, font=\small, scale=0.78]
\coordinate (A) at (0,-0.62);
\coordinate (B) at (0,0.62);
\coordinate (C) at (-2.75,0);
\draw[fill=gray!15] (A) circle (0.62);
\draw[fill=gray!15] (B) circle (0.62);
\draw[fill=blue!12] (C) circle (0.62);
\draw[->, very thick, blue] (-4.05,0) -- (-3.4,0) node[midway,above] {$v$};
\end{tikzpicture}
```

By symmetry, the originally moving disk continues along the same axis after the collision. Let its final velocity along the original direction be $$v_f$$, where a negative value means it rebounds backward. Let each of the two originally stationary disks leave with speed $$u$$ along the line of centers. Those directions make $$30^\circ$$ with the original motion, so each contributes $$u\cos30^\circ$$ of forward momentum.

Momentum along the original direction gives

$$
mv=mv_f+2mu\cos30^\circ.
$$

Cancel $$m$$ and use $$2\cos30^\circ=\sqrt{3}$$:

$$
v=v_f+\sqrt{3}u.
$$

Energy is conserved because the collision is perfectly elastic:

$$
\frac{1}{2}mv^2=\frac{1}{2}mv_f^2+2\left(\frac{1}{2}mu^2\right),
$$

so

$$
v^2=v_f^2+2u^2.
$$

From the momentum equation, $$u=(v-v_f)/\sqrt{3}$$. Substitute into energy:

$$
v^2=v_f^2+\frac{2}{3}(v-v_f)^2.
$$

Solving gives two mathematical roots. One is $$v_f=v$$, the no-collision case, so the physical collision root is

$$
v_f=-\frac{v}{5}.
$$

The originally moving disk rebounds with speed $$v/5$$ opposite its initial direction.

</div>

### Inelastic collisions

An **inelastic collision** is a collision that conserves momentum but not kinetic energy. Some mechanical energy becomes internal energy, deformation, heat, or sound. A **perfectly inelastic collision** is the special case where objects stick together after impact:

$$
m_1\vec{v}_{1i}+m_2\vec{v}_{2i} = (m_1+m_2)\vec{v}_f.
$$

The kinetic energy lost in a perfectly inelastic collision can be computed directly:

$$
\Delta K = K_f - K_i = \frac{1}{2}(m_1+m_2)v_f^2 - \left(\frac{1}{2}m_1 v_{1i}^2 + \frac{1}{2}m_2 v_{2i}^2\right).
$$

This loss is maximal among all collisions with the same initial momenta, because sticking together leaves the objects with the least possible kinetic energy consistent with conserved momentum.

// move the paragraph below (everything below this but before the example) to the v_cm section

For inelastic collisions, the most reliable shortcut is to solve for the center-of-mass velocity:

$$
\vec{v}_{\text{cm}}=\frac{\vec{P}_{\text{tot}}}{M_{\text{tot}}}.
$$

In a perfectly inelastic collision, the stuck-together object moves at exactly $$\vec{v}_{\text{cm}}$$. The kinetic energy after sticking is the kinetic energy of the center-of-mass motion; everything else has been converted into internal energy.

<div class="theorem-box">

**Example.** A $$0.20\ \text{kg}$$ puck moving east at $$6.0\ \text{m/s}$$ sticks to a $$0.30\ \text{kg}$$ puck moving north at $$4.0\ \text{m/s}$$. Find the final velocity of the stuck pair and the kinetic energy lost.

Conserve momentum in components. The total mass is $$0.50\ \text{kg}$$. Initial momentum components:

$$
P_x=(0.20)(6.0)=1.2\ \text{kg}\cdot\text{m/s},
$$

$$
P_y=(0.30)(4.0)=1.2\ \text{kg}\cdot\text{m/s}.
$$

Thus the final velocity components are

$$
v_{fx}=\frac{1.2}{0.50}=2.4\ \text{m/s},\qquad
v_{fy}=\frac{1.2}{0.50}=2.4\ \text{m/s}.
$$

The stuck pair moves northeast with speed

$$
v_f=\sqrt{2.4^2+2.4^2}=3.4\ \text{m/s}.
$$

Initial kinetic energy:

$$
K_i=\tfrac12(0.20)(6.0)^2+\tfrac12(0.30)(4.0)^2=3.6+2.4=6.0\ \text{J}.
$$

Final kinetic energy:

$$
K_f=\tfrac12(0.50)(3.4)^2\approx2.9\ \text{J}.
$$

So about $$3.1\ \text{J}$$ is lost to deformation, heat, and sound.

</div>

<div class="theorem-box">

**Example.** A puck of mass $$m$$ moving at speed $$u$$ strikes a stationary puck of mass $$2m$$ on frictionless ice. The first puck leaves at $$60^\circ$$ to its original direction with speed $$v$$. If the collision releases no internal energy, find the largest possible $$v$$ and determine when that upper bound occurs.

Choose $$x$$ along the initial motion. Momentum conservation gives the second puck's velocity:

$$
\vec V=\frac12\left\langle u-\frac v2,-\frac{\sqrt3v}{2}\right\rangle.
$$

Its squared speed is $$(u^2-uv+v^2)/4$$. The final kinetic energy is therefore

$$
K_f=\frac12mv^2+mV^2=\frac m4(u^2-uv+3v^2).
$$

Requiring $$K_f\le K_i=mu^2/2$$ gives $$3v^2-uv-u^2\le0$$. Since $$v\ge0$$,

$$
0\le v\le\frac{1+\sqrt{13}}6u.
$$

The upper bound is the elastic case. Smaller positive speeds correspond to energy loss; $$v=0$$ is the limiting case where the first puck stops, so its outgoing angle is no longer defined.

</div>

---

## Explosions and internal energy release

An explosion converts stored internal energy into kinetic energy. It can increase kinetic energy while preserving total momentum, provided the external impulse during the explosion is negligible. Conserve momentum across that short event, then use energy release only if the problem supplies it. Over a longer flight, gravity changes vertical momentum even though the explosion itself contributes no net internal impulse.

For an initially stationary object splitting into two pieces, their momenta are equal and opposite. Their speeds need not be equal: $$m_1v_1=m_2v_2$$. Writing $$K=p^2/(2m)$$ shows that the lighter piece receives more kinetic energy for the same momentum magnitude.

<div class="theorem-box">

**Example.** An object of mass $$3m$$ moves at velocity $$V\hat x$$ and separates into fragments of masses $$m$$ and $$2m$$. Their relative velocity afterward is $$w\hat x$$, with $$w>0$$ and the lighter fragment faster. Find both velocities and the kinetic energy released. Can both fragments move forward?

The two equations are

$$
mv_1+2mv_2=3mV,\qquad v_1-v_2=w.
$$

Solving gives

$$
v_1=V+\frac{2w}{3},\qquad v_2=V-\frac w3.
$$

The kinetic energy increase is

$$
\Delta K=\frac12m\left(V+\frac{2w}{3}\right)^2
+\frac12(2m)\left(V-\frac w3\right)^2-\frac12(3m)V^2
=\frac{mw^2}{3}.
$$

Both move forward if $$V>w/3$$. Opposite fragment momenta are required in the original center-of-mass frame, not necessarily in the ground frame.

</div>

---

## Center of Mass

The center of mass simplifies the motion of a complex shape or system of particles. Its velocity determines the system’s total momentum, and its acceleration is set by the net external force, so we can study the overall motion without tracking each particle separately.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta,calc,positioning,patterns,decorations.pathmorphing,angles,quotes}
\begin{tikzpicture}[>=Stealth, font=\small]
\fill[blue] (-2,0.8) circle (4pt) node[above left] {$m_1$};
\fill[blue] (0,-0.6) circle (6pt) node[below=7pt] {$m_2$};
\fill[blue] (2,0.5) circle (3pt) node[above right] {$m_3$};
\fill[red] (0.15,0.05) circle (3pt) node[below right] {$\vec r_{\text{cm}}$};
\draw[dashed,gray] (-2,0.8)--(0.15,0.05)--(0,-0.6);
\draw[dashed,gray] (2,0.5)--(0.15,0.05);
\draw[thick, rounded corners] (3,-1) .. controls (4,-1.8) and (5,1.1) .. (6,0.7) .. controls (5.2,2) and (3.3,1.5) .. (3,-1);
\fill[red] (4.6,0.4) circle (3pt) node[above left] {CoM};
\end{tikzpicture}
```

For discrete particles, the position $$r$$ (in whatever coordinate direction you define $$r$$ to be in) for an object's center of mass (for one coordinate, e.g. x-coordinate or y-coordinate) is equal to

$$
\vec{r}_{\text{cm}} = \frac{1}{M}\sum_i m_i\vec{r}_i,
$$

where

$$
M = \sum_i m_i.
$$

The proof for the formula uses topics covered later on, so will not be covered here. For a continuous body,

$$
\vec{r}_{\text{cm}} = \frac{1}{M}\int \vec{r}\,dm.
$$

The center of mass moves as if all external force acted on the total mass:

$$
\sum \vec{F}_{\text{ext}} = M\vec{a}_{\text{cm}}.
$$

The total momentum of a system is

$$
\vec{P}_{\text{sys}} = M\vec{v}_{\text{cm}}.
$$

<div class="theorem-box">

**Proof (Center-of-Mass Motion).** Start from the discrete center-of-mass definition:

$$
\vec{r}_{\text{cm}}=\frac{1}{M}\sum_i m_i\vec{r}_i.
$$

Differentiate once:

$$
\vec{v}_{\text{cm}}=\frac{1}{M}\sum_i m_i\vec{v}_i.
$$

Multiplying both sides by $$M$$ gives

$$
M\vec{v}_{\text{cm}}=\sum_i m_i\vec{v}_i=\vec{P}_{\text{sys}}.
$$

Differentiate again:

$$
M\vec{a}_{\text{cm}}=\frac{d\vec{P}_{\text{sys}}}{dt}.
$$

Using the momentum result above,

$$
\frac{d\vec{P}_{\text{sys}}}{dt}=\sum \vec{F}_{\text{ext}},
$$

so

$$
\sum \vec{F}_{\text{ext}}=M\vec{a}_{\text{cm}}.
$$

</div>

<div class="theorem-box">

**Example.** Find the center of mass of a uniform right-triangular plate with legs along the axes: vertices at $$(0,0)$$, $$(b,0)$$, and $$(0,h)$$. It may be helpful to define a surface mass density $$\sigma$$ (mass per area).

Since the plate is uniform, $$\sigma$$ is constant all throughout the plate. Thus, the total mass is $$M = \sigma \cdot \tfrac{1}{2}bh$$ (mass/area times area). Slice the triangle into thin vertical strips of width $$dx$$ at position $$x$$. At that $$x$$, the hypotenuse runs from $$(0,h)$$ to $$(b,0)$$, so its height is

$$
y(x) = h\left(1 - \frac{x}{b}\right).
$$

The strip has area $$y(x)\,dx$$ and mass $$dm = \sigma\, y(x)\,dx$$. Then

$$
x_{\text{cm}} = \frac{1}{M}\int_0^b x\,dm = \frac{\sigma}{M}\int_0^b x\,h\left(1-\frac{x}{b}\right)dx.
$$

Evaluate the integral:

$$
\int_0^b \left(x - \frac{x^2}{b}\right)dx = \frac{b^2}{2} - \frac{b^2}{3} = \frac{b^2}{6}.
$$

So

$$
x_{\text{cm}} = \frac{\sigma h}{M}\cdot\frac{b^2}{6} = \frac{\sigma h b^2/6}{\sigma bh/2} = \frac{b}{3}.
$$

By symmetry of the argument (slicing horizontally), $$y_{\text{cm}} = h/3$$. The centroid of a uniform triangle sits one-third of the way in from each leg, at $$(b/3,\,h/3)$$.

</div>

<div class="theorem-box">

**Example.** A solid occupies the box $$0\le x\le a$$, $$0\le y\le b$$, and $$0\le z\le c$$. Its volume mass density is $$\rho(x,y,z)=\rho_0(1+xy/(ab)+z/c)$$. Find its center of mass.

Use the scaled coordinates $$u=x/a$$, $$v=y/b$$, and $$w=z/c$$ so that all three integrations run from zero to one. The volume element contributes a factor of $$abc$$. The mass is

$$
M=\rho_0abc\int_0^1\int_0^1\int_0^1(1+uv+w)\,du\,dv\,dw
=\rho_0abc\left(1+\frac14+\frac12\right).
$$

The $$x$$ moment weights each mass element by $$x=au$$. After integrating first in $$v$$ and $$w$$,

$$
x_{\mathrm{cm}}
=\frac{\rho_0abc\,a}{M}\int_0^1 u\left(\frac32+\frac u2\right)\,du
=a\frac{3/4+1/6}{7/4}
=\frac{11a}{21}.
$$

The scaled density is symmetric in $$u$$ and $$v$$, so $$y_{\mathrm{cm}}=11b/21$$. For the vertical coordinate, integrate over $$u$$ and $$v$$ first:

$$
z_{\mathrm{cm}}
=\frac{\rho_0abc\,c}{M}\int_0^1 w\left(\frac54+w\right)\,dw
=c\frac{5/8+1/3}{7/4}
=\frac{23c}{42}.
$$

All three coordinates are above their geometric midpoints because density increases toward the positive faces.

</div>

<div class="theorem-box">

**Example.** A firework of mass $$M$$ is launched and, at the top of its arc, is momentarily moving horizontally at $$v_0$$ when it explodes into two equal pieces. One piece is observed to fall straight down with zero horizontal velocity immediately after the burst. Where does the other piece go, and where is the center of mass?

The explosion is internal, and over the brief burst gravity's impulse is negligible, so horizontal momentum is conserved across the explosion. Before:

$$
P_x = Mv_0.
$$

After, piece 1 (mass $$M/2$$) has horizontal velocity $$0$$, so piece 2 (mass $$M/2$$) must carry all the horizontal momentum:

$$
Mv_0 = \frac{M}{2}(0) + \frac{M}{2}v_{2x} \;\Rightarrow\; v_{2x} = 2v_0.
$$

The second piece moves forward at twice the original speed, while the **center of mass continues on the original parabolic trajectory** as if no explosion happened, because gravity remains the only external force. The pieces fan out around that path; their CM lands exactly where the unexploded firework would have landed.

</div>

// talk about velocity of CM (and acceleration of CM), add a proof for the formulas, as well as two example problems as well

// talk about raft problems: if a person on a raft and they move calculate distance moved and other things

---

## The Zero-Momentum (Center-of-Mass) Frame

For some problems it helps to work in the **center-of-mass frame**, the reference frame moving with $$\vec{v}_{\text{cm}}$$. In this frame the total momentum is zero by construction:

$$
\vec{P}'_{\text{sys}} = M(\vec{v}_{\text{cm}} - \vec{v}_{\text{cm}}) = 0.
$$

Since the total momentum is zero, the objects always have equal and opposite momenta in this frame, both before and after a collision. An elastic collision in the CM frame simply reverses each object's velocity; an inelastic collision brings them to rest in this frame, which makes the maximum-energy-loss statement obvious. The lab-frame (the stationary frame) results then follow by adding $$\vec{v}_{\text{cm}}$$ back.

:::strategy
1. Compute $$v_{\text{cm}}$$.
2. Subtract it from every velocity to enter the CM frame.
3. Apply the collision rule there.
4. Add $$v_{\text{cm}}$$ back to return to the lab frame.
:::

<div class="theorem-box">

**Example.** A $$3.0\ \text{kg}$$ cart moving at $$5.0\ \text{m/s}$$ hits a $$1.0\ \text{kg}$$ cart moving at $$-2.0\ \text{m/s}$$ elastically. Solve using the center-of-mass frame.

The center-of-mass velocity is

$$
v_{\text{cm}}=\frac{(3.0)(5.0)+(1.0)(-2.0)}{4.0}=\frac{13}{4}=3.25\ \text{m/s}.
$$

In the CM frame,

$$
v'_{1i}=5.0-3.25=1.75\ \text{m/s},
$$

$$
v'_{2i}=-2.0-3.25=-5.25\ \text{m/s}.
$$

For a 1D elastic collision in the CM frame, velocities reverse:

$$
v'_{1f}=-1.75\ \text{m/s},\qquad v'_{2f}=5.25\ \text{m/s}.
$$

Add $$v_{\text{cm}}$$ back:

$$
v_{1f}= -1.75+3.25=1.5\ \text{m/s},
$$

$$
v_{2f}=5.25+3.25=8.5\ \text{m/s}.
$$

</div>

<div class="theorem-box">

**Example.** A $$2.0\ \text{kg}$$ cart moving right at $$7.0\ \text{m/s}$$ collides with a $$3.0\ \text{kg}$$ cart moving left at $$3.0\ \text{m/s}$$. The carts stick together. Use the center-of-mass frame to find how much kinetic energy is lost in the collision.

First find the center-of-mass velocity:

$$
v_{\text{cm}}
=\frac{(2.0)(7.0)+(3.0)(-3.0)}{2.0+3.0}
=\frac{14-9}{5.0}
=1.0\ \text{m/s}.
$$

Now switch to the CM frame by subtracting $$v_{\text{cm}}$$:

$$
v'_{1i}=7.0-1.0=6.0\ \text{m/s},
$$

$$
v'_{2i}=-3.0-1.0=-4.0\ \text{m/s}.
$$

Because the carts stick together, they are at rest in the CM frame after the collision. Therefore all kinetic energy that existed in the CM frame is lost to deformation, heat, and sound:

$$
K'_{\text{initial}}
=\frac{1}{2}(2.0)(6.0)^2+\frac{1}{2}(3.0)(4.0)^2
=36+24
=60\ \text{J}.
$$

So the collision loses

$$
60\ \text{J}.
$$

</div>

---

:::equations

| Idea | Equation |
| --- | --- |
| Momentum | $$\vec{p} = m\vec{v}$$ |
| Newton's second law (fixed matter) | $$\vec{F}_{\text{net}} = d\vec{p}/dt$$; include momentum flux for an open system |
| Impulse | $$\vec{J} = \int \vec{F}\,dt = \Delta\vec{p}$$ |
| Average force | $$\vec{F}_{\text{avg}} = \Delta\vec{p}/\Delta t$$ |
| Variable-mass product rule | $$\dfrac{d}{dt}(m\vec v)=m\dfrac{d\vec v}{dt}+\vec v\dfrac{dm}{dt}$$ |
| Ideal rocket equation | $$\Delta v=u\ln(m_0/m_f)$$, constant relative exhaust speed and no external force |
| Vertical rocket with gravity | $$\Delta v=u\ln(m_0/m_f)-g\Delta t$$, upward positive, constant $$g$$, no drag |
| Explosion energy | $$\Delta K=K_f-K_i>0$$; total momentum conserved only when external impulse is negligible |
| Conservation of momentum | $$\vec{P}_i = \vec{P}_f$$ (no external impulse) |
| Center of mass (discrete) | $$\vec{r}_{\text{cm}} = \tfrac{1}{M}\sum_i m_i\vec{r}_i$$ |
| Center of mass (continuous) | $$\vec{r}_{\text{cm}} = \tfrac{1}{M}\int \vec{r}\,dm$$ |
| System momentum | $$\vec{P}_{\text{sys}} = M\vec{v}_{\text{cm}}$$ |
| CM-frame energy lost when objects stick | $$\Delta E_{\text{lost}}=K'_{\text{initial}}$$ |
| 1D elastic, relative speed | $$v_{1i}-v_{2i} = -(v_{1f}-v_{2f})$$ |
| 1D elastic final velocities | $$v_{1f} = \tfrac{m_1-m_2}{m_1+m_2}v_{1i} + \tfrac{2m_2}{m_1+m_2}v_{2i}$$ |
| Perfectly inelastic collision | $$m_1\vec{v}_{1i} + m_2\vec{v}_{2i} = (m_1+m_2)\vec{v}_f$$ |

:::

## Practice

### Multiple Choice

::::problem
1. A particle of mass $$m$$ initially moves right at $$F_0T/(3m)$$. The force is $$F_0(1-2t/T)$$ for $$0\le t\le T$$, then $$-F_0$$ for $$T<t\le3T/2$$. Its final velocity is

(A) $$-F_0T/(6m)$$

(B) $$F_0T/(3m)$$

(C) $$-F_0T/(2m)$$

(D) $$5F_0T/(6m)$$

:::solution
The first interval has equal positive and negative triangular impulses, so its net impulse is zero. The last interval contributes $$-F_0T/2$$. Thus $$mv_f=F_0T/3-F_0T/2=-F_0T/6$$. The answer is **A**.
:::
::::

::::problem
2. A $$0.20\ \mathrm{kg}$$ ball approaches a massive wall at $$+8\ \mathrm{m/s}$$. The wall moves at $$-2\ \mathrm{m/s}$$ and the collision is elastic in its rest frame. If contact lasts $$0.040\ \mathrm s$$, the magnitude of the wall's average force on the ball is

(A) $$30\ \mathrm N$$

(B) $$50\ \mathrm N$$

(C) $$80\ \mathrm N$$

(D) $$100\ \mathrm N$$

:::solution
In the wall frame, the ball approaches at $$8-(-2)=10\ \mathrm{m/s}$$ and leaves at $$-10\ \mathrm{m/s}$$. Returning to the ground frame gives $$v_f=-12\ \mathrm{m/s}$$. Hence $$\lvert\Delta p\rvert=0.20\lvert-12-8\rvert=4.0\ \mathrm{N\,s}$$ and $$F_{\rm avg}=100\ \mathrm N$$. The answer is **D**.
:::
::::

::::problem
3. Two carts of masses $$m$$ and $$3m$$ start at rest. An internal spring separates them while an external force $$F_0t/T$$ acts on the lighter cart for $$0\le t\le T$$. Regardless of the spring's energy release, the center-of-mass velocity at $$T$$ is

(A) $$F_0T/(2m)$$

(B) $$F_0T/(8m)$$

(C) $$F_0T/(4m)$$

(D) $$0$$

:::solution
The spring forces cancel for the two-cart system. External impulse is $$F_0T/2$$, so $$4m v_{\rm cm}=F_0T/2$$. The answer is **B**. Internal energy release changes relative motion, not the system's total momentum.
:::
::::

::::problem
4. At the top of its flight, a projectile of mass $$4m$$ moves horizontally at speed $$v$$. It explodes into masses $$m$$ and $$3m$$. The smaller fragment leaves vertically downward at speed $$2v$$. The larger fragment's speed immediately afterward is

(A) $$4v/3$$

(B) $$2\sqrt5v/3$$

(C) $$\sqrt{13}v/3$$

(D) $$2v$$

:::solution
Initial momentum is $$\langle4mv,0\rangle$$. The smaller fragment has momentum $$\langle0,-2mv\rangle$$, so the larger has velocity $$\langle4v/3,2v/3\rangle$$. Its magnitude is $$2\sqrt5v/3$$. The answer is **B**.
:::
::::

::::problem
5. Skaters of masses $$m$$ and $$3m$$ initially coast together at speed $$V$$ on frictionless ice. A push adds total kinetic energy $$E$$. The increase in the lighter skater's kinetic energy measured in the original center-of-mass frame is

(A) $$E/4$$

(B) $$E/2$$

(C) $$3E/4$$

(D) $$E$$

:::solution
In the original center-of-mass frame, the final momenta are $$\pm p$$. The energies are $$p^2/(2m)$$ and $$p^2/(6m)$$, in a $$3:1$$ ratio. The lighter skater receives $$3E/4$$. The answer is **C**. In the ground frame, each individual energy change would also depend on the direction of the push relative to $$V$$.
:::
::::

::::problem
6. A particle of mass $$m$$ has initial velocity $$-F_0T/(2m)$$. For $$t\ge0$$ it experiences force $$F(t)=F_0t/T$$, with $$F_0,T>0$$. When does it first return to its initial position?

(A) $$T$$

(B) $$\sqrt2T$$

(C) $$\sqrt3T$$

(D) $$2T$$

:::solution
Impulse gives $$v(t)=F_0(t^2-T^2)/(2mT)$$. Integrating once more, displacement is $$F_0[t^3/(3T)-Tt]/(2m)$$. Setting this to zero gives $$t=0$$ or $$t=\sqrt3T$$. The particle stops at $$T$$ but returns later. The answer is **C**.
:::
::::

::::problem
7. An object at rest explodes into masses $$m,m,2m$$. The two lighter pieces each have speed $$v$$ and their velocities are perpendicular. If external impulse is negligible, the fraction of the final kinetic energy carried by the heavier piece is

(A) $$1/4$$

(B) $$1/3$$

(C) $$1/2$$

(D) $$2/3$$

:::solution
The light pieces have resultant momentum magnitude $$\sqrt2mv$$, so the heavy piece moves at $$v/\sqrt2$$ in the opposite direction. Its energy is $$mv^2/2$$, while the two light pieces together have energy $$mv^2$$. The fraction is $$1/3$$. The answer is **B**.
:::
::::

::::problem
8. A mass $$m$$ moving right at speed $$v$$ hits a stationary mass $$2m$$ elastically on a line. The larger mass then hits a fixed wall to its right elastically and catches the smaller mass. After their second collision, the velocity of mass $$m$$ is

(A) $$-v/3$$

(B) $$-2v/3$$

(C) $$-7v/9$$

(D) $$v/9$$

:::solution
The first collision gives velocities $$-v/3$$ and $$2v/3$$. After the wall bounce, the larger mass moves at $$-2v/3$$ and catches the smaller one. Apply the elastic formula again:

$$
v_{1f}=-\frac13\left(-\frac v3\right)+\frac43\left(-\frac{2v}{3}\right)=-\frac{7v}{9}.
$$

The answer is **C**. The smaller mass now moves left faster than the larger mass, so they separate.
:::
::::

::::problem
9. A mass $$m$$ moving right at speed $$u$$ collides elastically with a stationary mass $$M$$. The first mass rebounds at speed $$u/3$$. What fraction of its initial kinetic energy is transferred to $$M$$?

(A) $$1/3$$

(B) $$2/3$$

(C) $$8/9$$

(D) $$4/9$$

:::solution
The first mass retains $$[(-u/3)/u]^2=1/9$$ of its original energy. Elasticity gives the remainder, $$8/9$$, to the other mass. As a check, $$(m-M)/(m+M)=-1/3$$ gives $$M=2m$$. The answer is **C**.
:::
::::

::::problem
10. A cart of instantaneous mass $$M$$ and speed $$v>0$$ collects rain with zero horizontal velocity at rate $$\lambda$$, while water leaks vertically relative to the cart at the same rate. With no external horizontal force, its instantaneous acceleration is

(A) $$0$$

(B) $$-\lambda v/M$$

(C) $$-2\lambda v/M$$

(D) $$\lambda v/M$$

:::solution
The mass stays constant, but momentum crosses the boundary. Incoming water carries zero horizontal momentum; outgoing water carries $$\lambda v$$ per unit time. Thus $$M\,dv/dt=0-\lambda v$$. The answer is **B**. Constant mass does not make an open system closed.
:::
::::

::::problem
11. A cart of initial mass $$M$$ moves right at speed $$v_0$$. It captures sand at rate $$\lambda$$ whose horizontal velocity before capture is a constant $$u>v_0$$. Neglect horizontal external forces. The cart's speed at time $$t$$ is

(A) $$Mv_0/(M+\lambda t)$$

(B) $$v_0+\lambda ut/M$$

(C) $$(Mv_0+\lambda tu)/(M+\lambda t)$$

(D) $$u$$

:::solution
The captured sand initially brings horizontal momentum $$\lambda t u$$. Conservation for the cart and all sand captured by time $$t$$ gives $$(M+\lambda t)v=Mv_0+\lambda t u$$. The answer is **C**. The speed increases toward $$u$$ rather than falling toward zero.
:::
::::

::::problem
12. A rocket rises vertically with constant relative exhaust speed $$u$$ and constant fuel-loss rate $$\lambda$$. During a burn of duration $$\tau$$ its mass falls from $$M_0$$ to $$M_0/2$$. For constant gravitational acceleration $$g$$ and negligible drag, its change in upward velocity is

(A) $$u\ln2$$

(B) $$u\ln2-g\tau$$

(C) $$2u-g\tau$$

(D) $$u\ln2-g\tau/2$$

:::solution
The equation of motion is $$m\,dv/dt=u\lambda-mg$$, where $$m=M_0-\lambda t$$. Integrating gives $$\Delta v=u\ln(M_0/M_f)-g\tau=u\ln2-g\tau$$. The answer is **B**. Gravity acts throughout the burn, so the zero-external-force rocket formula alone is insufficient.
:::
::::

### FRQ

::::frq{id=ap-physics-c-mechanics-linearmomentum-1}
1. A cart of initial mass $$M$$ moves on a frictionless horizontal track with speed $$v_0$$. Sand falls vertically into the cart at constant rate $$\lambda$$.

   $$(A)$$ Derive the cart's speed as a function of time.

   $$(B)$$ Determine the horizontal force the cart exerts on newly collected sand.

   $$(C)$$ Determine the rate at which mechanical energy is lost.

   $$(D)$$ Explain why horizontal momentum is conserved even though kinetic energy is not.

:::solution
$$(A)$$ The falling sand has no horizontal velocity before it lands in the cart. With no external horizontal force on the cart-plus-collected-sand system, horizontal momentum is conserved.

At time $$t$$, the moving mass is $$M+\lambda t$$, so

$$
Mv_0=(M+\lambda t)v(t).
$$

Therefore

$$
\boxed{v(t)=\frac{Mv_0}{M+\lambda t}}.
$$

$$(B)$$ Newly collected sand must be accelerated horizontally from zero to the cart speed $$v(t)$$. The rate at which horizontal momentum is given to the incoming sand is

$$
F=\frac{dp}{dt}=\lambda v(t).
$$

Thus

$$
\boxed{F=\frac{\lambda Mv_0}{M+\lambda t}}.
$$

This is the force of the cart on the newly collected sand; the sand exerts an equal and opposite backward force on the cart.

$$(C)$$ The kinetic energy of the moving cart-plus-sand is

$$
K=\frac12(M+\lambda t)v^2
=\frac12(M+\lambda t)\left(\frac{Mv_0}{M+\lambda t}\right)^2
=\frac12\frac{M^2v_0^2}{M+\lambda t}.
$$

Differentiate:

$$
\boxed{\frac{dK}{dt}=-\frac{\lambda M^2v_0^2}{2(M+\lambda t)^2}}.
$$

The negative sign means mechanical energy is being lost.

$$(D)$$ Momentum is conserved because there is no external horizontal impulse. Kinetic energy is not conserved because each bit of sand sticks to the cart in an inelastic process; some mechanical energy becomes thermal/internal energy during the sticking.
:::
::::

::::frq{id=ap-physics-c-mechanics-linearmomentum-2}
2. A block of mass $$m$$ moving with speed $$v_0$$ collides with and sticks to a block of mass $$2m$$ attached to a spring of constant $$k$$ on a frictionless track.

   $$(A)$$ Find the speed of the combined blocks just after the collision.

   $$(B)$$ Determine the maximum compression of the spring.

   $$(C)$$ Find the fraction of the initial kinetic energy lost in the collision.

   $$(D)$$ Describe how the answer changes if the collision is elastic instead.

:::solution
$$(A)$$ During the short collision, the spring's impulse is negligible, so use momentum conservation for the two blocks.

$$
mv_0=(m+2m)v_f=3mv_f.
$$

Thus

$$
\boxed{v_f=\frac{v_0}{3}}.
$$

$$(B)$$ After the collision, the combined mass compresses the spring. Now mechanical energy is conserved because the track is frictionless and the spring is conservative:

$$
\frac12(3m)\left(\frac{v_0}{3}\right)^2=\frac12kx^2.
$$

Solving,

$$
\boxed{x=v_0\sqrt{\frac{m}{3k}}}.
$$

$$(C)$$ Before collision,

$$
K_i=\frac12mv_0^2.
$$

Immediately after collision,

$$
K_f=\frac12(3m)\left(\frac{v_0}{3}\right)^2=\frac16mv_0^2.
$$

The lost fraction is

$$
\frac{K_i-K_f}{K_i}=\frac{\frac12-\frac16}{\frac12}=\boxed{\frac23}.
$$

$$(D)$$ If the collision is elastic, the blocks do not stick and kinetic energy is conserved during the collision. The spring compression would be found from the kinetic energy of the $$2m$$ block after the collision, not from a combined $$3m$$ mass.
:::
::::

::::frq{id=ap-physics-c-mechanics-linearmomentum-3}
3. A projectile of mass $$3m$$ moving horizontally at speed $$v_0$$ explodes into three fragments of equal mass. One fragment moves straight upward at speed $$v_0$$, and a second moves at angle $$30^\circ$$ below the original direction with speed $$2v_0$$.

   $$(A)$$ Determine the velocity components of the third fragment.

   $$(B)$$ Determine the speed of the third fragment.

   $$(C)$$ Compare the total kinetic energy before and after the explosion.

   $$(D)$$ Explain what supplied the change in kinetic energy.

:::solution
$$(A)$$ Use conservation of momentum in components. Initially the projectile has horizontal momentum $$3mv_0$$ and zero vertical momentum.

For the $$x$$ direction,

$$
3mv_0=0+m(2v_0\cos30^\circ)+mv_{3x}.
$$

Since $$2v_0\cos30^\circ=\sqrt3v_0$$,

$$
\boxed{v_{3x}=(3-\sqrt3)v_0}.
$$

For the $$y$$ direction,

$$
0=mv_0+m(-2v_0\sin30^\circ)+mv_{3y}.
$$

Because $$2v_0\sin30^\circ=v_0$$, the first two vertical momenta cancel, so

$$
\boxed{v_{3y}=0}.
$$

$$(B)$$ Since the third fragment has zero vertical component, its speed is just the magnitude of its horizontal component:

$$
\boxed{v_3=(3-\sqrt3)v_0}.
$$

$$(C)$$ Initially,

$$
K_i=\frac12(3m)v_0^2=\frac32mv_0^2.
$$

After the explosion,

$$
K_f=\frac12m(v_0^2)+\frac12m(2v_0)^2+\frac12m\left((3-\sqrt3)v_0\right)^2.
$$

So

$$
K_f=\frac12mv_0^2\left[1+4+(3-\sqrt3)^2\right]
=\frac12mv_0^2(17-6\sqrt3).
$$

This is greater than $$K_i$$, so kinetic energy increased.

$$(D)$$ The extra kinetic energy comes from internal energy released by the explosion. Momentum is still conserved because the explosion forces are internal, but kinetic energy can increase when stored internal energy is converted into motion.
:::
::::

::::frq
4. A rocket moves along a straight line. At an instant its mass and velocity are $$M$$ and $$v$$. It ejects a small positive mass $$\delta m$$ backward at speed $$u$$ relative to the rocket; the exhaust's inertial velocity is $$v-u$$ to first order.

   $$(A)$$ With negligible external impulse, write the momentum equation before and after ejection and derive $$M\,dv=-u\,dM$$.

   $$(B)$$ Integrate for constant $$u$$ to find the velocity change from mass $$M_0$$ to $$M_f$$.

   $$(C)$$ For a vertical burn lasting $$\tau$$ with constant $$g$$ and no drag, derive the modified velocity change and state the condition for the rocket to accelerate upward at an instant when its positive fuel-loss rate is $$\lambda$$.

:::solution
$$(A)$$ The rocket and the newly ejected parcel form a fixed set of matter. Momentum conservation gives

$$
Mv=(M-\delta m)(v+dv)+\delta m(v-u).
$$

After canceling common terms and neglecting the second-order product $$\delta m\,dv$$, we get $$M\,dv=u\,\delta m$$. Since the rocket's mass change is $$dM=-\delta m$$, this becomes $$M\,dv=-u\,dM$$. The relative exhaust speed must first be converted to the inertial velocity $$v-u$$.

$$(B)$$ Separate and integrate:

$$
\Delta v=-u\int_{M_0}^{M_f}\frac{dM}{M}=u\ln\left(\frac{M_0}{M_f}\right).
$$

$$(C)$$ Gravity contributes external impulse $$-Mg\,dt$$ over each short interval, giving

$$
M\,dv=-u\,dM-Mg\,dt.
$$

Hence $$\Delta v=u\ln(M_0/M_f)-g\tau$$. The instantaneous upward acceleration is $$a=u\lambda/M-g$$, so it is positive when $$u\lambda>Mg$$. Upward velocity and upward acceleration are different conditions.
:::
::::

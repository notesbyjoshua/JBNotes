---
title: "Boltzmann Distribution and the Heat Engine"
description: "USAPhO notes on molecular velocity distributions, kinetic theory, thermodynamic cycles, Carnot and Otto engines, and refrigeration."
sidebar:
  order: 2
---

## Kinetic theory of an ideal gas

Pressure comes from molecular impacts. In a cubical box of side $$L$$, take the wall at $$x=L$$. A molecule approaching it with $$v_x>0$$ leaves with component $$-v_x$$ after an elastic collision. The molecule loses $$2mv_x$$ of normal momentum, so the wall gains that amount. In the simple model where the molecule travels freely between wall collisions, the interval between strikes on the same wall is $$2L/\lvert v_x\rvert$$. For $$N$$ molecules, add their average forces and divide by the area $$L^2$$:

$$
p=\frac{1}{L^2}\sum_{i=1}^{N}\frac{2m\lvert v_{x,i}\rvert}{2L/\lvert v_{x,i}\rvert}
 =\frac{N}{V}m\langle v_x^2\rangle
 =\frac{N}{3V}m\langle v^2\rangle.
$$

The last step uses isotropy: there is no preferred direction, so all three component mean squares are equal and sum to $$\langle v^2\rangle$$. Particles moving in opposite directions do not cancel in the pressure calculation; each transfers momentum to whichever wall it hits.

### Probability density

A point in phase space specifies both position and momentum. In one dimension, a cell of widths $$\Delta x$$ and $$\Delta p_x$$ centered on $$(x,p_x)$$ has probability approximately $$f(x,p_x)\Delta x\,\Delta p_x$$, provided the density is nearly constant across it. In three dimensions the corresponding volume element is $$d^3r\,d^3p$$. The integral of $$f(\vec r,\vec p)$$ over all allowed phase space is one, so the expected number of molecules in a small cell is $$Nf(\vec r,\vec p)\,d^3r\,d^3p$$. To get the momentum density without specifying where the particle is, add over all positions: $$f_{\vec p}(\vec p)=\int f(\vec r,\vec p)\,d^3r$$.

## The Boltzmann distribution

At thermal equilibrium, the relative weight of a state of energy $$E$$ is $$e^{-E/(k_BT)}$$. Increasing $$E$$ lowers its weight, and increasing $$T$$ makes that drop less steep. For a monatomic ideal gas in a uniform container, the single-particle energy is $$E=(p_x^2+p_y^2+p_z^2)/(2m)$$. There is no position-dependent term, so the position distribution is uniform. The exponential of the sum of the three squared momenta factors into three independent Gaussians:

$$
f_p(p_i)=\frac{1}{\sqrt{2\pi mk_BT}}\,e^{-p_i^2/(2mk_BT)}.
$$

The Gaussian integral over $$p_i$$ is $$\sqrt{2\pi mk_BT}$$, which fixes the prefactor. The full phase-space density inside the container is then $$f(\vec r,\vec p)=f_p(p_x)f_p(p_y)f_p(p_z)/V$$. To convert one momentum component to a velocity component, equate the probabilities in corresponding intervals: $$f_x(v_x)\,dv_x=f_p(mv_x)m\,dv_x$$. For all three velocity components this gives

$$
f_{\vec v}(\vec v)=
\left(\frac{m}{2\pi k_BT}\right)^{3/2}e^{-m(v_x^2+v_y^2+v_z^2)/(2k_BT)}.
$$

Each component has mean zero by symmetry. For the variance, put $$a=m/(2k_BT)$$. Integration by parts gives $$\int_{-\infty}^{\infty}v_x^2e^{-av_x^2}\,dv_x=(1/2a)\int_{-\infty}^{\infty}e^{-av_x^2}\,dv_x$$; the boundary term vanishes because the exponential outpaces $$v_x$$. Dividing by the normalization integral leaves $$\langle v_x^2\rangle=1/(2a)=k_BT/m$$.

## Maxwell speed distribution

In a uniform classical gas, the kinetic energy is a sum of three squared velocity components. The Boltzmann weight factors into three independent Gaussians with mean zero and variance $$k_BT/m$$. To find the **speed** distribution, count every velocity direction. The shell between radii $$v$$ and $$v+dv$$ in velocity space has volume $$4\pi v^2\,dv$$. This is why the speed density peaks at a positive speed even though each velocity component peaks at zero.

<img class="note-img note-img--w480" src="/assets/physics/usapho/thermal-distributions.svg" alt="Maxwell speed distributions showing how higher temperature broadens the distribution and shifts its peak to higher speed" loading="lazy" decoding="async" />

For $$N$$ molecules of mass $$m$$ at temperature $$T$$, the number with speeds in $$[v, v+dv]$$ is $$N(v)\,dv$$, where

$$
N(v) = 4\pi N\left(\frac{m}{2\pi k_BT}\right)^{3/2} v^2 e^{-mv^2/2k_BT},
\qquad
N = \int_0^\infty N(v)\,dv.
$$

Three characteristic speeds come from this distribution. Here $$M$$ is the molar mass:

$$
v_p = \sqrt{\frac{2k_BT}{m}} = \sqrt{\frac{2RT}{M}}
\quad(\text{most probable}),
$$

$$
v_{\text{av}} = \frac1N\int_0^\infty v\,N(v)\,dv = \sqrt{\frac{8k_BT}{\pi m}} = \sqrt{\frac{8RT}{\pi M}},
$$

$$
\langle v^2\rangle = \frac1N\int_0^\infty v^2 N(v)\,dv = \frac{3k_BT}{m},
\qquad
v_{\text{rms}} = \sqrt{\frac{3RT}{M}}.
$$

To find the peak, differentiate the factor that varies with speed:

$$
\frac{d}{dv}\left(v^2e^{-av^2}\right)=2ve^{-av^2}(1-av^2).
$$

The density vanishes at zero speed and approaches zero at very high speeds, so the positive critical point $$v=1/\sqrt a$$ is the maximum. For the mean, use $$u=av^2$$ so that $$v^3\,dv=u\,du/(2a^2)$$:

$$
\langle v\rangle=4\pi\left(\frac{a}{\pi}\right)^{3/2}
  \int_0^\infty v^3e^{-av^2}\,dv
=4\pi\left(\frac{a}{\pi}\right)^{3/2}\frac{1}{2a^2}
=\sqrt{\frac{8k_BT}{\pi m}}.
$$

Here $$\int_0^\infty u e^{-u}\,du=1$$ by integration by parts. For the RMS speed it is simpler to add the three component mean squares than to integrate the speed density again. The resulting ordering is $$v_{\rm rms}>v_{\rm av}>v_p$$. The mode is the peak, while the RMS gives extra weight to the fast end of the distribution by squaring the speeds before averaging.

### Pressure on a general wall

Let $$n_d=N/V$$ and take positive $$v_x$$ toward a small flat wall patch of area $$A$$. In time $$dt$$, molecules with this normal velocity must start within a slab of thickness $$v_xdt$$ to hit the patch. For a particular velocity element the expected number of impacts is $$dN_{\rm hit}=n_d A v_xdt\, f_{\vec v}(\vec v)\,d^3v$$. Multiply by the momentum $$2mv_x$$ transferred per impact and divide by $$A\,dt$$. The integrals over the tangential components each give one, leaving the pressure:

$$
p=2mn_d\int_0^\infty v_x^2f_x(v_x)\,dv_x
=mn_d\langle v_x^2\rangle=n_dk_BT.
$$

Here $$f_x(v_x)=\sqrt{m/(2\pi k_BT)}\,e^{-mv_x^2/(2k_BT)}$$ is the normal component’s probability density. The integral over positive velocities gives half the full mean square because the Gaussian is even. This local wall argument works for containers of different shapes.

### Molecular flux

Counting each arrival once instead of weighting it by momentum gives the number of molecules striking a unit area per unit time:

$$
\Gamma=n_d\int_0^\infty v_xf_x(v_x)\,dv_x
=n_d\sqrt{\frac{k_BT}{2\pi m}}=\frac14n_d\langle v\rangle.
$$

The integral follows from $$\int_0^\infty v_xe^{-av_x^2}\,dv_x=1/(2a)$$. Only velocities directed toward the patch count, and among those, fast normal components count more often because their starting slab is thicker. Simply using half the molecules times their mean *speed* would miss this difference.

### An isothermal gas in gravity

The molecular energy now includes $$mgz$$. Its Boltzmann weight factors into the same velocity distribution at each height and a position factor that decreases exponentially. The characteristic scale height is $$H=k_BT/(mg)$$, giving

$$
n_d(z)=n_d(0)e^{-z/H},\qquad p(z)=p(0)e^{-z/H}.
$$

The velocity distribution has the same width at every height because the gravitational factor multiplies all velocities by the same weight. For a column of area $$A$$, height $$L$$, and $$N$$ molecules, fix the density at the bottom by counting all the molecules:

$$
N=A n_d(0)\int_0^L e^{-z/H}\,dz
 =AHn_d(0)(1-e^{-L/H}).
$$

Using $$p(z)=k_BTn_d(z)$$ and $$k_BT/H=mg$$ gives

$$
p(z)=\frac{Nmg}{A(1-e^{-L/H})}e^{-z/H}.
$$

Thus $$[p(0)-p(L)]A=Nmg$$: the pressure force at the bottom minus the downward pressure force at the top supports the gas’s weight. If $$L\gg H$$, the top pressure is negligible and $$p(0)\simeq Nmg/A$$. This model assumes both $$g$$ and $$T$$ are uniform.

### Internal energy from molecular motion

Pressure and wall flux depend on translation, but the internal energy can also include rotation and vibration. In the classical limit each active quadratic term contributes $$\tfrac12k_BT$$ per molecule. Translation supplies three such terms. A rigid diatomic molecule adds two rotational terms, while a nonlinear rigid molecule adds three.

For a rigid diatomic molecule, three coordinates locate its center of mass and two angles specify the orientation of the bond. Rotation about the bond itself has negligible inertia in the point-mass model. If $$m$$ is now the whole molecule’s mass, the active kinetic terms have the form

$$
E_{\rm kin}=\frac{p_x^2+p_y^2+p_z^2}{2m}
 +\frac{\ell_1^2}{2I_1}+\frac{\ell_2^2}{2I_2}.
$$

The last two terms use the angular momenta and moments of inertia about axes perpendicular to the bond. The Gaussian mean-square argument works for any active term $$bq^2$$ in the energy: its Boltzmann factor is $$e^{-bq^2/(k_BT)}$$, giving $$\langle q^2\rangle=k_BT/(2b)$$ and hence $$\langle bq^2\rangle=\tfrac12k_BT$$.

A diatomic bond can also stretch. Let $$q$$ be the change in separation from equilibrium, $$p_q$$ its conjugate momentum, and $$\mu=m_1m_2/(m_1+m_2)$$ the reduced mass of the two atoms. Near equilibrium the stretch energy is $$p_q^2/(2\mu)+kq^2/2$$, where $$k$$ is the effective spring constant. One quadratic term comes from motion and the other from deformation, so a fully active stretch adds $$k_BT$$ per molecule. At temperatures well below the mode’s excitation energy divided by $$k_B$$, that mode contributes little. Rotations can also freeze out at sufficiently low temperatures. The table uses fixed active terms and does not describe the gradual change between these limits.

For a fixed set of active terms, use $$U=\tfrac f2 nRT$$, $$C_V=\tfrac f2 R$$, and $$C_p=C_V+R$$:

| Molecular model | Active quadratic terms $$f$$ | $$C_V/R$$ | $$C_p/R$$ | $$\gamma$$ |
|---|---:|---:|---:|---:|
| Monatomic | 3 | $$3/2$$ | $$5/2$$ | $$5/3$$ |
| Rigid diatomic | 5 | $$5/2$$ | $$7/2$$ | $$7/5$$ |
| Nonlinear rigid molecule | 6 | $$3$$ | $$4$$ | $$4/3$$ |
| Diatomic with active stretch | 7 | $$7/2$$ | $$9/2$$ | $$9/7$$ |

For a polyatomic molecule, the number of vibrational modes depends on its structure, but each active harmonic mode still contributes two quadratic terms. These modes affect how much energy the gas can store, not the expression for wall pressure or flux: integrating the normalized distributions of the internal variables gives one and leaves the translational distribution.

---

## Cycles of an ideal gas

The working gas returns to its initial state, so its net change in internal energy is zero. The net work done by the gas is the signed area of its pressure–volume cycle, positive for clockwise traversal.

### A three-leg ideal-gas cycle

<div class="theorem-box">

**Example.** A monatomic gas is heated at fixed volume from $$(V_0,p_0)$$ to $$(V_0,2p_0)$$. It expands isothermally to $$(2V_0,p_0)$$, then compresses at constant pressure back to the initial state. Find its efficiency.

Call the states $$A,B,C$$ in that order. From $$pV=nRT$$, $$T_B=T_C=2T_A$$ and $$nRT_A=p_0V_0$$. For a monatomic gas, $$U=\tfrac32pV$$. Use $$W$$ for work done on the gas and $$Q=\Delta U-W$$ for each leg:

| Leg | $$\Delta U/(p_0V_0)$$ | $$W/(p_0V_0)$$ | $$Q/(p_0V_0)$$ |
|---|---:|---:|---:|
| $$A\to B$$, fixed volume | $$3/2$$ | $$0$$ | $$3/2$$ |
| $$B\to C$$, isothermal | $$0$$ | $$-2\ln 2$$ | $$2\ln 2$$ |
| $$C\to A$$, fixed pressure | $$-3/2$$ | $$1$$ | $$-5/2$$ |

On $$B\to C$$ use $$p(V)=2p_0V_0/V$$ in the work integral. On $$C\to A$$ the piston compresses the gas through volume $$V_0$$, so it puts in $$p_0V_0$$ of work even as the internal energy decreases. Both the work supplied and the energy lost from the gas leave as heat. The cycle delivers $$(2\ln2-1)p_0V_0$$ of net work. Add only the positive heat entries to calculate the heat input:

$$
\epsilon=\frac{2\ln 2-1}{\tfrac32+2\ln 2}\approx0.134.
$$

</div>

## Heat Engines

A **heat engine** uses a working substance cycling through thermodynamic processes to extract heat and produce work. Because it returns to its starting state each cycle, $$\Delta E_{\text{int}} = 0$$, so the net work equals the net heat. Drawing heat $$\lvert Q_H\rvert$$ from a hot reservoir and dumping $$\lvert Q_L\rvert$$ to a cold one,

$$
\lvert W\rvert = \lvert Q_H\rvert - \lvert Q_L\rvert,
$$

and the **efficiency** is

$$
\epsilon = \frac{\text{what you get}}{\text{what you pay for}} = \frac{\lvert W\rvert}{\lvert Q_H\rvert} = 1 - \frac{\lvert Q_L\rvert}{\lvert Q_H\rvert}.
$$

### The Carnot engine

The ideal-gas Carnot cycle expands isothermally at $$T_H$$ from $$A$$ to $$B$$, expands adiabatically to $$C$$ at $$T_L$$, compresses isothermally to $$D$$, then compresses adiabatically back to $$A$$. The heat exchange occurs on the isotherms:

| Leg | Work on the gas | Heat into the gas |
|---|---:|---:|
| $$A\to B$$ at $$T_H$$ | $$-nRT_H\ln(V_B/V_A)$$ | $$Q_H=nRT_H\ln(V_B/V_A)$$ |
| $$B\to C$$, adiabatic expansion | $$nC_V(T_L-T_H)$$ | $$0$$ |
| $$C\to D$$ at $$T_L$$ | $$nRT_L\ln(V_C/V_D)$$ | $$-Q_L=-nRT_L\ln(V_C/V_D)$$ |
| $$D\to A$$, adiabatic compression | $$nC_V(T_H-T_L)$$ | $$0$$ |

Both $$Q_H$$ and $$Q_L$$ are positive magnitudes. The work amounts on the adiabats cancel because the temperature changes are opposite. To relate the two isotherms, apply $$TV^{\gamma-1}=\mathrm{constant}$$ to each adiabat:

$$
T_HV_B^{\gamma-1}=T_LV_C^{\gamma-1},\qquad
T_HV_A^{\gamma-1}=T_LV_D^{\gamma-1}.
$$

Dividing gives $$(V_B/V_A)^{\gamma-1}=(V_C/V_D)^{\gamma-1}$$. The same volume ratio appears in both logarithms, so $$Q_L/Q_H=T_L/T_H$$.

<div class="theorem-box">

**Theorem (Carnot efficiency).** A reversible engine operating between reservoirs at $$T_H$$ and $$T_L$$ has efficiency

$$
\epsilon = 1 - \frac{T_L}{T_H}.
$$

</div>

The second law makes this the upper bound for engines between the same two reservoirs. The proof comes after reversible cycles in the [Entropy notes](/notes/physics/thermodynamics/entropy/#carnots-theorem). The temperature difference across the thermal contact must be very small during either isotherm to keep the transfer reversible. That makes the heat transfer slow, so a large theoretical efficiency does not imply large power, which is work per unit time.

### Otto and Diesel cycles

The **Otto** and **Diesel** models both compress and expand the gas reversibly and adiabatically. Otto adds heat at constant volume, while Diesel adds heat at constant pressure and the gas expands during that leg. Both reject heat at constant volume.

<img class="note-img note-img--w480" src="/assets/physics/usapho/engine-cycles.svg" alt="Pressure-volume diagrams contrasting vertical constant-volume heat input for the Otto cycle and horizontal constant-pressure heat input for the Diesel cycle" loading="lazy" decoding="async" />

Label the states $$1\to2\to3\to4\to1$$, with compression on $$1\to2$$ and expansion along the second adiabat $$3\to4$$. Define the compression ratio $$r=V_1/V_2$$. Both cycles end with cooling at fixed volume, $$V_4=V_1$$, so the heat rejected is $$Q_{\rm out}=nC_V(T_4-T_1)$$. Both also have $$T_2=T_1r^{\gamma-1}$$ from the first adiabat.

**Otto.** The heat input at fixed volume is $$Q_{\rm in}=nC_V(T_3-T_2)$$. Since $$V_3=V_2$$ and $$V_4=V_1$$, the expansion adiabat gives $$T_3=T_4r^{\gamma-1}$$. Therefore

$$
\frac{Q_{\rm out}}{Q_{\rm in}}
=\frac{T_4-T_1}{T_3-T_2}
=\frac{T_4-T_1}{r^{\gamma-1}(T_4-T_1)}
=r^{1-\gamma}.
$$

Only the adiabats do work in the Otto model. The same net output follows from subtracting the compression cost $$nC_V(T_2-T_1)$$ from the expansion output $$nC_V(T_3-T_4)$$. Its efficiency is $$1-r^{1-\gamma}$$, so a compression ratio of $$10$$ and $$\gamma=1.4$$ give an ideal efficiency of about $$60\%$$.

In the four-stroke gasoline engine the piston draws in an air–fuel mixture, compresses it, is pushed down by the hot gas after ignition, and pushes out the exhaust. The spark ignites the mixture near the end of compression. The Otto model treats the rapid release of energy during combustion as heat input with the volume fixed. The model tracks a fixed amount of gas: its constant-volume cooling leg resets the gas to the initial state instead of modeling the intake and exhaust valves.

**Diesel.** Fuel is injected after compression, and the model treats injection and combustion as heat input at constant pressure, so $$Q_{\rm in}=nC_p(T_3-T_2)$$. The piston is already moving outward while heat is added. If $$r_c=V_3/V_2$$ is the cutoff ratio, constant pressure gives $$T_3=r_cT_2$$. The next adiabat gives

$$
T_4=T_3\left(\frac{V_3}{V_4}\right)^{\gamma-1}
  =r_cT_1r^{\gamma-1}\left(\frac{r_c}{r}\right)^{\gamma-1}
  =T_1r_c^\gamma.
$$

Substitute $$T_4-T_1=T_1(r_c^\gamma-1)$$ and $$T_3-T_2=T_1r^{\gamma-1}(r_c-1)$$ into the heat ratio:

$$
\epsilon_{\rm Diesel}
=1-\frac{C_V(T_4-T_1)}{C_p(T_3-T_2)}
=1-r^{1-\gamma}\frac{r_c^\gamma-1}{\gamma(r_c-1)}.
$$

Both efficiency formulas assume an ideal gas with constant heat capacities.

## Refrigerators and Heat Pumps

A **refrigerator** uses work to push heat from a cold reservoir to a hot one — the reverse of an engine. By the First Law,

$$
\lvert W\rvert = \lvert Q_H\rvert - \lvert Q_L\rvert.
$$

Its performance is measured by the **coefficient of performance** $$K$$, "what you want over what you pay for":

$$
K = \frac{\lvert Q_L\rvert}{\lvert W\rvert}
\quad\Longrightarrow\quad
K_{\text{Carnot}} = \frac{T_L}{T_H - T_L}.
$$

An air conditioner is a refrigerator whose cold reservoir is the room. A **heat pump** is the same machine run to *heat* a room — now the room is the hot reservoir, and the relevant quantity is $$\lvert Q_H\rvert$$.

For *cooling* (AC, refrigerator) the goal is $$Q_L$$:

$$
K_L = \frac{\lvert Q_L\rvert}{\lvert W\rvert} \le \frac{T_L}{T_H - T_L}.
$$

For *heating* (warming a house) the goal is $$Q_H$$:

$$
K_H = \frac{\lvert Q_H\rvert}{\lvert W\rvert} \le \frac{T_H}{T_H - T_L}.
$$

For a reversed Carnot cycle, the same heat ratio $$Q_L/Q_H=T_L/T_H$$ holds for the magnitudes. Therefore $$W_{\rm in}=Q_H-Q_L=Q_L(T_H/T_L-1)$$, giving the cooling bound. For a given amount of cooling, any extra work lowers the coefficient of performance. The heating bound follows because for any cycle the two are related by

$$
K_H = K_L + 1,
$$

which follows directly from $$\lvert Q_H\rvert = \lvert Q_L\rvert + \lvert W\rvert$$.

A coefficient of performance can exceed one because it compares heat *moved* to work supplied, not work output to energy input. For example, resistance heating supplies one joule of heat per joule of electrical energy. A heat pump can deliver that joule plus heat drawn from outside. Its reversible limit decreases as the temperature difference it must maintain grows.

### Running the three-leg cycle backward

<img class="note-img note-img--w480" src="/assets/physics/usapho/reversed-thermal-cycle.svg" alt="Pressure-volume plot showing the reverse cycle from B down to A at fixed volume, rightward to C at fixed pressure, and back to B along an isotherm" loading="lazy" decoding="async" />

<div class="theorem-box">

**Example.** Run the earlier monatomic-gas cycle in reverse, $$B\to A\to C\to B$$. Find the net work input and the ratios of heat absorbed and rejected to work input.

On $$B\to A$$ the gas cools at fixed volume and rejects $$\tfrac32p_0V_0$$. On $$A\to C$$ it expands at constant pressure and its temperature rises by $$p_0V_0/(nR)$$. It therefore absorbs $$nC_p\Delta T=\tfrac52p_0V_0$$ and delivers work $$p_0V_0$$. Finally, isothermal compression on $$C\to B$$ costs work $$2p_0V_0\ln 2$$ and rejects the same amount as heat.

The net work input is $$W_{\rm in}=(2\ln 2-1)p_0V_0$$. The ratio for heat absorbed is $$\tfrac{5/2}{2\ln 2-1}\approx 6.47$$, and for heat rejected it is $$\tfrac{3/2+2\ln 2}{2\ln 2-1}\approx 7.47$$. They differ by one because $$Q_{\rm out}=Q_{\rm in}+W_{\rm in}$$. Heat exchange on the isobaric and isochoric legs occurs over a range of gas temperatures, so these ratios do not describe a refrigerator between two fixed-temperature reservoirs.

</div>

:::equations

| Idea | Relation | Conditions |
|---|---|---|
| Boltzmann weight | $$P_i\propto e^{-E_i/(k_BT)}$$ | Relative probability per state |
| Maxwell speed density | $$N(v)/N=4\pi(m/(2\pi k_BT))^{3/2}v^2e^{-mv^2/(2k_BT)}$$ | $$v\ge 0$$; integrate over speed, not velocity |
| Molecular speeds | $$v_p=\sqrt{2k_BT/m},\quad\langle v\rangle=\sqrt{8k_BT/(\pi m)},\quad v_{\rm rms}=\sqrt{3k_BT/m}$$ | Classical equilibrium gas |
| Pressure and wall flux | $$p=n_dk_BT,\quad\Gamma=n_d\langle v\rangle/4$$ | One-sided flux, isotropic gas, elastic wall |
| Barometric profile | $$p(z)=p(0)e^{-mgz/(k_BT)}$$ | Uniform temperature and gravity |
| Equipartition | $$U=\tfrac f2nRT,\quad C_V=\tfrac f2R$$ | Fixed set of thermally active quadratic terms |
| Engine efficiency | $$\epsilon=1-Q_{\rm out}/Q_{\rm in}\le 1-T_L/T_H$$ | Bound for two reservoirs, heat magnitudes |
| Otto and Diesel | $$\epsilon_{\rm Otto}=1-r^{1-\gamma},\quad\epsilon_{\rm Diesel}=1-r^{1-\gamma}(r_c^\gamma-1)/[\gamma(r_c-1)]$$ | Ideal cycles, constant heat capacities |
| Refrigerator and heat pump | $$K_L=Q_L/W_{\rm in},\quad K_H=K_L+1$$ | Reversible bound for $$K_L$$ is $$T_L/(T_H-T_L)$$ |

:::

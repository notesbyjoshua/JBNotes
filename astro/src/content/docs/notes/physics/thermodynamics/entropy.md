---
title: "Entropy"
description: "USAPhO notes on the second law, reversible and irreversible processes, entropy calculations, and the statistical meaning of entropy."
sidebar:
  order: 3
---

## The second law of thermodynamics

A warm object cools in contact with a colder one. Energy conservation alone allows either direction, so we need a second law to determine which processes can occur.

The **Kelvin–Planck statement** rules out a cyclic device whose sole effect is converting heat from one reservoir entirely into work. The **Clausius statement** rules out a cyclic device whose sole effect is transferring heat from a colder reservoir to a hotter one. The phrase *sole effect* matters: an ordinary refrigerator does move heat from cold to hot, but it also consumes work.

To see why the statements are equivalent, suppose first that a work-free refrigerator is possible. An ordinary engine draws $$Q_H$$ from the hot reservoir, rejects $$Q_L$$ to the cold reservoir, and delivers $$W_{\rm out}=Q_H-Q_L$$. Use the hypothetical refrigerator to move exactly $$Q_L$$ back to the hot reservoir. The cold reservoir is unchanged; the only effects are removing $$Q_H-Q_L$$ from the hot reservoir and turning it all into work.

Conversely, suppose a one-reservoir engine could extract heat $$W_{\rm in}$$ from the hot reservoir and turn it all into work. Let that work power an ordinary refrigerator that extracts $$Q_L$$ from the cold reservoir and deposits $$Q_L+W_{\rm in}$$ in the hot one. After subtracting the heat taken by the engine, the hot reservoir gains $$Q_L$$, with no external work consumed. That violates the Clausius statement.

A perpetual-motion machine of the first kind would deliver energy without an equal input or loss of stored energy. A machine of the second kind can balance its energy ledger, but it still violates the second law.

### Reversible and irreversible processes

A process is reversible if it can be undone while restoring both the system and its surroundings. The system must pass through equilibrium states in the ideal limit, and effects such as friction and heat flow across a finite temperature difference must be absent. Free expansion, friction, and heat conduction across a finite temperature difference are all irreversible. An isothermal expansion can be reversible if the gas stays arbitrarily close to equilibrium with the reservoir and the piston moves without friction.

An insulated gas can freely expand into a vacuum. The gas passes through nonequilibrium states and exchanges neither heat nor work. A reversible isothermal expansion can connect the same ideal-gas endpoints, but in that case the gas absorbs heat and delivers work. Compressing the gas reversibly would use work and return heat to a reservoir. It restores the gas, while the surroundings of the original free expansion have now changed.

### Reversible cycles

A cycle is reversible when every leg is reversible. Running the cycle backward must restore the reservoirs and any mechanical energy stores as well as the working gas. Heat exchange with a fixed-temperature reservoir then takes place isothermally, with the working substance arbitrarily close to the reservoir temperature.

An Otto cycle illustrates why a quasistatic gas path is not enough. If one fixed hot reservoir supplies the constant-volume heating leg, it stays hotter than the gas during that leg. Heat transfer across that finite temperature difference is irreversible. A cooler reservoir could make the gas retrace the leg, but it would not restore the original hot reservoir.

### Carnot’s theorem

<div class="theorem-box">

**Proof (Carnot efficiency as an upper limit).** Suppose a candidate engine has efficiency $$\epsilon>\epsilon_C$$. Run it forward with work output of magnitude $$W_{\rm out}$$, and give all that work to a reversed Carnot engine operating between the same reservoirs. The candidate takes $$Q_H=W_{\rm out}/\epsilon$$ from the hot reservoir. The reversed Carnot engine delivers $$Q_{H,C}=W_{\rm out}/\epsilon_C>Q_H$$ to it.

Both cycles have the same work magnitude, so $$Q_H-Q_L=Q_{H,C}-Q_{L,C}$$. Thus the heat extracted from the cold reservoir, after subtracting what the candidate engine puts into it, is

$$
Q_{L,C}-Q_L=Q_{H,C}-Q_H>0.
$$

That amount ends up in the hot reservoir. Neither working substance changes state over a full cycle, and all the work is exchanged internally. This violates the Clausius statement, so no engine between those reservoirs exceeds the Carnot efficiency.

</div>

### Maximum work and reversibility

Compare two paths between the same equilibrium states that exchange heat only with one reservoir. In this argument write $$W_{\rm out}$$ for work done *by* the gas, so $$W_{\rm out}=Q-\Delta U$$. The endpoint values of $$U$$ are fixed. Subtracting the two first-law equations gives

$$
W_{\rm out,irr}-W_{\rm out,rev}=Q_{\rm irr}-Q_{\rm rev}.
$$

Follow the irreversible path forward and the reversible one backward. The gas returns to its initial state, so the quantities in this equation are the net work delivered and the net heat absorbed over the combined cycle. If the work difference were positive, the cycle would convert heat from a single reservoir entirely into work, violating Kelvin–Planck. This comparison requires a reversible path under the same reservoir constraint.

To picture why a rapid expansion can deliver less work, imagine pulling a piston away faster than collisions can keep the gas near equilibrium. The pressure near the moving face can be much lower than in a slow expansion, even while the pressure deep in the gas is still high. In the limiting picture the piston outruns the molecules and leaves a temporary vacuum at its face. The displacement then produces almost no work because the gas exerts almost no force there.

---

## Thermodynamic entropy

For a reversible process,

$$
\Delta S = \int_i^f \frac{\delta Q_{\rm rev}}{T},
$$

and for a reversible *isothermal* transfer,

$$
\Delta S = \frac QT.
$$

Entropy is a **state property**, so different reversible paths between the same equilibrium states give the same $$\Delta S$$. For a reversible isothermal expansion of an ideal gas, the heat input is $$nRT\ln(V_f/V_i)$$. Dividing by $$T$$ gives $$\Delta S=nR\ln(V_f/V_i)$$.

<div class="theorem-box">

**Example.** An ideal gas goes from $$A=(V_i,T_0)$$ to $$B=(2V_i,T_0)$$. Find its entropy change along a reversible isotherm and along a reversible path that cools at fixed volume before expanding at fixed pressure.

<img class="note-img note-img--w480" src="/assets/physics/usapho/entropy-paths.svg" alt="Pressure-volume plot comparing the isothermal path from A to B with cooling down to C at fixed volume and expansion from C to B at fixed pressure" loading="lazy" decoding="async" />

Along the isotherm $$dU=0$$, so the heat input balances the expansion work, $$\delta Q_{\rm rev}=p\,dV$$. Substituting $$p=nRT_0/V$$ gives

$$
\Delta S_{AB}=\int_{V_i}^{2V_i}\frac{p\,dV}{T_0}
             =nR\int_{V_i}^{2V_i}\frac{dV}{V}
             =nR\ln 2.
$$

For the second route, cool from $$A$$ to $$C$$ until the pressure equals the pressure at $$B$$. Since $$p_C=p_B$$ and $$V_C=V_i=V_B/2$$, the ideal-gas law gives $$T_C=T_0/2$$. Then expand from $$C$$ to $$B$$ at constant pressure. To exchange heat reversibly while the gas temperature changes, the temperature of the body supplying or receiving heat must track the gas temperature in the reversible limit. For constant heat capacities the two integrals are

$$
\Delta S_{AC}=nC_V\int_{T_0}^{T_0/2}\frac{dT}{T}=-nC_V\ln2,\qquad
\Delta S_{CB}=nC_p\int_{T_0/2}^{T_0}\frac{dT}{T}=nC_p\ln2.
$$

The sum is $$n(C_p-C_V)\ln2=nR\ln2$$. Heat and work differ along the two paths, but the change in entropy is the same.

</div>

### Entropy change in a Carnot cycle

Take $$Q_H$$ and $$Q_L$$ to be positive magnitudes and use the same leg labels as on the [heat engine page](/notes/physics/thermodynamics/boltzmann-distribution-and-heat-engines/#the-carnot-engine).

| Leg | Working gas | Hot reservoir | Cold reservoir |
|---|---:|---:|---:|
| $$A\to B$$ at $$T_H$$ | $$Q_H/T_H$$ | $$-Q_H/T_H$$ | $$0$$ |
| $$B\to C$$, reversible adiabat | $$0$$ | $$0$$ | $$0$$ |
| $$C\to D$$ at $$T_L$$ | $$-Q_L/T_L$$ | $$0$$ | $$Q_L/T_L$$ |
| $$D\to A$$, reversible adiabat | $$0$$ | $$0$$ | $$0$$ |

The gas returns to its starting entropy, so adding its column gives $$Q_H/T_H=Q_L/T_L$$. The reservoirs therefore have zero *combined* entropy change too, even though each changes individually. On a temperature–entropy plot, expansion on the hot isotherm moves to the right and compression on the cold one moves back to the left. The reversible adiabats are vertical since $$S$$ is constant. The area of the rectangle is $$(T_H-T_L)(S_B-S_A)=Q_H-Q_L$$, the net heat absorbed and hence the net work delivered.

### The fundamental thermodynamic relation

For a simple compressible system at fixed particle number, combining reversible heat $$T\,dS$$ and reversible work on the gas $$-p\,dV$$ gives

$$
dU=T\,dS-p\,dV.
$$

This equation relates neighboring equilibrium states. It is derived using a reversible step, but its terms are all state variables. It does not say that the heat in an actual irreversible process equals $$T\,dS$$. At fixed amount of ideal gas, two independent state variables suffice; for example, $$T,V$$ determine $$p$$ through the equation of state. Substitute $$dU=nC_V\,dT$$ and $$p/T=nR/V$$ to get

$$
dS=\frac{dU+p\,dV}{T}=nC_V\frac{dT}{T}+nR\frac{dV}{V}.
$$

To use pressure instead of volume, write $$dV/V=dT/T-dp/p$$ and combine the temperature terms using $$C_p=C_V+R$$. Integrating between the equilibrium endpoints with constant heat capacities gives

$$
\Delta S = nC_V\ln\frac{T_f}{T_i} + nR\ln\frac{V_f}{V_i}
= nC_p\ln\frac{T_f}{T_i} - nR\ln\frac{p_f}{p_i}.
$$

Specializing: $$\Delta S = nR\ln(V_f/V_i)$$ for an isothermal process, $$nC_V\ln(T_f/T_i)$$ for isochoric, and $$nC_p\ln(T_f/T_i)$$ for isobaric.

### Entropy in reversible and irreversible processes

An isolated system exchanges no energy with its surroundings, but its parts can still exchange heat and work with one another. If an amount $$\delta Q$$ leaves one part and enters another at the same temperature in the reversible limit, their combined entropy change is $$-\delta Q/T+\delta Q/T=0$$. Reversible mechanical energy transfer without heat also leaves entropy unchanged. Friction is different: it dissipates mechanical energy into internal energy, so the original mechanical motion cannot be recovered just by running the motion backward.

For an amount of heat $$\delta Q>0$$ flowing from an object at $$T_H$$ to one at $$T_L<T_H$$, the combined entropy change is

$$
dS_{\rm total}=\delta Q\left(\frac1{T_L}-\frac1{T_H}\right)>0.
$$

Each object's entropy change here is evaluated at its own temperature, assuming it is internally in equilibrium during each small transfer. The transfer between them is irreversible because the temperatures are different. As they approach equilibrium, the bracket decreases but stays positive until their temperatures match. An irreversible gas process can likewise be analyzed by integrating along a reversible path between its equilibrium endpoints; the heat in that calculation belongs to the comparison path.

For a gas exchanging heat only with a single reservoir at constant temperature $$T_{\rm res}$$, the reservoir loses entropy $$Q/T_{\rm res}$$ when the gas absorbs heat $$Q$$. The entropy balance for the gas, reservoir, and any lossless work store is therefore $$\Delta S_{\rm total}=\Delta S_{\rm gas}-Q/T_{\rm res}\ge0$$. This gives $$\Delta S_{\rm gas}\ge Q/T_{\rm res}$$, with equality only for reversible operation. Use the reservoir's temperature in this balance; the gas may not have one well-defined temperature during the actual process.

<div class="theorem-box">

**Example.** An insulated ideal gas containing $$N$$ molecules free-expands into a vacuum until its volume doubles. Find the entropy change of the gas and surroundings.

Free expansion is irreversible, so we cannot integrate $$dQ/T$$ along the actual path. But entropy is a state function, and the endpoints have the same temperature ($$\Delta T = 0$$ for a free expansion). So connect them with a *reversible isothermal* expansion, for which

$$
\Delta S_{\text{gas}} = nR\ln\frac{V_f}{V_i} = Nk_B\ln 2.
$$

The surroundings exchanged no heat ($$Q = 0$$ in the real process), so $$\Delta S_{\text{surr}} = 0$$ and

$$
\Delta S_{\text{univ}} = Nk_B\ln2>0,
$$

confirming the process is irreversible — exactly what the second law demands.

</div>

### Entropy of an isolated system

<div class="theorem-box">

**Theorem (Second Law of Thermodynamics).** The total entropy of an isolated system never decreases:

$$
\Delta S \ge 0.
$$

</div>

Equality holds in the reversible limit. A system that exchanges heat can lose entropy, so include the relevant surroundings when testing the second law. For a cyclic engine, the working gas returns to its initial entropy. The reservoirs’ net change is $$Q_L/T_L-Q_H/T_H$$, so nonnegative entropy change requires $$Q_L/Q_H\ge T_L/T_H$$. This gives the Carnot bound again, now without using the ideal-gas law.

The entropy statement also rules out the two impossible devices above. Converting $$Q$$ from one reservoir entirely into work would give $$\Delta S_{\rm total}=-Q/T<0$$ because the engine is cyclic. Moving $$Q$$ from cold to hot without work or any other change would give $$\Delta S_{\rm total}=Q/T_H-Q/T_L<0$$. In each case energy could balance while total entropy would decrease.

---

## Statistical entropy

A **macrostate** specifies macroscopic constraints or a distribution, such as the volume and average energy of gas in a box. Average energy and total momentum do not tell you how individual molecules are moving. For example, a helium gas could have the equilibrium Maxwell distribution, or you could prepare a nonequilibrium distribution with all molecules at the same speed, half moving along $$+x$$ and half along $$-x$$. Both can have the same average energy and zero total momentum. A **microstate** goes further and specifies the particles’ positions and momenta. Velocities $$(v,v,-2v)$$ and $$(-v,-v,2v)$$ have the same speed distribution and zero total momentum, but describe different microstates.

The multiplicity $$\Omega$$ counts the microstates compatible with a macrostate. The statistical entropy is

$$
S=k_B\ln\Omega.
$$

For independent systems, the multiplicities multiply because each state of one system can be paired with every state of the other. Taking the logarithm makes the entropies add.

### Position states and expansion

Start with a position-only count. If a particle may be anywhere in an interval of length $$L$$, there are $$L/\Delta x$$ possible position bins. For $$N$$ labeled particles there are $$L/\Delta x$$ independent choices per particle, giving $$(L/\Delta x)^N$$ configurations. In three dimensions, divide a container of volume $$V$$ into cells of volume $$(\Delta x)^3$$. The same count gives $$\Omega_x=[V/(\Delta x)^3]^N$$. At fixed temperature the momentum factor is unchanged when the volume doubles. The position factor grows by $$2^N$$, so the entropy increase is $$k_B\ln(2^N)=Nk_B\ln2$$. The arbitrary cell size cancels in the ratio.

### Momentum states of a monatomic gas

The thermal momentum distribution is not uniform. The actual number of bins on the momentum axis is infinite, so simply counting every bin equally would not capture how the populated range changes with temperature. Instead, use the class calculation of the effective width. Assign the peak bin at $$p_x=0$$ a fixed reference weight $$\Lambda$$ and weight the other bins by their probability density relative to the peak:

$$
\frac{f_p(p)}{f_p(0)}=e^{-p^2/(2mk_BT)}.
$$

For bins of width $$\Delta p$$, sum these weights at $$p_x=j\Delta p$$. When the bin width is small compared with the Gaussian width, replace the sum by an integral:

$$
\begin{aligned}
\omega_p
&=\sum_{j=-\infty}^{\infty}\Lambda e^{-(j\Delta p)^2/(2mk_BT)}\\
&\simeq \frac{\Lambda}{\Delta p}\int_{-\infty}^{\infty}
       e^{-p_x^2/(2mk_BT)}\,dp_x
 =\frac{\Lambda}{\Delta p}\sqrt{2\pi mk_BT}.
\end{aligned}
$$

The key is $$\omega_p\propto\sqrt{T}$$. The three independent momentum components give $$\omega_p^3\propto T^{3/2}$$ per particle and $$\omega_p^{3N}\propto T^{3N/2}$$ for the whole gas. Multiply by the position count and remove permutations of identical particles to get the temperature and volume dependence:

$$
\Omega\propto \frac{V^N T^{3N/2}}{N!}.
$$

Here mass and the phase-space bin convention are held fixed. The bin argument gives the scaling of the count, not an absolute entropy independent of the arbitrary bin choices. For fixed $$N$$, $$1/N!$$ and the other constant factors cancel when we take the ratio of counts between two states:

$$
\Delta S=Nk_B\ln\frac{V_f}{V_i}
+\frac32Nk_B\ln\frac{T_f}{T_i}.
$$

### Gibbs’ mixing paradox

Take away a partition between identical gases, each with $$N$$ particles in volume $$V$$ at the same temperature. In a labeled count, the position factor would go from $$V^{2N}$$ to $$(2V)^{2N}$$ apart from bin constants. The apparent increase $$2Nk_B\ln2$$ comes from tracking which side every particle started on, even though the gases on both sides were identical.

Exchanging identical particles does not make a new state. Before removing the partition, divide the labeled count by $$(N!)^2$$: permutations within each half are redundant. Afterward, all $$2N$$ particles share the same volume, so divide by $$(2N)!$$. The momentum factors are unchanged, and the resulting entropy difference is

$$
\Delta S=k_B\left[2N\ln2+2\ln(N!)-\ln((2N)!)\right].
$$

For macroscopic $$N$$, use $$\ln N!\simeq N\ln N-N$$. Then $$\ln((2N)!)-2\ln(N!)\simeq2N\ln2$$, canceling the apparent increase. At thermodynamic scale there is no entropy of mixing for these identical samples. Equivalently, the volume-dependent entropy per particle goes as $$k_B\ln(V/N)$$, and removing the partition doubles $$V$$ and $$N$$ without changing $$V/N$$.

### Reversible adiabatic expansion in phase space

<img class="note-img note-img--w480" src="/assets/physics/usapho/thermo-adiabatic-phase-space.svg" alt="Equal-area schematic regions showing a wider position range and narrower momentum range after reversible adiabatic expansion" loading="lazy" decoding="async" />

During reversible adiabatic expansion, more positions become available as the volume grows, while the momentum distribution narrows as the gas cools. For a monatomic ideal gas, $$\gamma=5/3$$, so $$TV^{2/3}$$ stays constant. Substituting $$T_f/T_i=(V_i/V_f)^{2/3}$$ in the statistical result gives

$$
\frac{\Delta S}{Nk_B}=\ln\frac{V_f}{V_i}
 +\frac32\ln\left[\left(\frac{V_i}{V_f}\right)^{2/3}\right]
 =0.
$$

In terms of the diagram, for a cubical volume the position range along one axis scales as $$V^{1/3}$$ while the thermal momentum width scales as $$\sqrt T$$. Their product is fixed along this adiabat. During free expansion the gas keeps the same endpoint temperature, so there is no narrowing of the momentum distribution to cancel the larger position range.

:::equations

| Idea | Relation | Conditions |
|---|---|---|
| Entropy change | $$\Delta S=\int_i^f\delta Q_{\rm rev}/T$$ | Use a reversible path between the endpoints |
| Fundamental relation | $$dU=T\,dS-p\,dV$$ | Equilibrium, simple compressible system, fixed particle number |
| Ideal gas | $$\Delta S=nC_V\ln(T_f/T_i)+nR\ln(V_f/V_i)$$ | Constant $$C_V$$ |
| Reversible two-reservoir cycle | $$Q_H/T_H=Q_L/T_L$$ | $$Q_H,Q_L$$ are positive heat magnitudes |
| Second law | $$S_{\rm gen}=\Delta S_{\rm total}\ge0$$ | Include surroundings to form an isolated total system |
| Monatomic ideal gas | $$\Delta S=Nk_B\ln(V_f/V_i)+\tfrac32Nk_B\ln(T_f/T_i)$$ | Fixed amount and molecular mass |
| Microstates | $$S=k_B\ln\Omega,\quad\Delta S=k_B\ln(\Omega_f/\Omega_i)$$ | Equally weighted accessible microstates |

:::

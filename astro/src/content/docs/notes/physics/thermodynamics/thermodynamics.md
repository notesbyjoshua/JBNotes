---
title: "Thermodynamics Introduction"
description: "Physics notes on thermodynamics, temperature, heat transfer, ideal gases, work, internal energy, and the laws of thermodynamics."
sidebar:
  order: 1
---

## Temperature and thermal equilibrium

Two objects are in thermal contact when they can exchange energy by heating. If that contact produces no net heat flow, they are in thermal equilibrium. The **zeroth law** says that if objects $$A$$ and $$B$$ are each in thermal equilibrium with a third object $$C$$, they are in equilibrium with each other. This lets us compare their temperatures by using the same thermometer for both.

A thermometer tracks a reproducible change, such as the length of a rod, the volume of a liquid, electrical resistance, or the pressure of a fixed amount of gas. The ice and steam points of water at standard atmospheric pressure give the traditional Celsius reference points. Celsius and kelvin intervals have the same size.

### The gas thermometer

Keep the amount and volume of a dilute gas fixed. Its pressure is approximately linear in Celsius temperature, $$p=p_0+bT_C$$. Measure the pressure $$p_0$$ at the ice point and $$p_{100}$$ at the steam point, both defined at one atmosphere. The pressure rise per degree is $$b=(p_{100}-p_0)/(100^\circ\mathrm C)$$, so a pressure reading $$p$$ corresponds to $$T_C=(p-p_0)/b$$.

Extrapolating that line to zero pressure gives $$-p_0/b\approx-273.15^\circ\mathrm C$$. Kelvin uses the same size interval but takes this intercept as its zero, so $$T=T_C+273.15$$ when $$T_C$$ is the numerical Celsius reading. This is an extrapolation of dilute-gas behavior. A real gas may condense well before reaching that temperature.

## Molecular motion and internal energy

A particle in the model can be an atom, a molecule, or an ion, depending on what stays intact through the process. In a solid, particles vibrate near lattice sites. In a liquid, they remain near their neighbors briefly and then move to other locations. In a gas they travel between collisions. Translation, rotation, and vibration are all possible forms of microscopic motion.

Particles interact primarily through electromagnetic forces, such as attractions between oppositely charged ions in a crystal or between water molecules. **Internal energy** $$U$$ combines microscopic kinetic energy and the energy of these interactions, measured in the system’s center-of-mass frame. A container can gain bulk kinetic energy when you move it without warming the contents or changing their internal energy.

## Heat transfer

Heat $$Q$$ is energy crossing the system boundary because of a temperature difference. It is measured in joules. Conduction transfers energy through contact, convection carries it through bulk fluid motion, and radiation carries it by electromagnetic waves.

### Thermal conduction

In a uniform slab, each layer passes energy to its colder neighbor. The heat current increases with cross-sectional area $$A$$ and with the steepness of the temperature gradient. Fourier’s law gives a heat flux $$\vec j_Q=-k\nabla T$$, where $$k$$ is thermal conductivity. The minus sign points the flux toward lower temperature.

<img class="note-img note-img--w480" src="/assets/physics/usapho/thermo-conduction.svg" alt="An insulated slab conducts heat from its hot left face to its cold right face" loading="lazy" decoding="async" />

For a rod of length $$L$$ with insulated sides and fixed end temperatures $$T_H$$ and $$T_L$$, the steady temperature varies linearly. Putting its gradient into Fourier’s law gives the heat current

$$
P_{\rm cond}=kA\frac{T_H-T_L}{L}.
$$

To see where the diffusion equation comes from, take a thin slice between $$x$$ and $$x+dx$$. Write the signed heat current in the positive $$x$$ direction as $$P(x)=-kA\,dT/dx$$. The slice gains energy at the rate $$P(x)-P(x+dx)\simeq-(dP/dx)\,dx$$. It has mass $$\rho A\,dx$$, so its thermal energy increases at the rate $$\rho cA\,dx\,\partial_tT$$. Equating these rates and canceling the slice volume gives $$\rho c\,\partial_tT=k\,\partial_x^2T$$ for constant $$k$$. The three-dimensional version adds the imbalance of heat flow along the other two directions:

$$
\rho c\,\partial_t T=-\nabla\cdot\vec j_Q=k\nabla^2 T,
\qquad \alpha=\frac{k}{\rho c}.
$$

The diffusivity $$\alpha$$ controls how quickly a temperature difference spreads. In the steady one-dimensional rod, $$\partial_tT=0$$ implies $$d^2T/dx^2=0$$, which is why the temperature profile is linear.

### Thermal radiation

A surface at absolute temperature $$T$$ emits power $$P_{\rm em}=e\sigma AT^4$$, where $$e$$ is emissivity and $$\sigma\approx5.67\times10^{-8}\ \mathrm{W\,m^{-2}\,K^{-4}}$$. An ideal blackbody absorbs all incident radiation and has $$e=1$$. Emissivity and absorptivity agree when compared at the same wavelength and direction. In the simple model where one constant $$e$$ describes both, a surface surrounded by an enclosure at $$T_{\rm s}$$ absorbs $$e\sigma AT_{\rm s}^4$$. Its net radiative loss is then $$e\sigma A(T^4-T_{\rm s}^4)$$. Equal temperatures give no net transfer even though both bodies are still radiating.

### Heat capacity and latent heat

Heat capacity describes how much energy must be added as heat to raise temperature along a specified process. For a body of mass $$m$$ with approximately constant specific heat $$c$$,

$$
C=\frac{\delta Q}{dT},\qquad c=\frac{C}{m},\qquad Q=mc\Delta T.
$$

The process matters because some heat can go into work. Water has a comparatively large specific heat, approximately $$4.2\times10^3\ \mathrm{J/(kg\,K)}$$.

During melting or boiling at fixed pressure, the phase can change while the temperature stays at the transition temperature. An amount $$m$$ that melts or vaporizes absorbs heat $$Q=mL_{\rm lat}$$, where $$L_{\rm lat}$$ is the latent heat per unit mass for that transition. The energy goes into changing internal energy and, especially for vaporization, doing expansion work against the surroundings.

## Work and the first law

Internal energy can rise without heat entering. When two surfaces slide, friction reduces their mechanical energy by $$f\Delta x_{\rm rel}$$ for constant friction magnitude $$f$$. If both are included in an insulated system and this energy is dissipated internally, their combined internal energy rises by that amount.

For a sealed gas under a piston of area $$A$$, an outward displacement $$dx$$ changes the volume by $$dV=A\,dx$$. Work done **on** the gas is negative during expansion against a positive resisting pressure. In the usual piston model,

$$
\delta W=-F_{\rm ext}\,dx=-p_{\rm ext}A\,dx=-p_{\rm ext}\,dV,
\qquad W=-\int_{V_i}^{V_f}p_{\rm ext}\,dV.
$$

For a mechanically reversible path $$p_{\rm ext}=p$$ in the limiting sense, so the signed area under a pressure–volume curve gives the work. Different paths between the same states can enclose different areas.

<div class="theorem-box">

**Theorem (First law of thermodynamics).** For a closed system with no change in bulk mechanical energy,

$$
\Delta U=Q+W,
$$

where $$Q>0$$ denotes heat entering the system and $$W>0$$ denotes work done on it.

</div>

An insulated gas can warm during compression because $$Q=0$$ and $$W>0$$. Both heat and work describe how energy crosses the boundary, while $$U$$ is a property of the equilibrium state.

This also explains why the latent heat is not necessarily the internal energy change. In a phase transition at constant pressure with volume work only, the first law gives $$\Delta U=mL_{\rm lat}-p\Delta V$$. For vaporization, some of the supplied heat goes into pushing back the surroundings as the vapor takes up more volume.

## The ideal gas

For a dilute gas, model the molecules as particles whose own volumes are negligible and whose interactions are limited to brief elastic collisions. Pressure comes from momentum transferred to the walls. For a fixed amount of ideal gas, internal energy depends on temperature. At a common pressure and temperature, equal gas volumes contain equal numbers of molecules by **Avogadro’s law**. The particle count is $$N=nN_A$$, where $$n$$ is the number of moles and $$N_A\approx6.022\times10^{23}\ \mathrm{mol^{-1}}$$.

In a mixture of nonreacting ideal gases, each gas contributes a **partial pressure** equal to the pressure it would exert alone in the same container at the same temperature. The wall receives impacts from every species, so **Dalton’s law** gives $$p=\sum_i p_i$$. If two gas samples initially occupy equal volumes at the same temperature and are then combined in a container of that same volume, their initial pressures add to give the final pressure.

### Boyle’s law and isothermal processes

At fixed temperature and particle count, $$pV=p_iV_i$$. In a quasistatic expansion, this gives the work done on the gas:

$$
W=-\int_{V_i}^{V_f}p\,dV
  =-p_iV_i\int_{V_i}^{V_f}\frac{dV}{V}
  =-p_iV_i\ln\frac{V_f}{V_i}.
$$

Because the ideal gas ends at the same temperature, $$\Delta U=0$$. The gas must absorb $$Q=-W$$ during an expansion to replace the work it delivers.

### Gay-Lussac’s law and isochoric processes

At fixed volume and particle count, $$p/T$$ stays constant. There is no volume work. The heat absorbed goes into internal energy, giving $$Q_V=\Delta U=nC_V\Delta T$$ for constant molar heat capacity $$C_V$$.

The fixed-volume process is a convenient way to *measure* the energy change, but the result for $$\Delta U$$ also applies to an ideal gas that changes volume. Since $$U$$ depends only on $$T$$ for this gas, any two paths between the same temperatures give the same $$\Delta U$$. With the additive energy reference suppressed, this model writes $$U=nC_VT$$.

### Charles’s law and isobaric processes

At fixed pressure and particle count, $$V/T$$ stays constant. The gas does work when it expands, so $$W=-p\Delta V$$. For the same temperature rise, the gas requires more heat than in the fixed-volume case. The extra heat is the energy $$p\Delta V$$ needed to do that work.

### Equation of state and paths

To combine the experimental laws, connect $$(p_i,V_i,T_i)$$ to $$(p_f,V_f,T_f)$$ by two convenient steps. First change the volume to $$V_f$$ at temperature $$T_i$$; Boyle’s law gives the intermediate pressure $$p_*V_f=p_iV_i$$. Then keep $$V_f$$ fixed and change the temperature to $$T_f$$; Gay-Lussac’s law gives $$p_*/T_i=p_f/T_f$$. Eliminating $$p_*$$ gives $$p_iV_i/T_i=p_fV_f/T_f$$. This relates the states even if the gas actually took a different path. The constant is proportional to the amount of gas, so

$$
pV=nRT=Nk_BT,\qquad R=N_Ak_B.
$$

At constant pressure this gives $$p\Delta V=nR\Delta T$$. Substituting into the first law,

$$
Q_p=\Delta U-W=nC_V\Delta T+p\Delta V
   =n(C_V+R)\Delta T.
$$

By definition $$Q_p=nC_p\Delta T$$, so $$C_p-C_V=R$$. The difference is the expansion work per mole per kelvin at constant pressure.

The two forms of the gas law use $$R\approx8.31\ \mathrm{J/(mol\,K)}$$ and $$k_B\approx1.38\times10^{-23}\ \mathrm{J/K}$$. As a scale check, one mole at $$0^\circ\mathrm C$$ and $$1\ \mathrm{atm}$$ occupies $$V=RT/p\approx0.0224\ \mathrm{m^3}=22.4\ \mathrm L$$.

For fixed $$n$$, two of $$p,V,T$$ determine the third. Each equilibrium state is a point on a pressure–volume diagram. A **quasistatic** process travels slowly enough for successive states to be approximately in equilibrium, so the path can be drawn as a curve. Equilibrium endpoints can also be marked for a rapid process, but a dashed line joining them is only a guide if the gas has no single pressure or temperature in between.

### Adiabatic processes

An adiabatic process has $$Q=0$$. For a mechanically reversible ideal-gas path, the first law gives $$nC_V\,dT=-p\,dV$$. This already gives the sign of the temperature change: an insulated gas cools when it expands and does work. To get the pressure as a function of volume, differentiate $$pV=nRT$$ at fixed $$n$$:

$$
nR\,dT=p\,dV+V\,dp.
$$

Eliminate $$dT$$ between the two equations:

$$
-R\,p\,dV=C_V(p\,dV+V\,dp)
\quad\Longrightarrow\quad
C_VV\,dp+C_pp\,dV=0.
$$

Divide by $$C_VpV$$ and integrate from the initial to the final state, taking $$\gamma=C_p/C_V$$ to be constant:

$$
\frac{dp}{p}+\gamma\frac{dV}{V}=0
\quad\Longrightarrow\quad
\ln\frac{p_f}{p_i}+\gamma\ln\frac{V_f}{V_i}=0
\quad\Longrightarrow\quad p_fV_f^\gamma=p_iV_i^\gamma.
$$

Using the ideal-gas law to eliminate $$p$$ or $$V$$ gives the equivalent forms $$TV^{\gamma-1}=\mathrm{constant}$$ and $$p^{1-\gamma}T^\gamma=\mathrm{constant}$$. Use whichever form contains the variables given in the problem. At a state $$(p,V)$$, an isotherm has slope $$-p/V$$ and an adiabat has slope $$-\gamma p/V$$. Since $$C_p>C_V$$, the adiabat is steeper: increasing the volume reduces pressure, and the accompanying cooling reduces it further.

Write $$K=p_iV_i^\gamma$$. The work done on the gas is

$$
\begin{aligned}
W&=-K\int_{V_i}^{V_f} V^{-\gamma}\,dV\\
 &=\frac{K}{\gamma-1}\left(V_f^{1-\gamma}-V_i^{1-\gamma}\right)
 =\frac{p_fV_f-p_iV_i}{\gamma-1}.
\end{aligned}
$$

The last expression also follows from $$W=\Delta U=nC_V(T_f-T_i)$$ since $$\gamma-1=R/C_V$$ and $$pV=nRT$$. In an expansion $$W<0$$ with this sign convention.
### Free expansion into a vacuum

When a partition breaks in an insulated vessel, a gas spreads into the evacuated space. It pushes against no resisting pressure and exchanges no heat, so $$W=Q=0$$ and $$\Delta U=0$$. An ideal gas then has equal initial and final temperatures. There is no quasistatic path between the endpoints during the actual expansion. Although it is adiabatic in the sense of zero heat transfer, the reversible relation $$pV^\gamma=\mathrm{constant}$$ does not apply.

The [Boltzmann distribution and heat engines](/notes/physics/thermodynamics/boltzmann-distribution-and-heat-engines/) notes explain how molecular motion produces pressure and how gas processes combine into cycles.

:::equations

| Idea | Relation | Conditions |
|---|---|---|
| Conducted heat current | $$P_{\rm cond}=kA(T_H-T_L)/L$$ | Uniform rod, steady flow, insulated sides |
| Heat diffusion | $$\partial_t T=\alpha\nabla^2T,\quad\alpha=k/(\rho c)$$ | Constant material properties, no internal heating |
| Emitted radiation | $$P_{\rm em}=e\sigma AT^4$$ | Absolute temperature |
| Heating or phase change | $$Q=mc\Delta T,\quad Q=mL_{\rm lat}$$ | Constant $$c$$ for a temperature change, latent heat for a phase change |
| First law and piston work | $$\Delta U=Q+W,\quad W=-\int p_{\rm ext}\,dV$$ | Work on the gas is positive |
| Ideal gas and partial pressure | $$pV=nRT=Nk_BT,\quad p=\sum_i p_i$$ | Ideal-gas model |
| Isothermal | $$W=-nRT\ln(V_f/V_i),\quad Q=-W$$ | Reversible ideal-gas path |
| Gas heat capacities | $$Q_V=nC_V\Delta T,\quad Q_p=nC_p\Delta T,\quad C_p-C_V=R$$ | Constant heat capacities, fixed volume or pressure as indicated |
| Adiabat | $$pV^\gamma=\mathrm{constant},\quad TV^{\gamma-1}=\mathrm{constant}$$ | Reversible ideal gas, constant heat capacities |
| Adiabatic work on the gas | $$W=\Delta U=nC_V\Delta T=(p_fV_f-p_iV_i)/(\gamma-1)$$ | Ideal gas, constant heat capacities, no heat transfer |

:::

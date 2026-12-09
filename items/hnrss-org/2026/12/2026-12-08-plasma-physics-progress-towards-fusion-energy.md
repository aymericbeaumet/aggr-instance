---
title: Plasma physics progress towards fusion energy
link: https://www.fusionenergybase.com/articles/fusion-physics-part-2-plasma-physics-progress-towards-fusion-energy-lawson-criteria
source: hnrss-org
published: 2026-12-08T16:04:57Z
updated: 2026-12-08T16:04:57Z
first_seen: 2026-12-09T04:41:17.174269232Z
authors:
- sam
content: extracted
html: 2026-12-08-plasma-physics-progress-towards-fusion-energy.html
remote_preview:
  url: https://www.fusionenergybase.com/articles/fusion-physics-part-2-plasma-physics-progress-towards-fusion-energy-lawson-criteria/cover.jpg
---

*“Don’t follow leaders / Watch the parkin’ meters” - Bob Dylan*[^1]

*The text of this article was written without the use of AI. The interactive graphics were generated with AI assistance. The data in the graphs come from [Phys. Plasmas 32, 112106 (2025)](https://pubs.aip.org/aip/pop/article/32/11/112106/3371239/Continuing-progress-toward-fusion-energy-breakeven)*.

## Introduction

In this article we go inside a plasma to build your intuition about how near or far a fusion experiment is from the physics conditions needed for a useful fusion energy system. After reading this article you'll understand how the physics performance of most fusion energy experiments are evaluated.

This is the second article in a series. [Part 1](https://www.fusionenergybase.com/articles/fusion-physics-part-1-scientific-gain-and-fusion-power-plants) explored the power flows outside of the plasma in envisioned fusion power plants. No need to read that article first as each article is self-contained.

## Fusion

The deuterium-tritium[^2] (D-T) fusion reaction is the rearrangement of a deuterium nucleus and a tritium nucleus (both of which are isotopes of hydrogen) to form a helium nucleus and a neutron, both of which fly off at high speed as shown in Figure 1.

Figure 1. A conceptual animation of the deuterium-tritium fusion reaction. The red circle around the fusion process is only there to draw your eye which will become more important in subsequent animations. The relative incoming and outgoing speeds are not to scale. If they were to scale the outgoing speeds would be much faster.

In this process, a small fraction of the mass of the reactants is converted[^3] to the kinetic energy of the outgoing reaction products. The helium nucleus carries 20% of the kinetic energy and the neutron carries 80% of the kinetic energy. Sometimes helium nuclei are called alpha particles, though here we just call them helium nuclei.

## Scattering

Most interactions between nuclei don't result in fusion. The most likely outcome is that they bounce or "scatter" off each other, as illustrated in Figure 2.

Figure 2. A conceptual animation of a scattering interaction between a deuterium and tritium nucleus due to their positive charges which repel each other. This is by far the most common interaction that occurs.

## Plasma

Scattering events are much more likely to occur than fusion events. Therefore, to generate many fusion events, it's necessary to generate even more scattering events, and for many of those scattering events to occur at high speed to overcome their mutual repulsion. One way to do this is to heat a deuterium-tritium gas mixture to very high temperature which creates a plasma, the fourth state of matter. In a plasma the electrons are unbound from atoms, resulting in a gas of charged particles (negatively charged electrons and positively charged ions, which in a fusion plasma are bare nuclei). Figure 3 is a two-dimensional conceptual illustration of a tiny amount of D-T plasma confined by some imaginary force inside a circular ring. Electrons are not shown.

Figure 3. A conceptual representation of a tiny amount of fusion plasma. Electrons are not shown. When a fusion reaction occurs, the emitted helium nucleus slows down as it transfers its energy to the plasma and the emitted neutron exits the plasma in a straight line. This view should be considered as an extreme zoom-in and slow-motion conceptual representation. In a cubic centimeter of fusion plasma there would be anywhere from trillions to tens of a trillion trillion of such nuclei, all bouncing around in three dimensions, far faster than the eye can see. In this cartoon, heliums are removed after they slow down and are replaced with deuterium and tritium fuel so the animation continues indefinitely.

Increasing the temperature slider in the given range increases the average speed at which nuclei collide and therefore the rate of fusion reactions. When a fusion reaction occurs, the uncharged neutron exits the plasma in a straight line because it has no charge with which to interact with other charged particles in the plasma. The helium nuclei carry two positive charges and slow down through scattering events, transferring their kinetic energy to electrons and other nuclei, providing self-heating.

## Self heating in an idealized plasma

If we zoom out a bit and consider the net effect of these microscopic processes, the picture shown in Figure 4 comes into view. Only fusion events are shown in this view, and as the temperature slider is increased, the cumulative effect of individual fusion reactions are aggregated into arrows which represent the power flows within the plasma (self heating from helium) and exiting the plasma (neutrons).

Figure 4. A conceptual representation of a fusion plasma only showing fusion events. The cumulative self-heating from helium fusion products and power in escaping neutrons is indicated by arrows. Turning on "Show X-rays and heating," we find that in this highly idealized scenario, self-heating equals X-ray cooling at the rightmost location of the slider, 4.3 keV (approximately 50 million degrees C). Arrow widths show the relative levels of power accurately.

Although the plasma is confined by some imaginary mechanism in Figure 4, there is still a flow of power out of the plasma by X-rays generated by electrons (not shown) bouncing around within the plasma. These X-rays are called "bremsstrahlung" and remove energy from hot fusion plasmas, cooling them.

Toggling "Show X-rays and heating" displays arrows representing the heating power into the plasma and the X-ray power exiting the plasma. Notice that self heating grows faster than X-ray cooling so that when the temperature reaches 4.3 keV (about 50 million degrees C) the self heating catches up to X-ray cooling and the high temperature is sustained without any external heating. This point is the threshold of ignition for this idealized scenario with perfect plasma confinement. We’ll discuss ignition further below.

## Analogy to chemical combustion

The scenario illustrated above (extremely hot plasmas, cooling by X-rays, self heating by helium, etc.) may seem strange because it's far outside our day-to-day experience. However, drawing an analogy to chemical combustion (fire) will help us develop an intuition about these processes because we all have some human intuition about how fire works.

## Burning wood

Burning wood is a good analogy to develop an intuition for the performance of a magnetic confinement fusion experiment.

Figure 5. A conceptual representation of a wood fireplace. Adjust the level of fireplace insulation/wood dryness and the size of the match flame to visualize its effect on scientific gain, the ratio of power released by the logs to the power delivered by the flame across the threshold of the fireplace.

Consider a small stack of wet wood logs in a drafty fireplace shown in Figure 5. Holding a lit match to the logs we get a bit of smoldering to occur and our intuition correctly tells us that this is not a very useful fire. We can quantify this “usefulness of the fire” by the ratio of power released from the combustion of the logs to the heating power applied by the match flame across the boundary of the fireplace. This ratio is the scientific gain[^4] $(Q_{\rm sci}$) discussed in [Part 1](https://www.fusionenergybase.com/articles/fusion-physics-part-1-scientific-gain-and-fusion-power-plants) but with the fireplace replacing the vacuum vessel and the combustion reactions replacing fusion reactions. This initial damp wood and drafty scenario has a low scientific gain of 0.1.

If however, the wood is dry, in an insulating fireplace, and arranged just right, self heating from the combustion of the logs can exceed the heat provided by the match. We call a fire that is primarily self-heated “burning”.

Once a fire reaches the burning stage, the match may then be withdrawn completely (the applied heating becomes zero), and if the conditions are right, self heating sustains the burning of the logs. At this point the scientific gain becomes infinity and we call this situation “ignition”. When a stack of wood ignites, self heating exceeds all cooling mechanisms (for example from evaporation of water from the wood or drafts carrying off the heat) and the logs will continue to burn until the fuel is exhausted, or the cooling exceeds the self heating (for example by water tossed from a bucket), ending the ignited state.

## Magnetic confinement fusion (MCF)

The power flows in a fireplace are analogous to those in magnetic confinement fusion machines which are illustrated conceptually in Figure 6.

Figure 6. A conceptual representation of power flows in a magnetic confinement fusion system. Adjust the confinement quality and heating power to visualize its effect on scientific gain, the ratio of power released in fusion reactions to the external heating power crossing into the vacuum vessel.

We won’t cover how magnetic confinement works here, but roughly speaking, magnetic fields hold the hot plasma and insulate it from the vacuum vessel’s inner wall. Microwaves or particle beams replace the match, and a deuterium-tritium plasma replaces the wood logs. Cooling happens not by evaporation of water or cold drafts but by emission of X-rays or by heat leaking out through thermal conduction to the wall of the machine.

In the plasma, when self heating by fast-moving helium nuclei exceeds the external heating power, the plasma is said to be in a burning state. Quantitatively, because the helium nuclei carry 1/5th of the fusion power, this occurs when the total fusion power is five times or more the absorbed external heating power. In the ideal case where all external heating power is absorbed by the plasma, this corresponds to $Q_{\rm sci} = 5$.

$Q_{\rm sci}$ can continue to increase past five as self heating from the helium fusion products becomes the dominant heating mechanism and in principle ignition $(Q_{\rm sci} = \infty)$ can occur, although most planned magnetic confinement fusion power plants anticipate operating with some non-zero external heating because external heating provides an element of control.

## Internal combustion

A piston compressing an air-diesel mixture in a cylinder is a good analogy to develop an intuition about what's going on in an inertially confined fusion plasma.

Figure 7. A conceptual animation of a piston compressing an air-diesel fuel mixture. Adjust the slider to make the cylinder wall symmetrical and the compression fast enough to ignite the air-diesel mixture.

Consider a piston which rapidly compresses an air-diesel mixture in a cylinder as shown in Figure 7. If the cylinder was machined poorly, or the piston does not compress fast enough (or both), the temperature of the air-diesel mixture will increase somewhat and some burning of the fuel may occur, but the cooling (mixing of additional cold air with the hot air-fuel mixture) will outweigh the self heating and only a small amount of combustion will occur.

If however, the cylinder is accurately machined and the piston compresses very fast, self heating from combustion of the air-fuel mixture will exceed all cooling and a small explosion occurs near the end of the compression stroke, releasing combustion energy and pushing back against the piston. While scientific gain can be defined in this scenario (typically on an energy basis integrated across the entire stroke), ignition is a prerequisite for high enough scientific gain so that's the threshold we focus on here.

## Inertial confinement fusion (ICF)

Laser inertial confinement fusion can be understood similarly. In laser ICF the piston is not cylindrical but rather a spherical capsule which is driven inwards from every direction by laser light or X-rays as shown in Figure 8. At peak compression, the only confining mechanism is the inertia of the fuel itself, hence the name.

Figure 8. A conceptual animation of an inertial confinement fusion experiment. Adjust the sliders to make the compression more symmetrical and fast enough to ignite the fusion fuel.

If the compression isn’t symmetric or occurs too slowly then the cooling (due to mixing of the fuel with the cold enclosing material) exceeds the rate of compressional heating and ignition doesn’t occur. If however, the conditions are just right (or the laser is powerful enough to overcome imperfections) the self heating from fusion reactions will exceed all cooling and the fusion fuel will ignite and briefly stay ignited until the cooling from expansion of the capsule ends the burn.

## The Lawson criteria

In 1955 J.D. Lawson was trying to understand what level of gain would be required for a useful fusion energy system[^5] (i.e., one that makes net electricity) and what criteria affect gain. The gain (specifically, $Q_{\rm sci}$) requirements for a useful fusion system are covered in [Part 1 of this series](https://www.fusionenergybase.com/articles/fusion-physics-part-1-scientific-gain-and-fusion-power-plants). Here we trace his work to determine the criteria that affect $Q_{\rm sci}$, drawing on the intuition developed in the previous sections.

Lawson proposed two thought experiments to help understand the situation. The first was exactly what we showed in Figure 4, highlighting the "ideal ignition temperature" of 4.3 keV.

The second was a thought experiment in which a plasma of density $(n)$ was raised to a temperature $(T)$ and maintained at that temperature for a time duration $(\tau$) during which fusion energy would be released.[^6] This too was a highly idealized scenario with perfect confinement (cooling only by X-rays), no impurities, uniform density and temperature, and 100% absorption efficiency of applied heating.

Given those assumptions, and using an energy balance argument, Lawson determined that the ratio of fusion energy released to the heating energy absorbed by the plasma (equivalent to $Q_{\rm sci}$, assuming perfect heating absorption efficiency) depends on two separate things:

- the temperature $T$
- the product of fuel density $n$ and how long the fusion reactions proceeded for, $\tau$

The way to think about this result is that the temperature is one knob that simply must be high enough so that nuclei bounce into each other fast enough for fusion reactions to happen (recall Figure 3). The second knob is the product of density and how long fusion reactions occur for $(n \tau)$. At lower density fewer reactions occur so more time for reactions to occur is needed. And if there's shorter time available, increased density compensates. The two can be traded off for each other.

The relationship between $Q_{\rm sci}$ and these two knobs in this highly idealized scenario is illustrated in Figure 9 by drawing curves of constant scientific gain on a plot where the horizontal axis is the temperature and the vertical axis is the product of density and how long the fusion reactions go on for.

Figure 9. A plot of contours of constant $Q_{\rm sci}$ against temperature $T$ on the horizontal axis and product of fuel density and duration $n \tau$ on the vertical axis for a highly idealized scenario: An impurity-free plasma of uniform density $n$ is raised to a temperature $T$ instantaneously and maintained at that temperature for $\tau$ seconds. Perfect plasma confinement is assumed (cooling only by X-rays) and 100% of the heating energy is absorbed by the plasma.

There are three things to note in Figure 9.

- First, to achieve high fuel gain, high temperatures, and separately, high $n \tau$ are both required.

- Second, once a burning plasma is achieved, the path to higher gain requires relatively little increase in $T$ or $n \tau$ (which is consistent with our intuition from lighting a fireplace).

- Third, because what matters is the product of $n$ and $\tau$, they can be traded off in equal measure. In practice, MCF is on the low density, high $\tau$ (or $\tau_{\rm E}$, to be discussed in the next section) end of this spectrum while ICF is on the high density, low $\tau$ end. There are approaches which target the intermediate range of each density and $\tau$ and these are typically magneto-inertial fusion (MIF) concepts which utilize both magnetic fields and inertial confinement.

## Incorporating real-world effects and experimental results

To analyze experimental data against the Lawson criteria for a particular value of scientific gain or ignition, we have to incorporate additional effects which are reflected in Figure 10.[^7]

Figure 10. Red contours of constant scientific gain for tokamak-like MCF experiments and black curve indicating the threshold of ignition typical of laser ICF concepts. Only ICF experiments (black X's and grey dots) correspond to the black curve (and do not correspond to the red contours). The NIF shot from August 8th 2021 which achieved ignition is highlighted with a gold box and is the final "graduating" NIF datapoint on this plot. Press the play button to watch the tremendous progress towards high scientific gain and ignition over the past 70+ years.

## The curves in Figure 10

The red contours represent the expected levels of scientific gain for magnetic confinement experiments given experimentally achieved temperature $T$ (horizontal axis) and products of density and energy confinement time $n \tau_{\rm E}$ (vertical axis, $\tau_{\rm E}$ is explained in the next section). The contours are adjusted based on assumptions about temperature and density profiles, and about heating efficiencies of advanced tokamaks. Their finite widths correspond to a range of assumed impurity levels. Strictly speaking the red contours only apply to advanced tokamaks but they are roughly what one would expect for most MCF experiments. They do not apply to ICF experiments (the black X's and the grey dots).

The black ignition curve separates an ignited ICF experiment from a non-ignited experiment given experimentally achieved temperature $T$ (horizontal axis) and products of density and duration that the plasma is inertially confined $n \tau$ (horizontal axis). There are corrections made to this curve from the ideal case which account for the dynamic nature of ICF implosions and the fact that bremsstrahlung losses are suppressed in ICF because the dense shell of fuel prevents X-rays from escaping. The black curve only applies to ICF experiments (black X’s and grey dots) and doesn’t apply to the other experiments.

ICF experiments graduate from this plot once they achieve ignition because for them, further improvements in scientific gain depend on other factors not analyzed here (for example symmetry of the implosion and the fraction of fuel burn-up). The NIF shot from August 8th, 2021 which achieved ignition in its central "hot spot" was that graduating shot for the NIF, hence the gold box surrounding it.

## Energy confinement time $\tau_{E}$

There is another time measurement entirely distinct from $\tau$ discussed previously (the duration that fusion reactions occur for). This is the energy confinement time $\tau_{\rm E}$ which is how long it takes the thermal energy in a fusion plasma to leak out through channels other than X-rays. So far we have assumed this quantity to be infinite since the only cooling we accounted for were X-rays. An extension of Lawson's analysis[^8] shows that it's the *smaller* of $\tau$ and $\tau_{\rm E}$ that matters in when evaluating the "Lawson product" $n \tau$ or $n \tau_{\rm E}$. For MCF $\tau_E$ is typically smaller so it's what matters for MCF experiments. For ICF $\tau$ is typically smaller so it's what matters for ICF experiments.

## Fuels used in experiments

All curves assume that D-T fuel is used, but we plot points for all experiments, most of which didn't use D-T fuel (they typically use only deuterium or regular hydrogen). Their position on the plot indicates the the scientific gain (red contours, MCF experiments) or nearness to ignition (black curve, ICF experiments) they would have achieved had they used D-T fuel. The experiments which did use D-T fuel on Figure 10 are TFTR, JET, OMEGA, and NIF.

## The Triple Product

By pressing the play button in Figure 10, the remarkable 70+ year progress of fusion experiments towards high gain and the achievement of ignition is visible. Another way to show this progress is to calculate the product of all three parameters, density, temperature, and the smaller of $\tau$ and $\tau_{\rm E}$ of each experiment giving a single number, the “triple product” which can be compared across experiments.

Figure 11. Record triple products by fusion concept highlighting the progress of different fusion concepts over time. Hatched boxes show projections of future results for experiments under constructions for which a peer-reviewed physics basis had been published prior to the referenced 2025 publication.

Figure 11 tells the story of fusion research and development over time: the rise of the tokamak starting in the late 1960s which then flattened out, progress of laser inertial fusion and the achievement of ignition in 2021 (and graduation from this plot) and the future plans of the SPARC and ITER tokamaks. Projections for other experiments under construction with a published physics basis in peer-reviewed journals will be added to subsequent versions of this interactive plot.

It’s important to note that while the triple product is a useful figure of merit, the temperature is an independent criterion and must be in the multi-keV range to achieve any appreciable levels of scientific gain.

## Beyond physics progress: Scientific gain

Figures 10 and 11 are useful for showing the progress towards scientific breakeven $(Q_{\rm sci} > 1)$ and ignition. But once these levels are achieved, experiments graduate to the challenge of achieving high enough scientific gain using D-T fuel for their particular envisioned power plant concept. The plot below shows the achieved scientific gain in actual deuterium-tritium experiments over time.

Figure 12. Actually achieved levels of scientific gain $Q_{\rm sci}$ are plotted against the year achieved. The achievement of the National Academies' definition of ignition[^9] was achieved in December 2022 by the NIF.

## Beyond the physics

If you’ve read this far you’ve developed a solid intuition for the requirements of a useful fusion energy system based on what’s happening outside the plasma ([Part 1](https://www.fusionenergybase.com/articles/fusion-physics-part-1-scientific-gain-and-fusion-power-plants)) and what’s happening inside the plasma (this article). It’s important to note though, that achieving the physics performance needed for a useful fusion system, while necessary, is not sufficient for the widespread deployment of fusion energy.

Figure 13. The three (not entirely independent) requirements for commercially viable fusion energy are represented visually as three axes.

The other necessary conditions are competitive economics (which incorporates many engineering issues surrounding materials and fuel cycle), and the social acceptance of fusion energy (which incorporates many issues of social license, regulation, nonproliferation, waste disposition, among others). Both of those topics are equally important as the physics to the widespread deployment and utilization of fusion energy.

[^1]: [Subterranean Homesick Blues](https://www.youtube.com/watch?v=MGxjIBEZvx0)

[^2]: Deuterium and tritium are isotopes of hydrogen with one and two neutrons, respectively. This article focuses on deuterium-tritium fusion fuel because its physics requirements are the least extreme of all fusion fuels and is therefore the fuel pursued by most (but not all) fusion energy efforts. Other fuels (e.g., deuterium-helium 3, deuterium-deuterium, proton-boron 11) have different reaction characteristics and economic tradeoffs and are not discussed here, although many of the principles described here are relevant to them too.

[^3]: The conversion from mass to energy is governed by the famous equation 48. It's not only nuclear reactions that exchange mass for energy. Chemical reactions (discussed in the section on chemical combustion) follow the same exchange rate.

[^4]: In this fireplace example, we assume that the all the heat from the match is absorbed by the wood. In practice this is not the case (nor is it the case in analogous fusion experiments). A related metric is fuel gain 49, the ratio of fusion power to heating power *absorbed by the fuel*. For the purposes of the thought experiments in this article we assume that 100% of the heating power is absorbed by the fuel (in both the fireplace and MCF example). Figure 10 accounts for realistic heating absorption efficiencies in magnetic confinement experiments in the contours of 50.

[^5]: J. D. Lawson, "Some Criteria for a Useful Thermonuclear Reactor," A.E.R.E. Report GP/R 1807, Atomic Energy Research Establishment, Harwell, U.K., December 1955.

[^6]: Lawson originally assumed no self-heating in his second thought experiment but we include it here since it turns out to be a relevant for most planned fusion power plants.

[^7]: Thanks to [Monarch Kumar](https://www.linkedin.com/in/monarchkumar/) for originally suggesting an interactive version of this plot and building an initial prototype.

[^8]: This extension to Lawson's second thought experiment is presented in [Wurzel & Hsu, Physics of Plasmas 29, 062103 (2022)](https://doi.org/10.1063/5.0083990)

[^9]: National Research Council, [*Review of the Department of Energy's Inertial Confinement Fusion Program: The National Ignition Facility*](https://doi.org/10.17226/5730) (Washington, DC: National Academy Press, 1997), p. 10. This report used an "operative" definition of ignition which is different than the physics definition used in this article. They defined ignition to be the ratio of fusion yield to laser energy greater than one which is identical to our definition of scientific breakeven 51.

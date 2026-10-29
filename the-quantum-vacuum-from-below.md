---
title: The Quantum Vacuum from Below
---

# The Quantum Vacuum from Below

2026.10.16

With little else on my plate lately, I finally read Volovik's *The Universe in a Helium Droplet*, a book I had been meaning to read for a long time, and jotted down some reading notes here. I have not read much recent research literature in condensed matter theory; I picked up this book right after taking a course in many body theory, and since it was written in 2002 before the wave of topological insulators, please feel free to point out any outdated or mistaken views. Superfluid helium is the subject of this book: a system with known atomic composition and interactions, yet rich in low energy quasiparticles and collective excitations. Through it, Volovik examines in detail how particles, effective fields, and symmetries emerge at low energy scales, and conversely tries to understand and search for the quantum vacuum of our universe.

---

Traditional Grand Unification Theory (GUT) starts from a unified symmetry at high energies and studies how it breaks step by step as the energy scale decreases. In superfluid $^3\mathrm{He}$, Volovik sees the opposite path: as the energy scale drops, the effective theory of quasiparticles instead exhibits new symmetries, a line of thought he calls the anti-GUT scenario.

To start with a basic fact: liquid helium in its ground state is packed with atoms and their quantum correlations, yet to internal quasiparticles, this ground state is a vacuum free of excitations. In a paired superfluid, Bogoliubov quasiparticles are formed by particle hole mixing; they can be created, propagate, and be annihilated without adding or removing helium atoms. In this way, the many body background redefines what counts as a "vacuum" and what counts as a "particle".

In $^3\mathrm{He}$-A, this distinction gets interesting. Its Cooper pairs have a p-wave orbital pairing structure, and the orbital angular momentum selects a direction $\hat{\mathbf l}$. The pairing gap varies with the momentum direction and closes right along this axis, leaving two zero energy nodes at $\pm p_F\hat{\mathbf l}$ on opposite ends of the Fermi surface—what Volovik calls Fermi points. Within a fixed physical spin branch, the particle and hole components of a Bogoliubov quasiparticle form a two component space, namely the Nambu pseudospin space here. Near a Fermi point, the Hamiltonian can be expanded in the three Pauli matrices $\boldsymbol{\tau}$ acting on this space, with momentum deviations in three directions entering as their respective coefficients to form the Hamiltonian of a massless chiral Weyl fermion. Its chirality is determined by the relative orientation of the momentum direction and the pseudospin texture, while the spectrum forms a Weyl cone with the Fermi point as its apex. Before electroweak symmetry breaking, quarks and leptons in the Standard Model are organized by such left handed and right handed Weyl fields as well. Nonrelativistic atoms in $^3\mathrm{He}$-A thus produce low energy equations of motion of the same form as those of Standard Model fermions.

But can these Fermi points be eliminated by small perturbations? Consider a sphere in momentum space enclosing a Fermi point: the expansion coefficients form a pseudospin vector. As the momentum sweeps across the enclosing sphere, the direction of this vector sweeps across another sphere, forming a hedgehog texture radiating outward in all directions. The number of times this map wraps around the pseudospin sphere is an integer—the topological charge carried by the Fermi point—which continuous deformations cannot arbitrarily change. A small perturbation can shift the Fermi point, but cannot directly erase it; as long as the energy gap remains open on the enclosing sphere, the total topological charge inside the sphere will not change.

![Schematic from an article](https://picx.zhimg.com/80/v2-9dfcd0f1d69e04da5d811419d5094bb0_720w.webp?source=d16d100b)

Superfluid pairing in $^3\mathrm{He}$ is a spin-triplet state, so quasiparticles have two spin branches. Comparing $^3\mathrm{He}$-A with another p-wave pairing state, the planar state, one finds that the two can have identical quasiparticle spectra. In $^3\mathrm{He}$-A, the topological charges of the two branches at the same point have the same sign and add up; in the planar state, the directions of orbital angular momentum of the two branches are opposite to each other, so their topological charges cancel each other out. Thus, two states that look equally gapless can have completely different topological stability: for a Fermi point with nonzero net topological charge in $^3\mathrm{He}$-A to disappear, it must meet a Fermi point carrying the opposite topological charge and annihilate with it. It is the global momentum space topology that protects the existence of Weyl particles.

Meanwhile, the pairing orientation in $^3\mathrm{He}$-A can bend in space and vary in time, causing the Fermi points to shift along with the local background. Quasiparticle momentum is then measured relative to the shifting Fermi point, and the orientation and slopes of the Weyl cone also vary with the pairing background. Changes in the node position become the effective gauge potential felt by the quasiparticles, while the orientation and slopes of the Weyl cone are described by an effective vierbein.

Because the same many body background both shifts the Fermi points and deforms the Weyl cones, the effective gauge potential and effective geometry share a common origin.

---

The closer one gets to a Fermi point, the smaller the higher order momentum corrections become relative to the linear term, and many details of the full quasiparticle spectrum gradually drop out of the Weyl equation. Provided the Fermi points have the appropriate topology, different microscopic interactions and spectra far from the Fermi points can lead to the same class of low energy chiral fermions. A low energy observer can measure the slopes of the Weyl cone and the chirality of the Fermi points, yet may not be able to tell which microscopic structure actually constitutes the vacuum; this mapping is inherently many to one. This leads to a question: if **different microscopic systems can give rise to similar low energy worlds**, how much information about the microscopic structure can we still discern from these low energy laws?

Imagine an observer who can only study low energy quasiparticles in $^3\mathrm{He}$-A. As he keeps raising the experimental energy, the first thing he discovers may not be new elementary particles, but nonlinear corrections appearing in the Weyl dispersion. In $^3\mathrm{He}$-A, because propagation velocities along and perpendicular to the orbital axis differ drastically, higher order dispersion corrections become significant already at the low energy scale $E_{\mathrm{Lorentz}}\sim\Delta_0^2/E_F$, where $\Delta_0$ is the pairing gap scale and $E_F$ is the Fermi energy. Pushing further into the high energy regime, he gradually encounters the full dynamics of pairing and the fermionic system, eventually discovering that this world is made of nonrelativistic helium atoms. The relativistic propagation he once took for a fundamental law only emerges in this specific many body vacuum of atoms. Extrapolating to the real world, could the particles, gauge fields, and geometry familiar to us also be just the low energy manifestations of some deeper quantum vacuum? Unfortunately, tracking down such microscopic structure would require probing energies beyond the Planck scale, around $10^{19}\text{ GeV}$, well out of reach of current experiments.

---

Since low energy universality wipes out microscopic information and direct probes cannot reach the scale, why does Volovik still believe quantum liquids can help us study the physical vacuum? The answer lies in finding physical conditions that assess candidate microscopic vacua: even if a model produces the right chiral fermions, it may not produce the gauge fields and the dynamics of the effective geometry experienced by those particles.

$^3\mathrm{He}$-A exposes precisely this limitation. The effective action of the background fields comes from the quantum response of the fermionic vacuum to spatial deformations. Even if the pairing orientation varies extremely slowly on the macroscopic scale, the virtual processes participating in this response still sum over the entire momentum space, inevitably pulling in high energy states far from the Fermi points. Specifically, the coefficient of the Maxwell term is dimensionless in energy, and the leading ultraviolet dependence of the induced term is logarithmic, allowing the relativistic contribution of low energy Weyl fermions to stand out; the coefficient of the Einstein Hilbert curvature term, however, has dimensions of energy squared, giving the induced contribution a much stronger quadratic ultraviolet sensitivity to the high energy cutoff. In these high energy regimes that dominate the effective gravitational dynamics, $^3\mathrm{He}$-A quasiparticles have long deviated from the Weyl dispersion, so the liquid's nonrelativistic structure, gradient energy, and other collective responses enter the effective action. As a result, while $^3\mathrm{He}$-A gives quasiparticles an approximately relativistic propagation geometry, **it fails to yield** the gravitational dynamics required by the Einstein equations.

This dynamical disconnect is rooted in an inverted hierarchy of energy scales inside $^3\mathrm{He}$-A: the high energy integral governing the induced action extends all the way up to the Fermi energy $E_F$, whereas the Weyl dispersion of the quasiparticles deviates from the Lorentz form at a much lower scale, allowing high energy nonrelativistic degrees of freedom to take over. Yet this specific failure works in reverse to establish a criterion for assessing physical vacua.

Volovik thus points out that for a collective background to naturally possess relativistically covariant dynamics, the hierarchy of energy scales must be completely reversed: the physical cutoff of the induced action must set in before Lorentz invariance breaks down, satisfying $E_{\mathrm{cutoff}}\ll E_{\mathrm{Lorentz}}$. Under such a hierarchy, the quantum responses dominating the field dynamics are confined within the regime where the relativistic form remains intact, strongly suppressing noncovariant microscopic corrections. The more exact the effective symmetries of the real world, the stricter the requirements on this hidden organization of energy scales.

---

Of course, an important question still remains: what determines the energy of the vacuum itself? In gravitational theory, this becomes the cosmological constant problem. Even without particle excitations, zero point fluctuations remain. Naively summing these energies up to the Planck scale yields a vacuum energy density roughly 120 orders of magnitude higher than the value corresponding to the accelerated expansion of the Universe—a catastrophic divergence. We can use effective field theory to describe particles on top of the vacuum, yet we seem unable to obtain the vacuum energy from these particles alone. To resolve this, Volovik treats the vacuum as a droplet of macroscopic quantum liquid capable of maintaining its own thermodynamic equilibrium.

Although atoms in an isolated liquid droplet undergo complex microscopic interactions and zero point motion, the system always reaches internal mechanical equilibrium at a specific density. By the zero temperature thermodynamic relations of a system with conservation of particle number, the total energy density $\epsilon(n)$, atomic number density $n$, chemical potential $\mu$, and pressure $P$ satisfy the thermodynamic potential identity:

$$\widetilde{\epsilon}(n) \equiv \epsilon(n) - \mu n = -P$$

In self sustained equilibrium at zero external pressure, the thermodynamic potential density $\widetilde{\epsilon}$ felt by effective gravity must vanish identically. Quantum fluctuations inside the droplet do not vanish into thin air; rather, they are completely canceled out by microscopic interatomic interactions and high energy degrees of freedom in global thermodynamic equilibrium. What vanishes is the full thermodynamic vacuum energy of the system, not the zero point energies of individual low energy fields vanishing separately.

We also know that a false vacuum phase transition releases latent heat (otherwise why call it a false vacuum or metastable phase?), yet this does not prevent the effective vacuum energy from being zero both before and after the phase transition. For an isolated liquid droplet at zero external pressure, once this released latent heat is carried away and the system returns to zero temperature, the droplet adjusts its density by expanding or contracting its volume. The chemical potential $\mu$ is readjusted accordingly, allowing the system to reestablish mechanical equilibrium with $P=0$ in the new ground state, so that the effective vacuum energy $\widetilde{\epsilon} = -P$ vanishes both before and after the phase transition. The quasiparticle spectrum, condensation energy, and even the phase to which the vacuum belongs have all changed, and the exothermic process has lowered the total microscopic energy, yet what ultimately determines the effective vacuum energy is still the thermodynamic equilibrium of the system as a whole.

Of course, the cosmological constant of the real Universe, while tiny, is not strictly zero. From this perspective, this tiny value no longer comes from the naive divergence of zero point energy, but is a macroscopic residual left when perturbations such as matter production and curvature drive the vacuum away from zero pressure equilibrium.

---

In short, Volovik hopes to turn these calculable, falsifiable microscopic mechanisms emerging from liquid helium into a criterion for examining the physical vacuum. (This is not some claim that the Universe is literally a droplet of liquid helium; Volovik explicitly demonstrates in the book why the derivation fails.) As for what kind of deeper underlying organization is truly capable of supporting the effective reality we inhabit, that is an ultimate question.

PS: 1. Gemini is good. Although relying on it to write is unreliable and I ended up typing almost every word myself, it is genuinely fast at locating things in the book.
2. When I have time, I will write about string net condensation in the latter part of Xiaogang Wen's book.
3. I cannot shake the feeling that finishing this post will get me labeled a crank. For the record, I stayed completely faithful to the original book and included almost no personal ideas of my own (lol).

<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']],
    processEscapes: true
  }
};
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

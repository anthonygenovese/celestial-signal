# Multi-Messenger Reference Note

Short anchors for the celestial-signal / catch-cache idea. Not a full paper — just the pieces that map cleanly onto observation windows, information-preserving messengers, and shared ritual.

## Super-Kamiokande solar neutrinos

Super-K detects $^8$B solar neutrinos primarily via elastic neutrino-electron scattering in ultrapure water. The recoil electron is relativistic enough to emit Cherenkov light (threshold ~0.57 MeV/c for electrons; cone half-angle ~42° in water). ~11,000 inward-looking 20" PMTs record the ring pattern.

- Direction: maximum-likelihood fit to the Cherenkov ring (angular resolution ~25° at 10 MeV).
- Energy: proportional to detected photoelectrons (resolution ~14% at 10 MeV).
- Fiducial volume cut (2 m inward) reduces backgrounds. Rate is ~tens of events per day in the 22.5 kt fiducial mass.
- Flavor: $\nu_e$ has both charged- and neutral-current scattering; $\nu_{\mu,\tau}$ only neutral-current (~15% of the $\nu_e$ cross-section), so oscillation suppresses the observed rate.

This is a low-energy, directional, continuous messenger. The Sun is always the source; the window is just whether you are underground with a clean target.

## IceCube reconstruction (tracks vs cascades)

IceCube instruments ~1 km³ of Antarctic ice with ~5,160 digital optical modules. Neutrino interactions produce Cherenkov light from secondary charged particles.

- **Tracks**: mostly muon-neutrino charged-current events. Long, elongated light patterns. Excellent directional resolution (median <1°, often ≤0.3° for high-energy contained tracks). Energy is partial (only the visible segment of the muon).
- **Cascades**: electron-neutrino CC, neutral-current, or tau decays. Compact, roughly spherical light deposition. Better energy calorimetry (~15% or better when contained), poorer direction (few degrees). Used for Galactic-plane diffuse emission.
- Reconstruction uses photon arrival times + charge. High-energy events can be pointed back to sources; lower-energy DeepCore events need denser instrumentation and specialized algorithms.

Neutrinos are the extreme information-preserving messenger: magnetic fields and dust do not scramble their direction. Detection is passive — the detector only lights up when the rare interaction happens.

## SNR shock-acceleration (DSA) sketch

Diffusive shock acceleration at supernova remnant shocks is the leading mechanism for Galactic cosmic rays up to the knee (~PeV).

Test-particle steady-state spectrum at a strong shock:

$$s = \frac{3U_1}{U_1 - U_2} \approx 2$$

for compression ratio $r = U_1/U_2 \approx 4$ (strong shock). Particles gain energy each time they cross the shock (Fermi cycle). Acceleration time-scale:

$$t_{\rm acc} \approx \frac{3r(\kappa_1 + r\kappa_2)}{(r-1)V_s^2}$$

where $\kappa$ are diffusion coefficients upstream/downstream and $V_s$ is shock speed.

Real remnants are time-dependent: free-expansion → Sedov-Taylor → post-adiabatic. High-energy particles are produced early and can escape; lower-energy particles are released later. Observed injection spectra needed by propagation models are softer (~2.4) than pure test-particle DSA, consistent with escape, magnetic-field amplification, and late-stage effects. Gamma-ray pion-decay bumps and TeV emission from young SNRs (Cas A, RX J1713, Tycho, etc.) support the picture. Charged cosmic rays themselves cannot be pointed back because magnetic fields scramble their paths — hence the value of neutrinos and gamma rays as multi-messenger companions.

## Mapping onto satellite / BitChat-style catch-cache

- **Sky as gate**: Venus morning-star apparitions already encode latitude and season. A neutrino or high-energy photon alert can be treated the same way — only “catchable” when the observer is under the right geometric window (local sidereal time, elevation, or simply “Sun is up / Venus is morning star”).
- **Information-preserving vs scrambling**: ordinary photons and charged cosmic rays can be deflected or absorbed. Neutrinos (and to a lesser extent gamma rays) preserve which-path information. A passive satellite or ground detector that only records when the interaction occurs does not actively probe and therefore does not collapse the record the way an active measurement would.
- **BitChat / peer-to-peer layer**: the window is the ritual and the access control. Once someone inside their window receives the alert (via public X post, satellite downlink, or local Bluetooth), they can share it offline with nearby peers. No central server needs to know who is where; the sky and the radio mesh do the filtering.
- **Scarcity as engine**: PeVatron or IceCube alerts are rare. The same emotional logic as a four-month quiet period before the next Venus window applies — attention moves, and the off-season practice is to find whose window is open and pour into them.

These are reference anchors only. The kernel remains the Venus morning-star window + X broadcast + optional offline mesh. Multi-messenger sources simply supply rarer, cleaner “messengers from space” that can ride the same ritual.

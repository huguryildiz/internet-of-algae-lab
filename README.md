<!-- markdownlint-disable MD033 MD041 -->
<!-- Inline HTML is intentional: centered hero header and badge row. -->

<p align="center">
  <img src="assets/icon.svg" alt="Internet of Algae Lab logo" width="120" height="120">
</p>

<h1 align="center">Internet of Algae Lab</h1>

<p align="center">
  <strong>Interactive Channel Simulations for Photosynthetic Molecular Networks</strong><br>
  <sub>A single static page that turns the end-to-end algae communication models of Akyildiz et al. (IEEE TMBMC 2026), plus the MTDM modulation scheme from their NANOCOM ’26 paper, into live, parameter-driven simulations. Press Start and watch the molecules arrive.</sub>
</p>

<p align="center">
  <a href="https://ioa-lab.algaentia.com"><img src="https://img.shields.io/badge/ioa--lab.algaentia.com-020810?style=for-the-badge&logo=vercel&logoColor=3EF2A0" alt="The public page"></a>
  &nbsp;
  <a href="index.html"><img src="https://img.shields.io/badge/index.html-0F3040?style=for-the-badge&logo=html5&logoColor=FAF8F4" alt="The interactive page"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Static%20%C2%B7%20no%20build-0F3040?style=for-the-badge&logoColor=white" alt="Static, no build step">
  <img src="https://img.shields.io/badge/KaTeX%20vendored-0F3040?style=for-the-badge&logo=latex&logoColor=white" alt="KaTeX vendored">
  <img src="https://img.shields.io/badge/WebGL%20hero-0F3040?style=for-the-badge&logo=webgl&logoColor=3EF2A0" alt="WebGL bioluminescence hero">
  <a href="https://doi.org/10.1109/TMBMC.2026.3711050"><img src="https://img.shields.io/badge/IEEE%20TMBMC%202026%20%C2%B7%20doi-0F3040?style=for-the-badge&logoColor=white" alt="Reference paper DOI"></a>
  <a href="https://doi.org/10.1145/3818305.3830272"><img src="https://img.shields.io/badge/ACM%20NANOCOM%20%E2%80%9926%20%C2%B7%20doi-0F3040?style=for-the-badge&logoColor=white" alt="Companion paper DOI"></a>
  <img src="https://img.shields.io/badge/QS%20%C2%B7%20VOC%20%C2%B7%20Electrical%20%C2%B7%20Optical-0F3040?style=for-the-badge" alt="Four signaling modalities">
</p>

---

## Overview

Interactive, browser-based teaching simulations of the four communication channels that algae
colonies use — built as an educational companion to:

> I. F. Akyildiz, S. H. Sayin, E. I. Saygili, and B. D. Unluturk, **"The Internet of Algae:
> End-to-End Communication-Theoretic Models for Photosynthetic Molecular Networks,"** *IEEE
> Transactions on Molecular, Biological, and Multi-Scale Communications*, vol. 12, pp. 796–816,
> 2026. doi: [10.1109/TMBMC.2026.3711050](https://doi.org/10.1109/TMBMC.2026.3711050)

A separate MTDM tab covers Molecular Type Division Multiplexing, taken from a
second, shorter paper by the same authors:

> I. F. Akyildiz, S. Sayin, E. I. Saygili, and B. D. Unluturk, **"Molecular Type Division
> Multiplexing via Algae Volatile Organic Compounds,"** in *Proc. NANOCOM ’26*, St. John’s, NL,
> Canada, 2026, pp. 127–128. doi: [10.1145/3818305.3830272](https://doi.org/10.1145/3818305.3830272)

## What it does

One self-contained page (`index.html`) with a tab per signaling modality, plus Compare, MTDM and About tabs:

| Tab | Physics simulated | Range / latency niche |
| --- | --- | --- |
| **Quorum Sensing** | 1-D diffusion–reaction PDE with a logistic source; thresholded Michaelis–Menten receiver | mm — minutes-to-hours |
| **VOC · Airborne** | Closed-form advection–diffusion–decay Green's function; ligand–receptor binding ODE | m–km — seconds-to-minutes |
| **Electrical · Cable** | Reduced cable equation (live finite-difference solve); sigmoidal voltage-gated receiver | cm–m — ms-to-s |
| **Optical · Bioluminescence** | Inverse-square + Beer–Lambert channel (Petzold water types); flash waveform + Hill photoreceptor | cm–m — 153–254 ms in the paper's numerical figures |

Each tab has a **live particle animation** (press *Start* to watch molecules, voltage pulses, or
photons travel from the transmitter to the receiver, with arrival counters), plus
**attenuation-vs-distance** and **delay-vs-distance** curves recomputed in the browser from the
paper's equations, parameter tables, and the figure-reproduction conventions documented below.
A *Compare* tab reports both the paper's qualitative Table V category and the numerical optical
latency shown in Figs. 21 and 23.

The MTDM tab treats each of `N` VOC species as its own
sub-channel with `L` concentration levels, for `N log2 L` bits per symbol. It recomputes the
NANOCOM ’26 scheme comparison (Table 1), the bits-per-symbol scaling (Fig. 2) and the
BER-vs-SNR curves (Fig. 3). This link is micrometre-scale free diffusion to an absorbing receiver
and shares no parameter with the airborne channel on the VOC tab. Its live animation follows the
paper's Fig. 1: each species' molecules random-walk with their own `D_i` toward one receptor each,
and a toggle switches the receiver between MTDM (each species sampled at its own peak) and
MRSK-style ratio keying (all sampled at the heaviest species' peak), so the ratio-drift penalty
shows up in the running bit-error count.

## Faithfulness and scope

- The deterministic channel/receiver equations, tabulated parameters, and the *channel-only vs.
  end-to-end* distinction follow the reference paper. No figures are copied from the publication;
  every curve is recomputed. Optical end-to-end attenuation is shown as two explicitly different
  quantities: the primary dynamic evaluation of Eqs. (47), (50), and (53), and a labelled
  quasi-steady reconstruction of Fig. 22. They are not treated as interchangeable.
- The paper does not tabulate every initial or source convention needed to regenerate its figures.
  The inverse-calibrated conventions are `N(0) = 0.003224 K` and a 1.47 boundary-cell source
  weight for QS; a `5e-8 M` reference concentration for the VOC impulse magnitude; and, for
  optical, a 0.15 s flash start plus a single `0.2445` scale standing in for the unreported
  absolute emitted irradiance. Everything else in the optical chain follows the paper directly:
  both delay metrics use its stated ρ = 0.5, the emitted signal is the Eq. (42) flash train with
  Table IV's [1.0, 1.1] amplitudes, and the end-to-end delay is integrated at every distance — its
  flatness is a photoreceptor-saturation result rather than an assumption. The published
  end-to-end *attenuation* figure still requires the quasi-steady Hill response. At `K_R = 5e5`
  and `d = 5 m`, the literal dynamic Eq. (53) value is approximately `0.923`, while the Fig. 22
  reconstruction is approximately `0.973`. The interface and tests retain both rather than hiding
  the difference in a calibration constant. These are numerical figure-reproduction conventions
  inferred from the plots, not independently measured biological parameters.
- Three blocks that the paper specifies but never plots are implemented here as documented
  reconstructions: the multi-species VOC encoder (Eqs. 13–21, including the stimulus vector,
  the coupling matrix and the bound-receptor codeword), the explicit ion-channel transmitter
  (Eqs. 28–29), and the branch-junction conditions (§VI-A-3). The paper tabulates no values for
  any of them and publishes no figure to check them against, so the regression suite pins them by
  structural invariants only, and their defaults leave the plotted curves untouched.
- **The bit-error-rate panels are a teaching extension, not part of the paper.** The paper is
  deliberately deterministic and leaves noise/SNR/capacity analysis open (§X). The BER layer
  assumes on–off keying with additive Gaussian receiver noise, BER = Q(A/2σ), and is marked
  *"extension — not in paper"* wherever it appears.
- **MTDM follows the NANOCOM ’26 paper, not the journal paper.** Table 1, Fig. 2 and Eqs. (1)–(2)
  are recomputed from their closed forms. At the defaults the bps column differs from Table 1 by
  −2.3 % to +0.4 %, because Stokes–Einstein gives `D_min = 6.72e-10 m²/s` where the paper rounds
  to 6.7; the species masses between 62 Da and the heaviest species are spaced linearly, which the
  paper does not specify. The paper names no detector for Fig. 3. Its MTDM curves were identified by
  digitizing the figure as Gray PAM with Gaussian noise of constant variance `n̄_max`, and the
  regression suite pins eleven digitized points within 0.05 decades. Its MRSK curves match no
  decoder derivable from the paper or from Kilic & Akan, so the page computes its own MRSK-style
  ratio keying and overlays the published MRSK curves as digitized markers. On algae VOCs the
  computed curve floors at a few percent at the defaults while the published one rises toward 0.5; the gap is shown, not
  tuned. The paper's 5 % ISI figure holds for one earlier symbol; summed over all earlier symbols
  the worst-case tail at `κ = 20` is about 12 %.
- The animated particle counters are stochastic illustrations. They are not Monte Carlo estimates
  of the deterministic attenuation and delay curves and should not be used as validation data.

## Parameter provenance

The complete machine-readable ledger is
[`provenance/model-parameters.json`](provenance/model-parameters.json). The most consequential
non-tabulated values are summarized below.

| Model item | Value or convention | Status | Evidence boundary |
| --- | --- | --- | --- |
| QS initial population | `N(0) = 0.003224 K` | Inferred from figure | Needed for Figs. 5–8; not reported |
| QS boundary source | weight `1.47`, domain `12 mm` | Inferred / numerical | Boundary quadrature and domain not reported |
| VOC impulse scale | `5e-8 M` | Inferred from figure | Needed for nonlinear Figs. 12–13 |
| Multi-species VOC coefficients | three-phase cosine pattern | Illustrative reconstruction | Eqs. 13–21 give structure, not coefficients |
| Electrical ion-channel parameters | normalized `g0`, leak, reversal potential | Illustrative reconstruction | Eqs. 28–29 give structure, not values |
| Electrical junction geometry | equal daughters, default `M=1`, `x_J=0.3 m` | Illustrative reconstruction | Junction laws are given; geometry is not |
| Optical flash timing | start `0.15 s`; 3 flashes, `0.30 s` spacing | Inferred / assumed | Eq. 42 gives neither count nor emission times |
| Optical absolute scale | `0.2445` | Inferred from figure | Absolute emitted irradiance is not reported |
| Optical `A_S`, paper path | dynamic Eq. 47 peak ratio | Paper equation | Canonical `As` output |
| Optical `A_S`, figure path | quasi-steady Hill peak | Figure reconstruction | Matches Fig. 22; exposed as `AsFigure` |

Numerical discretization controls are optional script-level arguments and do not alter the visible
canonical defaults. Their convergence is checked separately by `tests/numerical-convergence.mjs`.

The ledger covers the journal paper only. The MTDM section has no entries in it. Its deterministic
results rest on one unreported convention (linear spacing of intermediate species masses); the Fig. 3
detector and noise assumptions are listed in the MTDM bullet above.

## Running

It is a static site — no build step.

```bash
# any static server works, e.g.:
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly from the filesystem also works.

## Third-party components

- **[KaTeX](https://katex.org)** (MIT) — vendored under `assets/katex/` for math typesetting.
- **[Radiant Shaders](https://radiant-shaders.com)** "Bioluminescence" (MIT,
  [pbakaus/radiant](https://github.com/pbakaus/radiant)) — WebGL hero background, adapted and
  recolored to this page's palette (inline in `index.html`).
- Google Fonts: Newsreader, IBM Plex Sans, IBM Plex Mono (loaded from fonts.googleapis.com).

The reference papers (`docs/*.pdf`) are **not** checked in — they are listed in `.gitignore` and
kept only as local comparison copies for numerical verification; access the papers via the DOIs above.

## Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25146650.svg)](https://doi.org/10.5281/zenodo.25146650)

Cite the [13 December 2026 snapshot](https://doi.org/10.5281/zenodo.25146651) to identify this exact archive. The [project DOI](https://doi.org/10.5281/zenodo.25146650) covers all versions.

## License

Code is released under the [MIT License](LICENSE). Neither reference paper is covered by this
repository's MIT license. The journal paper is © IEEE; use its DOI for the publisher version. The
NANOCOM ’26 paper is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
which is what allows the page to overlay its digitized Fig. 3 MRSK curves with attribution.

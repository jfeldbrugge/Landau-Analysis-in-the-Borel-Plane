---
title: Additional Video Material - *Landau Analysis in the Borel Plane*
author: Job Feldbrugge, Luke Lippstreu and Andrew J. McLeod
header-includes:
  - |
    ```{=html}
    <link rel="icon" href="figures/icon.png" type="image/x-icon">
    ```
include-before:
  - |
    ```{=html}
    <div class="topnav">
      <a href="https://jfeldbrugge.github.io/">Home</a>
      <a href="https://jfeldbrugge.github.io/Projects-and-Codes/">Projects and Code</a>
    </div>
    ```
---

This page accompanies the paper *Landau Analysis in the Borel Plane* [arXiv link to follow]. Its animation follows the Borel plane of the bubble integral along a closed path around its threshold, the motion behind Figure 2 of the paper.

---

## The bubble around its threshold

**Description:** The Lee–Pomeransky representation of the one-loop bubble with masses $m_1$ and $m_2$ has three critical points: the tadpoles $x_1$ and $x_2$, where one Feynman parameter vanishes, and the bubble $x_{12}$ in the interior. Their critical values $V_1 = -1/(4m_1^2)$, $V_2 = -1/(4m_2^2)$ and $V_{12} = s/\Lambda$, with the Källén function $\Lambda = \big(s - (m_1+m_2)^2\big)\big(s - (m_1-m_2)^2\big)$, set the singularities $\log V_k + 2\pi\mathrm{i}n$ of the Borel transforms, one for every sheet $n$. The left panel shows the closed path in the complex $s$ plane, around the threshold $s = (m_1+m_2)^2$, where $\Lambda = 0$. The right panel shows the Borel plane, where the critical values of the tadpoles stay fixed, each with its half-line (red), along which the Laplace integral runs. Since $V_{12}$ has a simple pole at the threshold, the column of singularities $\log V_{12} + 2\pi\mathrm{i}n$ (purple) moves down by $2\pi$, and every singularity ends where its neighbour began (open circles). On the way, the copy $\log V_{12} + 2\pi\mathrm{i}$ (bold) crosses the half-lines of $x_2$ and $x_1$ (stars), to which it is Stokes adjacent (dashed edges). At each crossing, the thimble of the tadpole jumps, $\mathcal{J}_j \to \mathcal{J}_j + q\,K_{j,12}\,\mathcal{J}_{12}$, with $q = e^{2\pi\mathrm{i}\epsilon}$. The thimble $\mathcal{J}_{12}$ itself returns as $-q^{-1}\mathcal{J}_{12}$, since the winding of $V_{12}$ multiplies it by $q^{-1}$ and the Gaussian prefactor $(\det Y_{12})^{-1/2}$ changes sign. The discontinuity across the threshold therefore localises onto $\mathcal{J}_{12}$, the cut bubble. No third critical value lies between a tadpole and the bubble, so the Stokes constants stay fixed, and the path shows no higher-order Stokes phenomenon. The masses carry small opposite phases, $m_1^2 = e^{0.18\mathrm{i}}$ and $m_2^2 = 2.25\,e^{-0.18\mathrm{i}}$, which separate the two half-lines.

**Referenced in:** Figure 2

**Animation:** [BubbleThreshold.mp4](figures/BubbleThreshold.mp4)

![The Borel plane of the bubble along a closed path around its threshold](figures/BubbleThreshold.mp4){width=100%}

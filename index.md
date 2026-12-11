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

This page accompanies the paper *Landau Analysis in the Borel Plane* [arXiv link to follow]. Its two animations follow the simplest Feynman integral with a Stokes phenomenon, the one-loop bubble, along a closed path around its threshold: the first in the Borel plane, as in Figure 2 of the paper, and the second in terms of the Lefschetz thimbles. The page ends with the monodromy matrix of this path.

---

## The bubble integral

The one-loop bubble, with external momentum $p$, $p^2 = s$, and internal masses $m_1$ and $m_2$,

![The one-loop bubble](figures/Bubble.svg){width=40%}

is the family of integrals
$$
I_{\nu_1\nu_2} = \int \frac{\mathrm{d}^D k}{\mathrm{i}\pi^{D/2}}\, \frac{1}{\big(-k^2 + m_1^2\big)^{\nu_1}\big(-(k+p)^2 + m_2^2\big)^{\nu_2}} ,
$$
with $D = 4 - 2\epsilon$. In the Lee–Pomeransky representation, Eq. (1) of the paper, it becomes a two-dimensional integral over the Feynman parameters $\alpha_1$ and $\alpha_2$ of the two propagators,
$$
I_{\nu_1\nu_2} = \frac{\Gamma(\lambda)}{\Gamma\big(2\lambda - \nu_1 - \nu_2\big)} \int_0^\infty\!\!\int_0^\infty \frac{\mathrm{d}\alpha_1\,\alpha_1^{\nu_1-1}}{\Gamma(\nu_1)}\,\frac{\mathrm{d}\alpha_2\,\alpha_2^{\nu_2-1}}{\Gamma(\nu_2)}\; G^{-\lambda} ,
\qquad
G = \alpha_1 + \alpha_2 + m_1^2\alpha_1^2 + m_2^2\alpha_2^2 + \big(m_1^2 + m_2^2 - s\big)\,\alpha_1\alpha_2 ,
$$
with $\lambda = D/2$. The first two terms of $G$ form the Symanzik polynomial $\mathcal{U}$, the rest $\mathcal{F}$. The exponent $-\lambda \log G$ has one critical point in the interior of the quadrant, the bubble $x_{12}$, and one on each edge, the tadpoles $x_1$ on $\alpha_2 = 0$ and $x_2$ on $\alpha_1 = 0$. Their critical values are
$$
V_1 = -\frac{1}{4m_1^2}, \qquad V_2 = -\frac{1}{4m_2^2}, \qquad V_{12} = \frac{s}{\Lambda},
$$
with the Källén function $\Lambda = \big(s - (m_1+m_2)^2\big)\big(s - (m_1-m_2)^2\big)$. The thimble $\mathcal{J}_{12}$ is two-dimensional, while $\mathcal{J}_1$ and $\mathcal{J}_2$ are one-dimensional and lie in the edges.

**One dimension.** The integral reduces to one dimension. Write $\alpha_1 = \rho x$ and $\alpha_2 = \rho(1 - x)$, with $\rho > 0$ and $0 \le x \le 1$, so that $G = \rho + \rho^2 F(x)$ with
$$
F(x) = s x^2 + \big(m_1^2 - m_2^2 - s\big)\,x + m_2^2 .
$$
The integral over $\rho$ is a beta function, and leaves the Feynman-parameter integral
$$
I_{\nu_1\nu_2} = \frac{\Gamma(\nu_1 + \nu_2 - \lambda)}{\Gamma(\nu_1)\,\Gamma(\nu_2)} \int_0^1 \mathrm{d}x\; x^{\nu_1-1}(1-x)^{\nu_2-1}\, F(x)^{\kappa}, \qquad \kappa = \lambda - \nu_1 - \nu_2 .
$$
The one-dimensional integral keeps the critical values. At its critical point $x^* = (s - m_1^2 + m_2^2)/(2s)$ and at its endpoints, $F$ takes the values $F(x^*) = -\Lambda/(4s)$, $F(0) = m_2^2$ and $F(1) = m_1^2$, that is, $F = -1/(4V)$ at $x_{12}$, $x_2$ and $x_1$. The singulants $\log V_k - \log V_j = \log F_j - \log F_k$ therefore coincide, and so do the Stokes phenomena. We checked the reduction numerically against the two-dimensional integral.

---

## The bubble around its threshold in the Borel plane

**Description:** The left panel shows the closed path in the complex $s$ plane, around the threshold $s = (m_1+m_2)^2$, where $\Lambda = 0$. The right panel shows the Borel plane, with the singularities $\log V_k + 2\pi\mathrm{i}n$ of the Borel transforms, one for every sheet $n$. The critical values of the tadpoles stay fixed, and the Laplace integral of each tadpole runs along its half-line, the horizontal line to the right of $\log V_j$. Since $V_{12}$ has a simple pole at the threshold, the column of singularities $\log V_{12} + 2\pi\mathrm{i}n$ (purple) moves down by $2\pi$, and every singularity ends where its neighbour began (open circles). The red edges join the singularity $\log V_{12} + 2\pi\mathrm{i}$ (bold) to the tadpoles, to which it is Stokes adjacent. An edge fires, and lights up in gold, when it turns horizontal with $\log V_{12} + 2\pi\mathrm{i}$ to its right: the singularity then crosses the half-line of the tadpole (points), first of $x_2$ and then of $x_1$, and the thimble of the tadpole jumps, $\mathcal{J}_j \to \mathcal{J}_j + q\,K_{j,12}\,\mathcal{J}_{12}$, with $q = e^{2\pi\mathrm{i}\epsilon}$. The thimble $\mathcal{J}_{12}$ itself returns as $-q^{-1}\mathcal{J}_{12}$, since the winding of $V_{12}$ multiplies it by $q^{-1}$ and the Gaussian prefactor $(\det Y_{12})^{-1/2}$ changes sign. The discontinuity across the threshold therefore localises onto $\mathcal{J}_{12}$, the cut bubble. The masses carry small opposite phases, $m_1^2 = e^{0.18\mathrm{i}}$ and $m_2^2 = 2.25\,e^{-0.18\mathrm{i}}$, which separate the two crossings, and the path is a circle of radius $0.6$ whose centre lies $0.4$ to the right of the threshold.

**Referenced in:** Figure 2

**Animation:** [BubbleThreshold.mp4](figures/BubbleThreshold.mp4)

![The Borel plane of the bubble along a closed path around its threshold](figures/BubbleThreshold.mp4){width=100%}

---

## The bubble around its threshold in terms of thimbles

**Description:** The same path, now for the thimbles of the one-dimensional integral $\int_0^1 F(x)^\kappa\,\mathrm{d}x$ in the complex $x$ plane, with the frames in step with the Borel-plane animation. To match the phase of $\lambda > 0$, we take $\kappa = \lambda - \nu_1 - \nu_2$ real and positive, as for $\nu_1 = \nu_2 = 1$ in $D = 6 - 2\epsilon$. The background shows $\log|F|$, red where the integrand $|F|^\kappa$ grows and blue where it decays. The thimbles keep the phase of $F$ fixed and lower $|F|$, so they end on the zeros of $F$ (crosses), the branch points of the integrand. Since $F(x) - F(x^*) = s\,(x - x^*)^2$, the thimble $\mathcal{J}_{12}$ (purple) is the straight segment between the two zeros, through the critical point $x^*$. The thimbles $\mathcal{J}_2$ (green) and $\mathcal{J}_1$ (blue) start at the endpoints $x = 0$ and $x = 1$, where $\alpha_1$ and $\alpha_2$ vanish, and solve $F(x) = F(0)\,t$ and $F(x) = F(1)\,t$ for $0 \le t \le 1$. Along the path, $\Lambda$ winds once around zero, so the zeros of $F$, a distance $\sqrt{\Lambda}/|s|$ apart, turn half a circle around $x^*$ and swap. A Stokes phenomenon occurs when an endpoint thimble runs into $x^*$, at $F(x^*)/F(0) \in (0, 1)$, which is the condition $V_{12}/V_2 > 1$ for the singularity $\log V_{12} + 2\pi\mathrm{i}n$ to cross the half-line of $x_2$. The thimble then lights up in gold, and after the event it ends on the other zero: it has acquired the segment $\mathcal{J}_{12}$. The thimble $\mathcal{J}_2$ jumps at $\theta = 0.488$ and $\mathcal{J}_1$ at $\theta = 0.508$, at the same moments as the edges in the Borel plane. The dashed line is the original contour $[0, 1]$.

**Animation:** [BubbleThimbles.mp4](figures/BubbleThimbles.mp4)

![The thimbles of the bubble along a closed path around its threshold](figures/BubbleThimbles.mp4){width=100%}

---

## The monodromy matrix

The ordered product of the Stokes jumps and the return factors gives the monodromy matrix $M_\Lambda$ of Eq. (8) of the paper. Along the path, the thimbles undergo two Stokes jumps, both downward crossings ($\mu = -1$) of the singularity on the sheet $n = 1$, so by Eq. (3)
$$
\mathcal{J}_2 \to \mathcal{J}_2 + q\,K_{2,12}\,\mathcal{J}_{12} \quad (\theta = 0.488),
$$
$$
\mathcal{J}_1 \to \mathcal{J}_1 + q\,K_{1,12}\,\mathcal{J}_{12} \quad (\theta = 0.508).
$$
No sector lies strictly between a tadpole and the bubble, so no third singularity can cross the segment between them, and the path shows no higher-order Stokes phenomenon: the Stokes constants $K_{1,12}$ and $K_{2,12}$, both of magnitude one, stay fixed. After the jumps, $\mathcal{J}_{12}$ continues to the end of the path, where it returns as $-q^{-1}\mathcal{J}_{12}$, while $\mathcal{J}_1$ and $\mathcal{J}_2$ return to themselves, as $V_1$ and $V_2$ do not depend on $s$. The acquired $q\,\mathcal{J}_{12}$ thus ends as $q\,(-q^{-1})\,\mathcal{J}_{12} = -\mathcal{J}_{12}$, and on the basis $(\mathcal{J}_1, \mathcal{J}_2, \mathcal{J}_{12})$, with the columns the images of the thimbles,
$$
M_\Lambda = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ -K_{1,12} & -K_{2,12} & -q^{-1} \end{pmatrix},
$$
$$
M_\Lambda - 1 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -K_{1,12} & -K_{2,12} & -(1 + q^{-1}) \end{pmatrix}.
$$
The image of $M_\Lambda - 1$ is spanned by $\mathcal{J}_{12}$, so for the original contour $\mathbb{R}_+^2 = \sum_j \kappa_j \mathcal{J}_j$,
$$
\mathrm{Disc}_\Lambda I_{\nu_1\nu_2} = -\Big(K_{1,12}\,\kappa_1 + K_{2,12}\,\kappa_2 + \big(1 + q^{-1}\big)\,\kappa_{12}\Big) \int_{\mathcal{J}_{12}} \mathrm{d}I_{\nu_1\nu_2} :
$$
the discontinuity localises onto the bubble thimble, the cut bubble. The return factor follows independently from the one-dimensional form, where $\int_{\mathcal{J}_{12}} F^\kappa\,\mathrm{d}x$ is proportional to $\Lambda^{\kappa + 1/2}$ and gains $e^{2\pi\mathrm{i}(\kappa + 1/2)} = -e^{2\pi\mathrm{i}\lambda} = -q^{-1}$ around $\Lambda = 0$. Since $\Lambda$ is a square-root letter, the paper uses the doubled path, along which
$$
M_\Lambda^2 - 1 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -(1 - q^{-1})\,K_{1,12} & -(1 - q^{-1})\,K_{2,12} & q^{-2} - 1 \end{pmatrix}
$$
$$
= -2\pi\mathrm{i}\,\epsilon \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ K_{1,12} & K_{2,12} & 2 \end{pmatrix} + O(\epsilon^2).
$$

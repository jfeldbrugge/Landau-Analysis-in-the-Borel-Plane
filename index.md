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

This page accompanies the paper *Landau Analysis in the Borel Plane* [arXiv link to follow]. Its animation follows the simplest Feynman integral with a Stokes phenomenon, the one-loop bubble, along a closed path around its threshold, in the Borel plane and in terms of the Lefschetz thimbles at once, as in Figure 2 of the paper. The page ends with the monodromy matrix of this path and the monodromy matrices of all singular surfaces of the bubble.

---

## The bubble integral

The one-loop bubble, with external momentum $p$ and internal masses $m_1$ and $m_2$,

![The one-loop bubble](figures/Bubble.svg){width=40%}

is the family of integrals
$$
I_{\nu_1\nu_2} = \int \frac{\mathrm{d}^D k}{\mathrm{i}\pi^{D/2}}\, \frac{1}{\big(-k^2 + m_1^2\big)^{\nu_1}\big(-(k+p)^2 + m_2^2\big)^{\nu_2}} ,
$$
with $D = 4 - 2\epsilon$ and the mostly-minus metric, so that a propagator goes on shell at $k^2 = m^2$. The invariant $s = p^2$ measures the squared centre-of-mass energy, positive for a timelike $p$, and enters the Lee–Pomeransky polynomial $G$ below only through the coefficient of $\alpha_1\alpha_2$. In the Lee–Pomeransky representation, Eq. (1) of the paper, it becomes a two-dimensional integral over the Feynman parameters $\alpha_1$ and $\alpha_2$ of the two propagators,
$$
I_{\nu_1\nu_2} = \frac{\Gamma(\lambda)}{\Gamma\big(2\lambda - \nu_1 - \nu_2\big)} \int_0^\infty\!\!\int_0^\infty \frac{\mathrm{d}\alpha_1\,\alpha_1^{\nu_1-1}}{\Gamma(\nu_1)}\,\frac{\mathrm{d}\alpha_2\,\alpha_2^{\nu_2-1}}{\Gamma(\nu_2)}\; G^{-\lambda} ,
$$
$$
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

## The bubble around its threshold

**Description:** The animation follows the bubble along a closed path around its threshold, in three panels on one clock. The upper left panel shows the path in the complex $s$ plane, a circle of radius $0.6$ whose centre lies $0.4$ to the right of the threshold $s = (m_1+m_2)^2$, where $\Lambda = 0$. The masses carry small opposite phases, $m_1^2 = e^{0.18\mathrm{i}}$ and $m_2^2 = 2.25\,e^{-0.18\mathrm{i}}$, which separate the two Stokes phenomena.

*The Borel plane* (right). The panel shows the singularities $\log V_k + 2\pi\mathrm{i}n$ of the Borel transforms, one for every sheet $n$. The critical values of the tadpoles stay fixed, and the Laplace integral of each tadpole runs along its half-line, the horizontal line to the right of $\log V_j$. Since $V_{12}$ has a simple pole at the threshold, the column of singularities $\log V_{12} + 2\pi\mathrm{i}n$ (purple) moves down by $2\pi$, and every singularity ends where its neighbour began (open circles). The red edges join the singularity $\log V_{12} + 2\pi\mathrm{i}$ (bold) to the tadpoles, to which it is Stokes adjacent. An edge fires, and lights up in gold, when it turns horizontal with $\log V_{12} + 2\pi\mathrm{i}$ to its right: the singularity then crosses the half-line of the tadpole (points), first of $x_2$ at $\theta = 0.488$ and then of $x_1$ at $\theta = 0.508$.

*The thimbles* (lower left). The panel shows the thimbles of the one-dimensional integral $\int_0^1 F(x)^\kappa\,\mathrm{d}x$ in the complex $x$ plane. To match the phase of $\lambda > 0$, we take $\kappa = \lambda - \nu_1 - \nu_2$ real and positive, as for $\nu_1 = \nu_2 = 1$ in $D = 6 - 2\epsilon$. The background shows $\log|F|$, red where the integrand $|F|^\kappa$ grows and blue where it decays. The thimbles keep the phase of $F$ fixed and lower $|F|$, so they end on the zeros of $F$ (crosses), the branch points of the integrand. Since $F(x) - F(x^*) = s\,(x - x^*)^2$, the thimble $\mathcal{J}_{12}$ (purple) is the straight segment between the two zeros, through the critical point $x^*$. The thimbles $\mathcal{J}_2$ (green) and $\mathcal{J}_1$ (blue) start at the endpoints $x = 0$ and $x = 1$, where $\alpha_1$ and $\alpha_2$ vanish, and solve $F(x) = F(0)\,t$ and $F(x) = F(1)\,t$ for $0 \le t \le 1$. The dashed line is the original contour $[0, 1]$.

*The Stokes jumps.* An endpoint thimble runs into $x^*$ when $F(x^*)/F(0) \in (0, 1)$, which is the condition $V_{12}/V_2 > 1$ for the singularity $\log V_{12} + 2\pi\mathrm{i}n$ to cross the half-line of $x_2$. The two pictures therefore light up together: the edge in the Borel plane and the thimble in the $x$ plane fire in the same frame, and the thimble jumps, $\mathcal{J}_j \to \mathcal{J}_j + q\,K_{j,12}\,\mathcal{J}_{12}$, with $q = e^{2\pi\mathrm{i}\epsilon}$. After the event, the thimble ends on the other zero: it has acquired the segment $\mathcal{J}_{12}$. Along the path, $\Lambda$ winds once around zero, so the zeros of $F$, a distance $\sqrt{\Lambda}/|s|$ apart, turn half a circle around $x^*$ and swap (grey trails). The thimble $\mathcal{J}_{12}$ thus returns with the opposite orientation, which is the sign of its return factor $-q^{-1}$. In the two-dimensional integral, the same sign comes from the Gaussian prefactor $(\det Y_{12})^{-1/2}$, and the factor $q^{-1}$ from the winding of $V_{12}$. The discontinuity across the threshold therefore localises onto $\mathcal{J}_{12}$, the cut bubble.

**Referenced in:** Figure 2

**Animation:** [BubbleThreshold.mp4](figures/BubbleThreshold.mp4)

![The bubble along a closed path around its threshold: the thimbles and the Borel plane](figures/BubbleThreshold.mp4){width=100%}

---

## The monodromy matrix

The ordered product of the Stokes jumps and the return factors gives the monodromy matrix $M_\Lambda$ of Eq. (9) of the paper. Along the path, the thimbles undergo two Stokes jumps, both downward crossings ($\mu = -1$) of the singularity on the sheet $n = 1$, so by Eq. (3)
$$
\mathcal{J}_2 \to \mathcal{J}_2 + q\,K_{2,12}\,\mathcal{J}_{12} \quad (\theta = 0.488),
$$
$$
\mathcal{J}_1 \to \mathcal{J}_1 + q\,K_{1,12}\,\mathcal{J}_{12} \quad (\theta = 0.508).
$$
No sector lies strictly between a tadpole and the bubble, so no third singularity can cross the segment between them, and the path shows no higher-order Stokes phenomenon: the Stokes constants stay fixed along the path. On the sheet $n = 1$, with the conventions of Eq. (8) of the paper,
$$
K^{(1)}_{1,12} = +1, \qquad K^{(1)}_{2,12} = -1 .
$$
We obtain both from the late terms of the tadpole series, which Eq. (8) relates to the bubble series with $\beta_{j,12} = 1/2$ in the one-dimensional form: the ratio of the two sides equals the integer to $10^{-14}$ at order 60, before and after the crossings. The exact jump of the endpoint thimble at each crossing returns the same integers to working precision.

The integral itself does not jump. When a thimble $\mathcal{J}_j$ jumps to $\mathcal{J}_j + q\,K_{j,12}\,\mathcal{J}_{12}$, the continued contour of the old thimble equals $\mathcal{J}_j - q\,K_{j,12}\,\mathcal{J}_{12}$ in terms of the new ones, as the update of the intersection numbers in Eq. (3) states. After the jumps, $\mathcal{J}_{12}$ continues to the end of the path, where it returns as $-q^{-1}\mathcal{J}_{12}$, while $\mathcal{J}_1$ and $\mathcal{J}_2$ return to themselves, as $V_1$ and $V_2$ do not depend on $s$. The acquired $-q\,K_{j,12}\,\mathcal{J}_{12}$ thus ends as $K_{j,12}\,\mathcal{J}_{12}$, and on the basis $(\mathcal{J}_1, \mathcal{J}_2, \mathcal{J}_{12})$, with the columns the images of the thimbles,
$$
M_\Lambda = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ K_{1,12} & K_{2,12} & -q^{-1} \end{pmatrix}
= \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & -1 & -q^{-1} \end{pmatrix},
$$
$$
M_\Lambda - I = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ K_{1,12} & K_{2,12} & -(1 + q^{-1}) \end{pmatrix},
$$
with $I$ the identity matrix. The image of $M_\Lambda - I$ is spanned by $\mathcal{J}_{12}$, so for the original contour $\mathbb{R}_+^2 = \sum_j \kappa_j \mathcal{J}_j$,
$$
\mathrm{Disc}_\Lambda I_{\nu_1\nu_2} = \Big(K_{1,12}\,\kappa_1 + K_{2,12}\,\kappa_2 - \big(1 + q^{-1}\big)\,\kappa_{12}\Big) \int_{\mathcal{J}_{12}} \mathrm{d}I_{\nu_1\nu_2} :
$$
the discontinuity localises onto the bubble thimble, the cut bubble. The return factor follows independently from the one-dimensional form, where $\int_{\mathcal{J}_{12}} F^\kappa\,\mathrm{d}x$ is proportional to $\Lambda^{\kappa + 1/2}$ and gains $e^{2\pi\mathrm{i}(\kappa + 1/2)} = -e^{2\pi\mathrm{i}\lambda} = -q^{-1}$ around $\Lambda = 0$. Since $\Lambda$ is a square-root letter, the paper uses the doubled path, along which
$$
M_\Lambda^2 - I = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ (1 - q^{-1})\,K_{1,12} & (1 - q^{-1})\,K_{2,12} & q^{-2} - 1 \end{pmatrix}
$$
$$
= 2\pi\mathrm{i}\,\epsilon \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ K_{1,12} & K_{2,12} & -2 \end{pmatrix} + O(\epsilon^2).
$$

## The Stokes constants

Collect the Stokes constants in one matrix $K^{(n)}$ for every sheet $n$, with $K^{(n)}_{jk}$ in row $j$ and column $k$, and the critical points in the order $(x_1, x_2, x_{12})$. The one-dimensional form gives every Borel transform in closed form. Along the endpoint thimble of $x_j$, write $F = F_j\,e^{-w}$, so that $w = u - \log V_j$ measures the distance from $\log V_j$ in the Borel plane. The Borel transform of the tadpole series is the Jacobian of the thimble,
$$
\mathcal{B}_j(w) = \frac{\mathrm{d}x}{\mathrm{d}w} = -\frac{F_j\,e^{-w}}{\sqrt{D(w)}}, \qquad D(w) = b^2 - 4ac + 4a\,F_j\,e^{-w},
$$
with $a = s$, $b = m_1^2 - m_2^2 - s$ and $c = m_2^2$. It is singular only where $D$ vanishes, which happens exactly at the singularities $\log V_{12} + 2\pi\mathrm{i}n$ of the bubble, on every sheet. A tadpole therefore sees the bubble and nothing else: it does not see the other tadpole, nor its own critical value on another sheet. The bubble, in turn, sees neither tadpole, as the hierarchical principle requires, since $K^{(n)}_{jk}$ vanishes unless the sector of $x_j$ lies in that of $x_k$. At the start of the path, apart from the bottom right entry discussed below,
$$
K^{(n)} = \begin{pmatrix} 0 & 0 & (-1)^{n+1} \\ 0 & 0 & (-1)^{n} \\ 0 & 0 & 0 \end{pmatrix}.
$$
To find the tadpole entries, match $\mathcal{B}_j$ near each singularity with Eq. (8), with $\beta_{j,12} = 1/2$ in the one-dimensional form, which gives $\mathcal{B}_j(w) \simeq \tfrac12 K^{(n)}_{j,12}\,h\,\big(F^{(n)}_{j,12} - w\big)^{-1/2}$, where $h = (F_{12}/s)^{1/2}$ fixes the orientation of $\mathcal{J}_{12}$. The result agrees with the integers to $10^{-4}$ for $-2 \le n \le 3$, and with the late-term fits for $n = 0, 1$ to $10^{-14}$. Since no higher-order Stokes phenomenon occurs, the same matrix holds all along the path around the threshold. The alternating signs record the principal branch of $\big(F^{(n)}_{j,12}\big)^{1/2}$ in Eq. (8), and reversing the orientation of $\mathcal{J}_{12}$ reverses the whole third column. Along a longer path, the sheet labels and the orientation of $\mathcal{J}_{12}$ move with the continuation, which is why the constants of the next section carry the values they take at their own crossings.

The bottom right entry needs a separate word. The bubble series also has singularities at $\log V_{12} + 2\pi\mathrm{i}m$, $m \neq 0$, from the factor $\Gamma(\kappa + 1)/\Gamma(\kappa + 3/2)$ in $\int_{\mathcal{J}_{12}} F^\kappa\,\mathrm{d}x$, and a late-term fit with $\beta = 0$ gives a strength close to $\mp 2$ for $m = \pm 1$. These singularities stay a purely imaginary distance $2\pi\mathrm{i}m$ from $\log V_{12}$, so they never cross its half-line, cause no Stokes jump, and do not enter any monodromy matrix.

## All singular surfaces of the bubble

The same analysis applies to every singular surface of the bubble. Its letters are the two masses, $m_1^2$ and $m_2^2$, the invariant $s$, and $\Lambda$, whose zero set in the $s$ plane consists of the threshold and the pseudo-threshold $s = (m_1 - m_2)^2$. For each surface $X$, we track the thimbles along a closed path $\gamma_X$ with the start of the animation, $s_0 = (m_1+m_2)^2 + 1$, at the masses above. The path runs straight to the surface, through the waypoint $s = 3.5 + 1.5\mathrm{i}$ for the surfaces at small $s$, encircles it once counterclockwise on a small circle, and returns the same way. At every crossing of a half-line by a singularity $\log V_{12} + 2\pi\mathrm{i}n$, the continued contour of the old thimble becomes $\mathcal{J}_j + \mu\,q^n K^{(n)}_{j,12}\,\mathcal{J}_{12}$, by the update of the intersection numbers in Eq. (3), and we compute each Stokes constant from the exact jump of the endpoint thimble. At the end of the path, each thimble returns with the factor $q^{w_j}$, times the sign of the orientation of $\mathcal{J}_{12}$.

The masses enter only the tadpoles. Around $m_j^2 = 0$, the critical value $V_j = -1/(4m_j^2)$ winds once clockwise, no singularity crosses a half-line, and the bubble returns to itself:
$$
M_{m_1^2} = \begin{pmatrix} q^{-1} & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad
M_{m_2^2} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & q^{-1} & 0 \\ 0 & 0 & 1 \end{pmatrix}.
$$
The discontinuity $\mathrm{Disc}_{m_j^2} I_{\nu_1\nu_2} = (q^{-1} - 1)\,\kappa_j \int_{\mathcal{J}_j} \mathrm{d}I_{\nu_1\nu_2}$ thus localises onto the tadpole.

The threshold gives the matrix derived above. Its two Stokes jumps both run downward on the sheet $n = 1$, first of $\mathcal{J}_2$ and then of $\mathcal{J}_1$, and each contributes $-q\,K^{(1)}_{j,12}$ to the bottom row before the return factor $-q^{-1}$:
$$
M_\Lambda = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ K^{(1)}_{1,12} & K^{(1)}_{2,12} & -q^{-1} \end{pmatrix}
= \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & -1 & -q^{-1} \end{pmatrix},
$$
with $K^{(1)}_{1,12} = +1$ and $K^{(1)}_{2,12} = -1$.

Around the pseudo-threshold, $V_{12}$ again has a simple pole and winds once clockwise, and $\mathcal{J}_{12}$ again returns as $-q^{-1}\mathcal{J}_{12}$. The longer path crosses four half-lines. In order, $\mathcal{J}_2$ jumps downward on the sheet $n = 1$ and then downward on the sheet $n = 2$, $\mathcal{J}_1$ jumps downward on the sheet $n = 2$, and $\mathcal{J}_2$ jumps upward on the sheet $n = 2$. The bottom row thus collects $-q\,K^{(1)}_{2,12} - q^2 K^{(2)}_{2,12} + q^2 K^{(2)}_{2,12}$ for $\mathcal{J}_2$ and $-q^2 K^{(2)}_{1,12}$ for $\mathcal{J}_1$. No higher-order Stokes phenomenon separates the two crossings on the sheet $n = 2$, so their constants agree and cancel, and
$$
M_{\Lambda}^{\mathrm{pseudo}} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ q\,K^{(2)}_{1,12} & K^{(1)}_{2,12} & -q^{-1} \end{pmatrix}
= \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ q & -1 & -q^{-1} \end{pmatrix},
$$
with $K^{(1)}_{2,12} = -1$ and $K^{(2)}_{1,12} = K^{(2)}_{2,12} = +1$.

Around $s = 0$, $V_{12} = s/\Lambda$ vanishes, so $\log V_{12}$ runs off to the left and winds once counterclockwise, while the tadpoles stay fixed. The path crosses the half-line of $x_2$ twice, downward on the sheet $n = 1$ and upward on the sheet $n = 0$, which contributes $-q\,K^{(1)}_{2,12} + K^{(0)}_{2,12}$, and $\mathcal{J}_{12}$ returns as $q\,\mathcal{J}_{12}$:
$$
M_s = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & q\big(K^{(0)}_{2,12} - q\,K^{(1)}_{2,12}\big) & q \end{pmatrix}
= \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & q(q - 1) & q \end{pmatrix},
$$
with $K^{(0)}_{2,12} = K^{(1)}_{2,12} = -1$. Hence
$$
\mathrm{Disc}_s I_{\nu_1\nu_2} = (q - 1)\big(q\,\kappa_2 + \kappa_{12}\big) \int_{\mathcal{J}_{12}} \mathrm{d}I_{\nu_1\nu_2} .
$$
The two jumps lie on different sheets, so they do not cancel. The discontinuity in $s$ localises onto the bubble and carries no tadpole of its own.

For every surface, $M_X - I$ has rank one, with image $\mathcal{J}_j$ for the masses and $\mathcal{J}_{12}$ for $s$ and $\Lambda$. As a control, loops around $s = \pm(m_1^2 - m_2^2)$, where $V_{12}$ equals a tadpole value but the integral stays regular, cross the half-lines four times with cancelling jumps and give $M = I$. The matrices for the pseudo-threshold and for $s = 0$ depend on the route from the base point, but only up to conjugation.

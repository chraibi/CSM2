# CollisionFreeSpeedModelV2 (Rotational Steering)

## Overview

This document describes the current simplified rotational steering variant of
`CollisionFreeSpeedModelV2`.

The model separates:

- **Direction update** (rotation of a reference desired direction).
- **Speed update** (spacing-based, with explicit buffer semantics).

The design goal is to answer two calibration questions with very few controls:

1. How many neighbors affect me?
2. How strongly do I overtake vs. stick to the goal?

## Direction Update

Let:

- $p$ be the current agent position.
- $p_j$ be neighbor position.
- $r_j = p_j - p$.
- $e_{des}$ be normalized desired direction.
- $r_{wall}$ be the boundary repulsion vector.
- $e_{ref} = normalize(e_{des} + r_{wall})$ (fallback to current orientation if zero).

Only forward neighbors contribute:

$$
x_j = e_{\mathrm{ref}} \cdot r_j,\quad x_j > 0
$$

For each forward neighbor:

$$
s_j = \mathrm{cross}(e_{\mathrm{ref}}, r_j),\quad y_j = |s_j|
$$

$$
w_j = \exp(-x_j / r_x)\,\exp(-(y_j / r_y)^2)
$$

$$
a_j = -\,w_j\,\frac{s_j}{|s_j| + \varepsilon_s}
$$

The model uses only the **most relevant** forward neighbor:

$$
j^* = \arg\max_{x_j>0} w_j
$$

$$
\theta = \theta_{\max}\,\tanh(a_{j^*})
$$

$$
e_{\mathrm{move}} = R(\theta)\,e_{\mathrm{ref}}
$$

The negative sign in $a_j$ means the agent turns **away from occupied side**.

## Speed Update

Spacing is computed along `e_move`.

Neighbor is considered in corridor when:

$$
|e_{\mathrm{move}}\cdot r_j| \le l,\quad l=r_i+r_j
$$

Geometric spacing:

$$
s = \|r_j\| - l
$$

Speed:

$$
v = \min\left(\max\left(\frac{s - b_f}{T}, 0\right), v_0\right)
$$

So speed is zero at:

$$
s = b_f
$$

![](https://iffmd.fz-juelich.de/uploads/upload_3cd2ebcb6e495565a0f47374de14caca.png)


![](https://iffmd.fz-juelich.de/uploads/upload_91ee5aba1b1acb2082785d13134b0ab7.png)

![](https://iffmd.fz-juelich.de/uploads/upload_1679be2a53457820feb2c960a1b73395.png)

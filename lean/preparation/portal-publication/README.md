# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    A deeper chord trim of Wetzel’s sector for Moser’s worm problem

## Original statement

    Does there exist a parameter satisfying $0<t<\pi/12$ for which the one-sided chord trim $H_t$ covers every unit arc?

## Source or original work

    Chatchawan Panraksa and Wacharin Wichiramala, A One-Sided Chord Trim of Wetzel’s Sector Covers Unit Arcs, arXiv:2611.16204v1 (2026). Section 6.2, Open Problem 6.7, final question, p. 20.

## Definitions and assumptions

    Work in the Euclidean plane $\mathbb{R}^2$. A unit arc is the image of a continuous map $\gamma\colon[0,1]\to\mathbb{R}^2$ of total length exactly $1$. A set covers every unit arc if each arc can be moved into the set by its own Euclidean isometry. Translations, rotations and reflections are allowed.
    
    Write $p_\theta=(\cos\theta,\sin\theta)$ and $\Pi=\{r p_\theta:0\le r\le 1,\ 0\le\theta\le\pi/6\}$. With angles in radians, the one-sided chord trim is
    $$H_t=\Pi\cap\{x:\langle x,p_{(t+\pi/6)/2}\rangle\le\cos((\pi/6-t)/2)\},\qquad 0<t<\pi/6.$$

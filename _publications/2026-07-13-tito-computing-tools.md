---
title: "Computing Tools for Translation-Invariant Total Orders"
collection: publications
category: manuscripts
permalink: /publication/2026-07-13-tito-computing-tools
excerpt: 'We developed SageMath algorithms to compare translation-invariant total orders and compute their joins.'
date: 2026-07-13
venue: 'arXiv preprint'
authors: [Yifan Jing, Emma Yicheng Lou, Shaotian Sun, Yuxuan Wu]
paperurl: &paper 'https://arxiv.org/abs/2607.11709'
thumbnail: /images/research/tito-join-compact.webp
thumbnail_alt: "Teal and coral ribbons trace a cycle in a TITO join. Each turn adds six."
resources:
  Paper: *paper
  Code: https://github.com/Ivann1242/TITO_Explore_package/tree/v0.1.2
  Worked example: /portfolio/2025-tito/#worked-join
resource_label: 'arXiv:2607.11709'
citation: 'Yifan Jing, Emma Yicheng Lou, Shaotian Sun, Yuxuan Wu. (2026). &quot;Computing Tools for Translation-Invariant Total Orders.&quot; <i>arXiv preprint</i> arXiv:2607.11709.'
---

We introduce **TITO_Explore**, a software package for representing and computing with Translation-Invariant Total Orders (TITOs). We define a canonical window notation for TITOs and design and implement algorithms for several computational tasks: normalizing the window notation into canonical form, computing the inversion set, comparing the weak order between two TITOs, and computing the join of two TITOs. The weak order comparison algorithm partitions inversion sets into disjoint subsets, reducing the comparison to evaluations of paired subsets; the join algorithm represents inversions with an edge-weighted directed graph and reformulates the join as a weighted path problem.

**Links:** [arXiv:2607.11709](https://arxiv.org/abs/2607.11709) · [TITO_Explore v0.1.2](https://github.com/Ivann1242/TITO_Explore_package/tree/v0.1.2) · [Worked join example]({{ '/portfolio/2025-tito/' | relative_url }}#worked-join) · [LoGM Project Page](https://lsa.umich.edu/math/undergraduates/research-and-career-opportunities/research/LoGM/projects.html)

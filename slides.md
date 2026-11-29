---
# try also 'default' to start simple
theme: default
# some information about your slides (markdown enabled)
title: SMT-Based Proof Search
class: text-center
drawings:
  persist: false
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
---

# SMT-Based Proof Search

---

# Motivation

- Q1: How is this different from SMT-based tactics such as `grind` that already incorporate SMT into a broader ecosystem for formal proof?
  - We decide existence of a _simple deduction_ of the sentence Q that we wish to prove, instead of directly deciding Q
  - Directly deciding Q gives (as a byproduct) a proof of Q
  - Deciding existence of a _simple deduction_ gives (as a byproduct) a model (the simple deduction), which serves as the proof of the model's existence
- Q2: If deciding Q gives a proof of Q as a byproduct, why reformulate as deciding existence of such a proof?
  - We can define a _simple deduction_ with constraints so that not all deductions qualify as a simple deduction.

---

- Q3: And why would we do that?
  - Constraints can make the undecidable decidable (e.g. size bounds)
    - &rarr; sweeping implications wrt ability to add features while retaining completeness
  - Constraints can force the resulting proof to have properties that make it particularly human-readable
    - &rarr; sweeping implications wrt opening a dialogue with the HCI community
- Q4: ["White-Box Best-First Proof Search" (aesop)](https://dl.acm.org/doi/10.1145/3573105.3575671) already exists. How is this different?
  - Similar desiderata, radically different design.
  - `aesop` can attempt much more extensive imperative rewriting...
  - but it doesn't combine both forward-and-backward reasoning (e.g., propagating constraints across conclusion and premises to find a "more complicated" step in the middle). It just tries tactics with backtracking.
    - it isn't yet clear, however, if SAT-based search does this effectively either...

---

# Related work: SMT- or SAT- based proof search

---

# Example 1

---

# Example 2

---

# Performance summary

<!-- show the current histogram. key takeaway: this needs to be an order of magnitude faster. -->

---

# Future work

- I have not yet ruled out the other directions that I outlined in the 3-page proposal I shared earlier
  - especially partial concretization

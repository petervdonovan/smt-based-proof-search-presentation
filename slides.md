---
theme: default
title: SMT-Based Proof Search
favicon: /favicon.png
class: text-center
drawings:
  persist: false
comark: true
---

# SMT-Based Proof Search

[Peter Donovan](https://petervdonovan.github.io/), Nov. 2026

---

##  Q0: What is this? What are we even talking about?

- Let $P_\phi$ denote the set of proofs of the formula $\phi$ of size at most $N$ that mention formulas of size at most $F$
- $P_\phi$ can be represented with a constant number $K$ of boolean variables
  - i.e., exists some embedding $f: P \hookrightarrow \{0, 1\}^K$
  - i.e., exists some encoding of arbitrary elements of $P$ in a machine with $K$ bits of memory
- Exists predicate $Q_\phi: \{0, 1\}^K \to \{0, 1\}$ s.t. $\forall x \in \{0, 1\}^K, Q(x) = 1 \iff \exists p \in P_\phi, f(p) = x$
  - i.e., exists some combinational circuit that takes $K$ bits of memory as input and outputs 1 iff those bits represent a proof of $\phi$
- Makes sense to ask: is there an assignment to $x$ s.t. $Q_\phi(x) = 1$?
  - i.e., is the image of $f$ nonempty? equivalently, is $P_\phi$ nonempty?
  - i.e., is there a bit pattern corresponding to the in-memory representation of a valid proof?
- SAT solvers (e.g. Z3) can answer such a question
  - If yes: the SAT solver provides a model that includes the satisfying $x^* \in \{0, 1\}^K$
    - then, straightforwardly computing the preimage of $x^*$ under $f$ gives the proof we desired
  - If no: exists no proof within the bounds $N$, $F$, so this is large jump/inappropriate granularity

---

## Q1: How is this different from SMT-based tactics such as `grind`?
- We decide existence of a _simple deduction_ of the sentence Q that we wish to prove, instead of directly deciding Q
- Directly deciding Q gives (as a byproduct) a proof of Q
- Deciding existence of a _simple deduction_ gives (as a byproduct) a model (the simple deduction)

---

## Q2: If deciding Q gives a proof of Q as a byproduct, why reformulate as deciding existence of such a proof?
- We can define a _simple deduction_ with constraints so that not all deductions qualify as a simple deduction.

## Q3: And why would we do that?
- Constraints can make the undecidable decidable (e.g. size bounds)
  - &rarr; sweeping implications wrt ability to **add features while retaining completeness**
- Constraints can force the resulting proof to have properties that make it particularly human-readable
  - &rarr; sweeping implications wrt **opening a dialogue with the HCI community**

**These two benefits are the key motivation** which we will return to later.

---

## Q4: ["White-Box Best-First Proof Search" (`aesop`)](https://dl.acm.org/doi/10.1145/3573105.3575671) already exists. How is this different?
- Similar desiderata, radically different design.
- `aesop` can attempt much more extensive imperative rewriting...
  - (a mixed blessing: this compromises interpretability)
- ...but the decision points are not necessarily the same as a CDCL solver would choose in a well-designed SAT encoding,
- and nothing in it is analogous to clause learning, and it cannot unit-propagate constraints forward and backward through the proof.

---

## Q5: But don't other tools already encode bounded proof search as a SAT or SMT problem?

- **Theorem Proving as Constraint Solving with Coherent Logic** (Janičić and Narboux, 2022). [Paper](https://doi.org/10.1007/s10817-022-09629-z). [Research Institute](https://research.matf.bg.ac.rs/handle/123456789/528)
    <!-- - Encodes the existence of a bounded-length proof in coherent logic as a SAT or SMT problem. Supports finding shortest proofs and generating human-readable mathematical arguments. -->
    - Follow-up: **Theorem Proving as Constraint Solving for Coherent Logic with Function Symbols** (Janičić, 2025)
    - Uses natural numbers in encoding
    - Coherent logic is more limited than standard FOL
<!-- - **Theorem Proving as Constraint Solving for Coherent Logic with Function Symbols** (Janičić, 2025). Extends the preceding approach to coherent logic with function symbols. Implemented in the theorem prover Larus. [Paper](https://doi.org/10.1007/s10817-025-09742-9). [Research Institute](https://research.matf.bg.ac.rs/handle/123456789/2976) -->
- **Encoding First Order Proofs in SAT** (Deshane et al., 2007). [Paper](https://doi.org/10.1007/978-3-540-73595-3_35). [Academia](https://www.academia.edu/1851080/Encoding_first_order_proofs_in_sat)
    <!-- - Encodes the existence of a rigid first-order connection tableau, together with its unification constraints, as a SAT problem. General first-order theorem proving can be approached by incrementally increasing the number of clause instances.  -->
    - Follow-up: **Encoding First Order Proofs in SAT** (Deshane et al., 2007)
    - Uses connection tableau, which differ significantly in structure from natural deduction

**I still suspect the design space is large enough to easily find new variations on the general idea.**
- ...despite my realization that it's hard to benefit from novel QF\_DT solving
<!-- - **Encoding First Order Proofs in SMT** (Deshane et al., 2008). Extends the preceding approach to SMT, representing first-order terms using recursive datatypes, unification constraints using equalities between terms, and tableau finiteness constraints using linear real arithmetic. [Paper](https://doi.org/10.1016/j.entcs.2008.04.081). [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S157106610800296X) -->

---

## Related work (cont.)

**The following are focused on program synthesis, not proof synthesis:**

- **Refutation-Based Synthesis in SMT** (Reynolds et al., 2019). Uses SMT to synthesize programs, representing syntactic restrictions on candidate programs using algebraic datatypes and imposing constraints on their semantics through evaluation function axioms. Relevant as a precedent for using algebraic datatype decision procedures to search over syntactically structured objects. [Paper](https://doi.org/10.1007/s10703-017-0270-2). [Theory at Stanford](https://theory.stanford.edu/~barrett/pubs/RKT%2B19-abstract.html)

---

## Related work (cont.)

**The following are relevant, but focus on resolution proofs and on propositional logic, not FOL:**

- *Computing Shortest Resolution Proofs* (Mencía and Marques-Silva, 2019). Encodes the search for a minimum-length propositional resolution proof as SAT. [Paper](https://doi.org/10.1007/978-3-030-30244-3_45)
- *Finding the Hardest Formulas for Resolution* (Peitl and Szeider, 2021). Uses a bounded SAT encoding to find which formulas require the longest shortest resolution proofs at a given clause count. [Author abstract](https://www.ijcai.org/proceedings/2021/657)
- *How to Discover Short, Shorter, and the Shortest Proofs of Unsatisfiability: A Branch-and-Bound Approach for Resolution Proof Length Minimization* (Sidorov et al., 2026). Uses branch-and-bound over layers of derived clauses to find shortest resolution proofs. [Paper](https://doi.org/10.1613/jair.1.22128)

---

## Ability to add features while retaining completeness?

- "Bound everything, then reduce to SAT" is not a tricky design -- just tedious to implement
  - straightforward (compared to program synth) because proof correctness is defined in terms of local/structural properties
  - many variations will work -- there is no "key idea" to break
  - hardware analogy: like adding muxes (ITEs) to support different instructions (proof rules)
- "just reason about first-order logic" gives a single unified reasoning system for decidably axiomatizable theories
  - simply add a rule with no premises whose conclusion is an axiom for the theory (e.g., rfl for equality), and let natural deduction do the rest
  - ... much unlike eager theory combination (citation needed)
  - ... and maybe even CDCL(T) lazy combination, which can have unpredictable performance effects in practice (citation needed)

---

## Opening a dialogue with HCI community?

- "Proofs that apply a substitution in 0 places are confusing" &rarr; add a constraint to prohibit such proofs
- "This proof rule corresponds to a conceptually difficult step" &rarr; add a constraint on the length of any proof that uses the rule
- "People don't understand why this fails to prove"
  - &rarr; update the search bound that is smaller than people expect
  - &rarr; add a rule that can prove more in one step so that the proof is within the search bounds
- "This proof rule isn't how people would actually think about it" &rarr; ruleset and corresponding constraints are modular, so just replace the rule (and corresponding SAT circuitry) with something else

---

## It is hard to benefit from QF\_DT (or even EUF) as opposed to SAT

- The nontrivial reasoning we get from QF\_DT is **structural equality** (both directions) and **well-foundedness**
- From EUF, we get **structural equality** (one direction of the implication)

However:
- We don't just care about structural equality -- we want **structural equality modulo substitution**
  - (and modulo commutativity, associativity, etc.)
- We get well-foundedness for free from boundedness

<!-- ---

# Related work: SMT- or SAT- based proof search -->

---
layout: two-cols
---

## Example 1

Given:

- $Q \in \mathbb{R}^{m \times n}$
- $A = Q^\top Q$

WTS: $A^\top = \left(Q^\top Q\right)^\top$

<details>
<summary>✅ verified</summary>



Supporting facts:

- $A = Q^\top Q$

Proof tree:

$$
\dfrac{A = Q^\top Q \qquad \dfrac{}{A^\top = A^\top}\;(\mathrm{rfl})}{A^\top = \left(Q^\top Q\right)^\top}\;(\mathrm{subst})
$$
</details>

<details>
<summary>SMT search stages</summary>

- Found a proof within 2 slots using the givens and previous step.
</details>

::right::

WTS: $A^\top = A$

<details>
<summary>✅ verified</summary>



Supporting facts:

- $A^\top = Q^\top Q$
- $A = Q^\top Q$

Proof tree:

$$
\dfrac{\dfrac{A^\top = Q^\top Q}{Q^\top Q = A^\top}\;(\mathrm{symm}) \qquad \dfrac{A = Q^\top Q}{Q^\top Q = A}\;(\mathrm{symm})}{A^\top = A}\;(\mathrm{subst})
$$
</details>

<details>
<summary>SMT search stages</summary>

- Found a proof within 2 slots using the givens and previous step.
</details>

---

## Example 2: Closed modus ponens

Context:

(empty)

Goal: $\left(\left(p \implies q\right) \land p\right) \implies q$

Proof tree:

$$
\dfrac{\dfrac{\dfrac{\left[\left(p \implies q\right) \land p\right]^{a_{1}}}{p \implies q}\;(\land E_{1}) \qquad \dfrac{\left[\left(p \implies q\right) \land p\right]^{a_{1}}}{p}\;(\land E_{2})}{q}\;(\Rightarrow E)}{\left(\left(p \implies q\right) \land p\right) \implies q}\;(\Rightarrow I\,[a_{1}])
$$

---

## Example 3: Substitution into a sum using a derived equality

Context:

- $p \implies x = y$
- $p$
- $x + 1 \le 3$

Goal: $y + 1 \le 3$

Proof tree:

$$
\dfrac{\dfrac{p \implies x = y \qquad p}{x = y}\;(\Rightarrow E) \qquad x + 1 \le 3}{y + 1 \le 3}\;(\mathrm{subst})
$$

---

## Example 4: Regroup and substitute twice in a sum bound

Context:

- $a + b = t$
- $c = d$
- $a + b + c \le u$

Goal: $t + d \le u$

Proof tree:

$$
\dfrac{a + b = t \qquad \dfrac{c = d \qquad \dfrac{a + b + c \le u}{\left(a + b\right) + c \le u}\;(\mathrm{assoc})}{\left(a + b\right) + d \le u}\;(\mathrm{subst})}{t + d \le u}\;(\mathrm{subst})
$$

---
src: ./pages/scalability.md
---

<!-- ---

## Performance summary

show the current histogram. key takeaway: this needs to be an order of magnitude faster. -->

---

## Future work

- I am still interested in other directions from the 3-page proposal
  - especially partial concretization
  - ...which as we discussed could take inspiration from algebraic geometry
  - ...and/or combined with optimization-based falsification

<img src="/affine-space-cex-cropped.png" alt="Candidate and actual counterexamples intersecting a manifold" style="max-width: 40%; max-height: 32vh; height: auto; object-fit: contain; display: block; margin: 15% auto" />

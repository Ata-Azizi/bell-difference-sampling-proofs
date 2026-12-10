# Bell difference sampling: self-contained proofs with numerical checks
> [!NOTE]
> AI assistance was used for code cleanup, debugging,
> and refinement of the notebook's Markdown documentation.

The Gross–Nezami–Walter (GNW) stabilizer test
([arXiv:1712.08628](https://arxiv.org/abs/1712.08628), Section 3.1) rests on four
facts about Bell sampling. This repository proves them from scratch and checks
every step numerically, in one notebook:
[`bell_difference_sampling_proof.ipynb`](bell_difference_sampling_proof.ipynb).

The notebook is saved with its outputs, so GitHub shows the proofs (rendered
LaTeX), the checks and the plots directly.

A numerical comparison of this test with the single-copy tester of Hinsche and
Helsen is in a companion repository,
[stabilizer-testing-numerics](https://github.com/Ata-Azizi/stabilizer-testing-numerics).

## What is proved

For an `n`-qubit pure state with characteristic distribution
`p(x) = 2^-n <psi|P_x|psi>^2`:

* **A. Bell sampling.** Measuring two copies in the Bell basis gives `x` with
  probability `2^-n |<conj(psi)|P_x|psi>|^2`. This equals `p` only for real states.
* **B. Bell difference sampling.** Adding two Bell samples gives `a` with
  probability `sum_x p(x) p(x+a)`, for every pure state.
* **C. Acceptance probability.** The GNW test accepts with probability
  `(1 + 4^n sum_x p(x)^3) / 2`.
* **D. Soundness.** `F_stab >= 4 p_acc - 3`.

C and D are GNW's Eq. (3.14) and Theorem 3.3, and B is their Theorem 3.2. The proof
of B here uses a signed Fourier identity: complex conjugation flips the sign of the
Fourier transform of the Bell distribution, and convolution squares that sign away.
GNW's own route uses a stabilizer-code projector; the notebook checks that too.

The notebook builds every tool it needs and proves each one: symplectic linear
algebra over F2, Fourier analysis on F2^2n, Pauli algebra and SWAP identities,
self-duality of `p`, an anticommutation bound, stabilizer bases and a fidelity
lemma. Each lemma is followed by a code cell that checks it numerically.

## Experiments

* **E1. How tight is Theorem D?** The proof gives
  `1 - F_stab <= 4 (1 - p_acc)`. With exact stabilizer fidelities, the largest ratio
  `(1 - F_stab) / (1 - p_acc)` found by optimization was about 1.09 at `n = 2` and
  1.25 at `n = 3`. Near stabilizer states the ratio tends to 1/3. For large `n`,
  Haar-random states push it toward 2, because `p_acc -> 1/2` and `F_stab -> 0`.
  So the best constant lies somewhere between about 2 and 4.
* **E2. Which step loses the most?** For t-doped states, the first step of the
  fidelity lemma (`F_stab >= max_s |<M,s|psi>|^2`) was tight in every run. Most of
  the loss comes from the Cauchy–Schwarz and Markov steps, and from dropping Paulis
  with small weight.
* **E3. Mixed states.** For a depolarized stabilizer state, `sum_x p(x) < 1` and
  self-duality fails, so the closed form of Theorem C no longer holds. The bound
  `F >= 4 p_acc - 3` still holds in these examples but quickly becomes useless:
  at 10% depolarizing noise it gives 0.27 against a true fidelity of 0.93.

## Running it

```bash
pip install numpy scipy matplotlib jupyter
jupyter notebook bell_difference_sampling_proof.ipynb
```

Running all cells takes about 3 minutes. Seeds are fixed.

## Limitations

* Exact stabilizer fidelity only for `n <= 4` (by enumerating all stabilizer states).
* The optimization in E1 is a local search, so it gives lower bounds on the worst
  ratio, not the true maximum.
* The t-doped states in E2 use random Clifford layers, not uniformly random Cliffords.

## References

1. D. Gross, S. Nezami, M. Walter, *Schur-Weyl duality for the Clifford group with
   applications: property testing, a robust Hudson theorem, and de Finetti
   representations*, Commun. Math. Phys. (2021).
   [arXiv:1712.08628](https://arxiv.org/abs/1712.08628)
2. M. Hinsche, J. Helsen, *Single-copy stabilizer testing*, STOC 2025. Section 2
   restates the facts used here.
   [arXiv:2410.07986](https://arxiv.org/abs/2410.07986)
3. Z. Bao, P. van Dordrecht, J. Helsen, *Tolerant testing of stabilizer states with
   a polynomial gap via a generalized uncertainty relation*.
   [arXiv:2410.21811](https://arxiv.org/abs/2410.21811)
4. L. Leone, S. F. E. Oliviero, A. Hamma, *Stabilizer Renyi entropy*,
   Phys. Rev. Lett. 128, 050402 (2022).
   [arXiv:2106.12587](https://arxiv.org/abs/2106.12587)

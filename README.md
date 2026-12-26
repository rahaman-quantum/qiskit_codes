# Introduction to Quantum Computing with Qiskit 2.x

A self-contained Jupyter notebook that introduces quantum computing through short, runnable Qiskit 2.x examples. This is a tutorial for beginners in quantum computing. 

## Contents

| Part | Topics |
|---|---|
| I. Qubits and gates | One qubit and superposition; single-qubit gates on the Bloch sphere; the CNOT gate; custom unitary gates from Pauli operators |
| II. Quantum subroutines | Interference with a controlled unitary; phase kickback; Bell state; amplitude and angle encoding of classical data; swap test, with the Euclidean distance of two vectors as an example; Hadamard test, with eigenphase estimation as an example |
| III. Algorithms and protocols | CHSH value; GHZ state in linear and logarithmic depth; Deutsch-Jozsa and Bernstein-Vazirani; teleportation; superdense coding; Grover search; depolarizing noise |
| IV. Circuit synthesis and cost | Pauli expansion and qubit ordering; Euler and ABC decompositions; Toffoli and multi-controlled gates; CNOT cost of generic unitaries; KAK decomposition; Lie algebras by Pauli closure; Clifford tableau and synthesis; non-Clifford gates; Majorana operators; cost scaling of state preparation and the quantum Fourier transform |

## Requirements

- Python 3.10 or newer
- Qiskit 2.x with the visualization extras, NumPy, SciPy, Matplotlib

## Installation

```bash
git clone https://github.com/rahaman-quantum/qiskit_codes.git
cd qiskit_codes
pip install -r requirements.txt
```

The first code cell of the notebook installs the same packages from inside Jupyter.

## Usage

```bash
jupyter notebook quantum_computing_with_qiskit.ipynb
```

Run the cells from top to bottom. Each code cell produces at most one figure.

## Conventions

Qiskit writes a basis state as $\lvert q_{n-1}\cdots q_1q_0\rangle$, with $q_0$ on the top wire of a circuit drawing. Hence the measurement outcome `'01'` means $q_1=0$ and $q_0=1$.

## Citation

Please cite this repository and Qiskit separately, as they are different works. Both BibTeX entries are in [`CITATION.bib`](CITATION.bib).

### 1. This repository

If you use this notebook or its code in an article, please cite:

> M. Rahaman, "Introduction to Quantum Computing with Qiskit 2.x," version 1.0.0, 2026. https://github.com/rahaman-quantum/qiskit_codes

```bibtex
@misc{rahaman2026qiskitintro,
  author       = {Rahaman, Mostafizur},
  title        = {Introduction to Quantum Computing with {Qiskit} 2.x},
  year         = {2026},
  version      = {1.0.0},
  howpublished = {GitHub repository},
  url          = {https://github.com/rahaman-quantum/qiskit_codes},
  note         = {Version 1.0.0}
}
```

The **Cite this repository** button on the GitHub page gives the same reference, using [`CITATION.cff`](CITATION.cff).

### 2. Qiskit

If your work uses Qiskit, please also cite the [official Qiskit reference](https://github.com/Qiskit/qiskit/blob/main/CITATION.bib):

> A. Javadi-Abhari et al., "Quantum computing with Qiskit," arXiv:2405.08810, 2024. https://doi.org/10.48550/arXiv.2405.08810

```bibtex
@misc{qiskit2024,
      title={Quantum computing with {Q}iskit},
      author={Javadi-Abhari, Ali and Treinish, Matthew and Krsulich, Kevin and Wood, Christopher J. and Lishman, Jake and Gacon, Julien and Martiel, Simon and Nation, Paul D. and Bishop, Lev S. and Cross, Andrew W. and Johnson, Blake R. and Gambetta, Jay M.},
      year={2024},
      doi={10.48550/arXiv.2405.08810},
      eprint={2405.08810},
      archivePrefix={arXiv},
      primaryClass={quant-ph}
}
```

## References

## References

Books by the author:

1. M. R. Laskar and R. Goel, *Ket Zero and Ket One: A Beginner's Guide to Quantum Computing*, Goyal Publishers, 2025. ISBN 978-93-6364-045-0. [Publisher](https://goyalpublisher.com/products/ket-zero-and-ket-one) · [Google Scholar](https://scholar.google.com/scholar?cluster=3357176314745360721&hl=en&oi=scholarr)
2. M. R. Laskar, *Quantum Machine Learning: Theory, Models and Practice*, self-published lecture notes, 2026. [Amazon](https://www.amazon.com/dp/B0HVFXCM6K) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=_ZZbn1MAAAAJ&sortby=pubdate&citation_for_view=_ZZbn1MAAAAJ:maZDTaKrznsC)

***The full list of references is at the end of the .ipynb notebook.***


## Author

[Mostafizur Rahaman](https://rahaman1.in/)

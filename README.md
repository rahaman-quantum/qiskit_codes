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
git clone https://github.com/<user>/<repository>.git
cd <repository>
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

If you use this material, please cite it using the metadata in [`CITATION.cff`](CITATION.cff), or the **Cite this repository** button on the GitHub page.

## References

The full list of references is at the end of the notebook.

## Author

[Mostafizur Rahaman](https://rahaman1.in/)

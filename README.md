# Entanglement Basics
Simulating independent vs. entangled qubits in Qiskit. Short notebook from my Intro to Quantum Computing workshop at King Abdulaziz University.

Two random qubits with no connection vs. two entangled qubits, simulated in Qiskit.

## Results

Each experiment is measured 1,000 times.

- **Independent qubits:** all four outcomes (00, 01, 10, 11), about 25% each.
- **Entangled qubits:** only 00 and 11. Each qubit is random on its own, but the two always end up matching.

## Run it

Open in Colab and run all cells, or locally:

```bash
pip install qiskit matplotlib pylatexenc jupyter
jupyter notebook entanglement_basics.ipynb
```

Made by Sultana with [Qiskit](https://www.ibm.com/quantum/qiskit).

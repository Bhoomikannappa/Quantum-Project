# Generation and Noise Analysis of a Three-Qubit GHZ State Using Qiskit

## Project Overview

This project demonstrates the generation and analysis of a three-qubit Greenberger–Horne–Zeilinger (GHZ) state using Qiskit and the Aer quantum simulator.

The project explores quantum entanglement, superposition, quantum circuit construction, and the effect of simulated gate noise on quantum measurement outcomes.

The implementation is performed using Python in Google Colab. No physical quantum computer or paid services are required.

## Problem Statement

Quantum entanglement is one of the fundamental properties of quantum computing. However, understanding how entangled states behave and how noise affects them can be challenging for beginners.

This project addresses this learning challenge by generating a three-qubit GHZ state, examining its measurement outcomes, comparing it with independent superposition, and studying how simulated quantum gate noise affects the results.

## Objectives

- Generate a three-qubit GHZ state.
- Understand the role of Hadamard and CNOT gates.
- Compare entangled and independently superposed qubits.
- Simulate quantum circuits using Qiskit Aer.
- Analyze the effect of depolarizing noise.
- Validate entanglement using statevector, density matrix, entropy, and partial transpose analysis.

## Technologies Used

- Python
- Google Colab
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib

## Quantum Circuit

The GHZ state is mathematically represented as:

\[
|\mathrm{GHZ}\rangle = \frac{|000\rangle + |111\rangle}{\sqrt{2}}
\]

The circuit uses:

1. Hadamard gate (H) on the first qubit.
2. CNOT gate connecting the first and second qubits.
3. CNOT gate connecting the first and third qubits.

## Implementation and Experiments

The project includes the following analyses:

1. GHZ state generation and measurement.
2. Independent superposition comparison.
3. Depolarizing noise simulation.
4. Noise-level comparison at 1%, 5%, and 10% single-qubit gate error probabilities.
5. Theoretical statevector validation.
6. Density matrix and reduced-qubit entropy analysis.
7. Partial transpose analysis for entanglement detection.

## Results

The ideal GHZ simulation produced only two measurement outcomes:

- `000`: approximately 50%
- `111`: approximately 50%

The independent superposition experiment produced all eight possible three-qubit outcomes with approximately equal probabilities.

The simulated noise sweep produced the following GHZ-compatible measurement frequencies:

| Single-qubit noise probability | GHZ-compatible outcomes |
|---|---:|
| 1% | 97.56% |
| 5% | 89.26% |
| 10% | 77.15% |

The partial transpose analysis produced a negative eigenvalue of -0.5, indicating entanglement across the qubit 0 versus qubits 1 and 2 bipartition.

Each individual qubit also had a reduced-state entropy of 1 bit.

## Conclusion

This project demonstrates how a three-qubit GHZ state can be generated and analyzed using quantum circuit simulation. The experiments illustrate the difference between entanglement and independent superposition and show how increasing simulated gate noise affects measurement correlations.

The project provides a practical introduction to quantum computing concepts and basic entanglement verification.

## Limitations

- The project uses a quantum simulator rather than physical quantum hardware.
- The noise model is simplified and does not represent the full behavior of real quantum devices.
- Measurement results are probabilistic and may vary between simulation runs.

## How to Run

1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Run the notebook cells in order.
4. Observe the circuit diagrams, measurement results, and analysis.

## Repository Structure

```text
GHZ-State-Analysis/
│
├── README.md
├── GHZ_State_Analysis.ipynb
├── requirements.txt
└── presentation.pptx
```

## Author

**Name:** Bhoomika D A  
**Project:** 1M1B Quantum Computing Virtual Internship  
**Project Type:** Simulation-based Quantum Computing Project

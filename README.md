# SudoQus - Quantum Sudoku Solver using Grover's Algorithm

## Project Summary

**SudoQus** is a quantum computing project that demonstrates how Grover's quantum search algorithm can be applied to solve constraint satisfaction problems, specifically Sudoku puzzles. This project bridges the gap between theoretical quantum algorithms and practical problem-solving by implementing a complete quantum circuit that finds valid Sudoku solutions through quantum amplitude amplification.

The implementation showcases the quantum advantage: where classical algorithms would need to check solutions one by one (brute-force), the quantum approach explores all possibilities simultaneously in superposition and amplifies only the correct solution. This project serves as an educational tool for understanding quantum computing principles including superposition, quantum interference, and measurement collapse.

**Key Achievement**: Successfully solves a 4x4 Sudoku puzzle (with values 0-3) using 8 qubits on a quantum simulator, demonstrating a √N speedup over classical approaches.

## Project Overview

This project implements a quantum computing approach to solve Sudoku puzzles using Grover's search algorithm. Instead of using classical brute-force methods, this implementation leverages quantum superposition and amplitude amplification to efficiently find valid Sudoku solutions.

## What This Project Does

The project solves a simplified 2x2 block Sudoku puzzle (4x4 grid with values 0-3) by:
1. Encoding empty cells as quantum states using qubits
2. Creating superposition of all possible solutions
3. Applying Grover's algorithm to amplify the probability of correct solutions
4. Measuring the quantum state to extract the solution

## Technical Approach

### 1. Quantum System Definition
- Uses 8 qubits to encode 4 unknown cells (2 qubits per cell for values 0-3)
- Creates quantum and classical registers
- Initializes all qubits in superposition using Hadamard gates

### 2. Grover's Algorithm Implementation
The algorithm consists of three main components:

#### a) Oracle Function
- Marks the correct solution by inverting its phase
- Uses controlled-Z gates to identify states matching the puzzle constraints
- Handles row, column, and block constraints independently

#### b) Diffusion Operator (Reflector)
- Amplifies the amplitude of marked states
- Implements inversion about average
- Sequence: Hadamard → X gates → Multi-controlled Z → X gates → Hadamard

#### c) Iteration
- Repeats oracle and diffusion steps multiple times
- Number of iterations depends on the search space size
- Increases probability of measuring the correct solution

### 3. Constraint Encoding
The solver applies Grover's algorithm separately to:
- Each row (ensuring no duplicate values)
- Each column (ensuring no duplicate values)
- Each 2x2 block (ensuring no duplicate values)

### 4. Solution Extraction
- Measures the quantum circuit multiple times (262,144 shots)
- The most frequently measured state represents the solution
- Binary output is decoded back to Sudoku values (00→0, 01→1, 10→2, 11→3)

## Example Puzzle Solved

The notebook solves this specific puzzle:
```
_______
|X1| 0|
_______
|2 | 1|
_______
|X2| 3|
_____________
|1 |X3| 3|X4|
_____________
```

Where X1, X2, X3, X4 are the unknown values to be found.

**Solution:** X1=3, X2=0, X3=2, X4=0

## Key Quantum Concepts Demonstrated

1. **Superposition**: All possible solutions exist simultaneously in quantum state
2. **Amplitude Amplification**: Grover's algorithm increases probability of correct solution
3. **Quantum Interference**: Oracle and diffusion work together to suppress wrong answers
4. **Measurement**: Collapsing the quantum state to extract classical solution

## Technologies Used

- **Qiskit**: IBM's quantum computing framework
- **Qiskit Aer**: Quantum circuit simulator
- **NumPy**: Numerical computations
- **Matplotlib**: Result visualization

## Code Structure

### Helper Functions
- `per_gen(classicalB)`: Generates valid permutations based on known values
- `qbit_to_binary(perm)`: Converts permutations to binary representation

### Core Quantum Functions
- `oracle(qc, l_qbits, l_perm_bin)`: Implements the quantum oracle
- `reflector(qc, l_qbits)`: Implements the diffusion operator
- `grover(qc, l_qbits, l_bits)`: Orchestrates the complete Grover's algorithm

## Algorithm Complexity

- **Classical approach**: O(n^m) where n=4 values and m=4 empty cells = O(256) operations
- **Quantum approach**: O(√(n^m)) = O(16) iterations with exponentially growing speedup for larger puzzles

## Running the Project

1. Install required packages:
   - qiskit
   - qiskit-aer
   - matplotlib
   - numpy

2. Run the Jupyter notebook `SudoQ.ipynb` cell by cell

3. The final output shows the top 5 most frequently measured states, with the highest count being the solution

## Output Interpretation

The quantum measurement produces binary strings (e.g., '01010111'):
- Read right to left: X1 / X2 / X3 / X4
- Each pair of bits represents one cell value
- Example: '01010111' → 01|01|01|11 → 1|1|1|3

## Educational Value

This project demonstrates:
- Practical application of quantum algorithms to constraint satisfaction problems
- How quantum superposition can explore multiple solutions simultaneously
- The power of amplitude amplification in search problems
- Transition from classical to quantum problem-solving approaches

## Limitations

- Currently solves simplified 4x4 Sudoku (standard is 9x9)
- Requires quantum simulator (not optimized for real quantum hardware)
- Number of qubits grows linearly with empty cells
- Noise in real quantum computers would affect accuracy

## Future Extensions

- Scale to full 9x9 Sudoku puzzles
- Implement error mitigation for real quantum hardware
- Optimize circuit depth for NISQ devices
- Extend to other constraint satisfaction problems

## References

- Grover's Algorithm: Quantum search algorithm for unstructured databases
- Qiskit Documentation: https://qiskit.org/
- Quantum Computing principles applied to combinatorial optimization

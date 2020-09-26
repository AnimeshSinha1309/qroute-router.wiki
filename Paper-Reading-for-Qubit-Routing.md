# List of Important Papers

## Reinforcement Learning Strategies

* **[Using Reinforcement Learning to Perform Qubit Routing in Quantum Compilers](https://arxiv.org/pdf/2007.15957.pdf)** with [source code](https://github.com/Macro206/qubit-routing-with-rl) implements Reinforcement Learning agents that use Q-learning and other agents to optimize the task of Qubit Routing.
* **[A Monte Carlo Tree Search Framework for Quantum Circuit Transformation](https://arxiv.org/pdf/2008.09331.pdf)**: A complete circuit mapping and transformation framework with [source code](https://github.com/BensonZhou1991/Circuit-Transformation-via-Monte-Carlo-Tree-Search) for using MCTS on the problem, as well as a review of the other heuristic based methods.
* **[Using Reinforcement Learning to find Efficient Qubit Routing Policies for Deployment in Near-term Quantum Computers](https://arxiv.org/pdf/1812.11619.pdf)**: Introduces Q-Learning to solve the problem of Qubit Routing as a Markovian decision process in a combinatorial action space. Presents how the combinatorial action space can be dealt with simply (albeit not as correctly) in RL problems without getting exponential space or time bloat.

## Introduction and Classical Algorithms

* **[On the Qubit Routing problem](https://arxiv.org/abs/1902.08091)**: Introduction to the problem of qubit routing and a simple graph based greedy implementation that is used in the Cambridge t|ket> compiler.
* **[An Efficient Methodology for Mapping Quantum Circuits to the IBM QX Architectures](https://arxiv.org/pdf/1712.04722.pdf)**: A set of classical methodologies and optimizations particularly for the IBM architectures and relevant benchmarks on them.
* **[A QUBO formulation for qubit allocation](https://arxiv.org/pdf/2009.00140.pdf)**: Quadratic Unconstrained Binary Optimization phrasing of the Qubit allocation problem. (seems to be in line with the annealer models)
* **[Qubit Mapping Based on Subgraph Isomorphism and Filtered Depth-Limited Search](https://arxiv.org/pdf/2004.07138.pdf)**: Another paper that uses Subgraph isomorphism equivalent of the problem and graph search with heuristics.

## Hardware and Physics Based

* **[Efficient Qubit Routing for a Globally Connected Trapped Ion Quantum Computer](https://onlinelibrary.wiley.com/doi/full/10.1002/qute.202000027)**: An error model is proposed to estimate the achievable circuit depth and quantum volume of the device. A new metric based on quantum volume, but with native two‐qubit gates, is used to assess the cost of connectivity relative to the upper bound of free, all to all connectivity. The metric is also used to assess a square‐grid superconducting device. These two architectures are compared and it is found that for the shuttling parameters used, the trapped ion design has a substantially lower cost associated with connectivity.
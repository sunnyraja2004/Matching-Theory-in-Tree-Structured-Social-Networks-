# Matching Theory in Tree-Structured Social Networks

## MS Project 4 | IIT Kanpur

**Supervisor:** Prof. Saumyarup Sadhukhan
**Department:** Mathematics and Statistics, IIT Kanpur

---

## Overview

This project studies allocation mechanisms in **Matching Theory** under **Tree-Structured Social Networks (TSSNs)**. While classical housing market mechanisms assume unrestricted exchange among agents, many real-world allocation environments operate through hierarchical or network-constrained structures.

The project investigates how network constraints affect:

* Strategy-Proofness
* Individual Rationality
* Core Stability
* Pair Efficiency
* Pareto Efficiency

using both theoretical analysis and large-scale computational simulations.

---

## Key Contributions

### Theoretical Analysis

* Analyzed the **YRMH-IGYT mechanism** on Tree-Structured Social Networks.
* Studied key properties:

  * Strategy-Proofness (SP)
  * Individual Rationality (IR)
  * Weak Group Strategy-Proofness
  * Strict Core Stability for Neighbors (SC4N)
* Proved that YRMH-IGYT does not guarantee:

  * Pair Efficiency
  * Pareto Efficiency
* Established impossibility results showing that efficiency, stability, and locality cannot simultaneously be achieved under network constraints.

---

### Simulation Framework

Developed a Monte Carlo simulation environment for:

* Random tree generation
* Preference profile generation
* Mechanism execution
* Efficiency verification

Experiments analyzed:

* Pair-efficiency violations
* Blocking pairs
* Pareto gains
* Scalability with market size
* Structural sources of inefficiency

---

### Alternative Mechanisms

Implemented and evaluated:

#### Sibling Swap Mechanism (SSM)

* Resolves inefficiencies between sibling agents
* Improves local welfare while preserving network structure

#### Mediator-Based Global Cycle Mechanism

* Relaxes locality constraints
* Achieves Pareto-efficient allocations
* Demonstrates trade-off with strategy-proofness

#### Swap with Neighbors (SWN)

* Decentralized local trading protocol
* Satisfies IR and local stability
* Fails global efficiency due to intermediary bottlenecks

#### Leave & Share (LS)

* Dynamically updates network structure
* Restores strategic robustness
* Achieves Dynamic Weak Pairwise Efficiency

---

## Main Findings

* Pair-efficiency violations become increasingly common as network size grows.
* Sibling conflicts account for a significant portion of inefficiency.
* Network constraints, rather than preference structure, are the primary source of welfare loss.
* No local mechanism satisfying SC4N can guarantee Pareto efficiency.
* Dynamic and mediator-based mechanisms can recover efficiency by relaxing locality constraints.

---

## Algorithms Implemented

* YRMH-IGYT for TSSNs
* Tree-Constrained TTC
* Pair-Efficiency Verification
* Pareto Improvement Procedures
* Sibling Swap Mechanism
* Swap with Neighbors (SWN)
* Leave & Share (LS)

---

## Technical Skills Demonstrated

* Matching Theory
* Mechanism Design
* Game Theory
* Market Design
* Social Network Analysis
* Monte Carlo Simulation
* Algorithm Design
* Complexity Analysis
* Mathematical Proof Techniques
* Python

---

## Repository Structure

```text
├── src/
│   ├── yrmh_igyt.py
│   ├── simulations.py
│   ├── pareto_improvements.py
│   ├── sibling_swap.py
│   ├── swn.py
│   └── leave_share.py
│
├── notebooks/
│   ├── simulation_results.ipynb
│   └── visualization.ipynb
│
├── figures/
│   ├── pair_efficiency.png
│   ├── pareto_gain.png
│   └── violation_analysis.png
│
└── README.md
```

---

## Results

Key empirical findings include:

* Pair-efficiency violations approach probability 1 as market size increases.
* Average Pareto gains increase with network size.
* Significant inefficiencies arise from non-local interactions.
* Dynamic network mechanisms outperform static local exchange protocols.

---

## Future Work

* General graph-structured social networks
* Coalition formation under network constraints
* Dynamic matching markets
* Strategic network formation
* Learning-based matching mechanisms

---

## References

* Shapley & Scarf (1974): Housing Markets
* Abdulkadiroğlu & Sönmez (1999): House Allocation Mechanisms
* Network-Constrained Matching Literature
* Tree-Structured Social Network Allocation Models

---

**Author:** Sunny Raja Prasad
**Program:** BS-MS (Mathematics and Scientific Computing)
**Institute:** IIT Kanpur

# On Solving the Multiple Variable Gapped Longest Common Subsequence Problem

This repository contains the source code, benchmark instances, experimental results, and supplementary documentation accompanying the paper:

**Marko Djukanović, Nikola Balaban, Christian Blum, Aleksandar Kartelj, Sašo Džeroski, and Žiga Zebec**

The paper has been ACCEPTED for publication at the **EUROCAST 2026 Conference**, to be held in **Gran Canaria, Spain**, in February 2026
 (The proceedings will appear in December-January 2027.) 

---

## Overview

The repository provides implementations of heuristic search algorithms for solving the **Multiple Variable Gapped Longest Common Subsequence (MVGLCS)** problem.

Implemented approaches include:

- Beam Search (BS)
- Iterative Multi-Source Beam Search (IMBS)
- Backward Beam Search
- Multiple heuristic evaluation functions (h1–h8)

The repository also contains benchmark instances and computational results reported in the accompanying paper.

---

## Repository Structure

```text
.
├── doc/
├── instances/
├── results/
└── src/
```

### src/

Contains the implementation of:

- Beam Search (BS)
- Iterative Multi-Source Beam Search (IMBS)
- Heuristic evaluation functions
- Utility functions for instance loading and solution validation

### instances/

Contains benchmark instances used in the computational study.

Each instance consists of:

- Multiple sequences
- Variable gap constraints associated with each sequence

### results/

Contains experimental results generated during the computational evaluation.

This directory may include:

- Raw output files
- Runtime statistics
- Solution quality measurements
- Aggregated experimental tables

### doc/

Contains supplementary material related to the project, including:

- Algorithm descriptions
- Experimental settings
- Technical reports
- Additional documentation

---

## Research Context

The Multiple Variable Gapped Longest Common Subsequence (MVGLCS) problem extends the classical Longest Common Subsequence problem by introducing variable gap constraints between consecutive matched symbols across multiple sequences.

Applications include:

- Bioinformatics
- Sequence analysis
- Pattern discovery
- Data mining
- Computational linguistics

Due to the computational complexity of the problem, exact methods become impractical for large instances. This work therefore focuses on heuristic search methods capable of producing high-quality solutions within limited computational budgets.

---

## Reproducibility

This repository is intended to facilitate reproducibility of the computational experiments reported in the paper.

Users can:

1. Compile and run the provided implementations.
2. Execute the algorithms on the supplied benchmark instances.
3. Reproduce the reported experiments.
4. Evaluate alternative parameter settings and heuristic configurations.

Detailed execution instructions are provided in the documentation contained in the repository.

---

## Authors

### Marko Djukanović
- University of Nova Gorica, Slovenia
- University of Banja Luka, Bosnia and Herzegovina

### Nikola Balaban
- University of Banja Luka, Bosnia and Herzegovina

### Christian Blum
- Artificial Intelligence Research Institute (IIIA-CSIC), Spain

### Aleksandar Kartelj
- University of Belgrade, Serbia

### Sašo Džeroski
- Jožef Stefan Institute, Slovenia

### Žiga Zebec
- Institute of Information Sciences (IZUM), Slovenia

---

## Citation

If you use this repository in your research, please cite:

Djukanović, M., Balaban, N., Blum, C., Kartelj, A., Džeroski, S., and Zebec, Ž.

*On Solving the Multiple Variable Gapped Longest Common Subsequence Problem.*

To appear at the Proceedings of EUROCAST 2026.


## Acknowledgments
  This publication is co-funded by the European Union’s Horizon Europe research and innovation program under the Marie Sklodowska-Curie COFUND Postdoctoral Programme (grant agreement No.~101081355 -- SMASH), and by the Republic of Slovenia and the European Union through the European Regional Development Fund. Views and opinions expressed are those of the authors only and do not necessarily reflect those of the European Union or the European Research Executive Agency (REA). Neither the European Union nor the REA can be held responsible for them.  
  The authors gratefully acknowledge the SLING consortium for funding this research by providing computing resources of the HPC Vega at the Institute of Information Science (www.izum.si).
  


# IMBS / Beam Search for Variable-Gapped Longest Common Subsequence (VGLCS)

## Overview

This repository contains an implementation of:

1. **Beam Search (BS)**
2. **Iterative Multi-Source Beam Search (IMBS)**

for solving the Variable-Gapped Longest Common Subsequence (VGLCS) problem.

The implementation supports eight heuristics (`h1`–`h8`) and includes a bidirectional component in IMBS through a backward beam-search procedure.

---

# Requirements

## Python

Python 3.9+ is recommended.

Check your version:

```bash
python --version
```

## Dependencies

The implementation only uses Python standard libraries:

```python
dataclasses
typing
collections
heapq
argparse
time
```

No third-party packages are required.

---

# Required Files

```text
project/
│
├── beamsearch.py
├── utils1.py
│
├── instances/
│   ├── instance1.txt
│   └── ...
│
└── results/
```

The file `utils1.py` must implement:

```python
load_n_instances(path)
check_feasibility_n(steps, gaps, sequences)
```

---

# Input Format

The program loads instances using:

```python
sequences, gaps = load_n_instances(args.input)
```

Therefore, the exact format is determined by `load_n_instances()`.

The loader must return:

```python
sequences : List[str]
gaps      : List[List[int]]
```

where:

- `sequences[i]` is the i-th input sequence.
- `gaps[i][j]` is the allowed gap value associated with position `j` in sequence `i`.

---

# Algorithms

## 1. Beam Search (BS)

Standard beam search starts from:

```python
(-1, -1, ..., -1)
```

and iteratively:

1. Generates successors.
2. Scores candidates.
3. Keeps only the best `beam_width` nodes.

The algorithm terminates when:

- no successors remain,
- the maximum number of iterations is reached,
- the time limit is exceeded.

---

## 2. Iterative Multi-Source Beam Search (IMBS)

IMBS extends Beam Search by:

- maintaining multiple roots,
- generating new root candidates,
- ranking roots,
- running backward beam search,
- launching forward beam search from selected roots.

Main parameters:

```text
imbs_iters
number_of_roots
beam_width
```

---

# Heuristics

## h1

Pure solution length:

```text
score = current_length
```

---

## h2

Length + remaining lower bound.

```text
score = length + remaining_lb
```

---

## h3

Gap-based heuristic.

```text
score = min_available_gap
```

---

## h4

Look-ahead heuristic.

```text
score = length + lookahead_k
```

Parameter:

```bash
--k
```

---

## h5

Upper-bound heuristic based on suffix frequency counts.

This is generally the strongest deterministic heuristic and is heavily used by IMBS.

---

## h6

Jump penalty heuristic.

```text
score = length - λ * jump_penalty
```

Parameter:

```bash
--lam
```

---

## h7

Weighted combination.

```text
score =
α * length +
β * remaining_lb -
λ * jump_penalty
```

Parameters:

```bash
--alpha
--beta
--lam
```

---

## h8

Probability-based heuristic.

Uses a precomputed probability table:

```python
P[n][k]
```

to estimate the likelihood of future matches.

Default heuristic:

```text
h8
```

---

# Command-Line Arguments

## Required

### Input File

```bash
--input PATH
```

Example:

```bash
--input instances/test1.txt
```

---

## Algorithm Selection

```bash
--algorithm {imbs,bs}
```

Default:

```text
imbs
```

Examples:

```bash
--algorithm imbs
```

```bash
--algorithm bs
```

---

## Beam Width

```bash
--beam-width INTEGER
```

Default:

```text
100
```

Example:

```bash
--beam-width 500
```

---

## Heuristic

```bash
--heuristic h1
--heuristic h2
--heuristic h3
--heuristic h4
--heuristic h5
--heuristic h6
--heuristic h7
--heuristic h8
```

Default:

```text
h8
```

---

## IMBS Parameters

### Number of IMBS Iterations

```bash
--imbs-iters 50
```

Default:

```text
10
```

### Number of Roots

```bash
--number-of-roots 20
```

Default:

```text
10
```

---

## Heuristic Parameters

### Alpha

```bash
--alpha 1.0
```

### Beta

```bash
--beta 1.0
```

### Lambda

```bash
--lam 1.0
```

### Look-ahead Window

```bash
--k 5
```

---

## Maximum Iterations

```bash
--max-iters 10000
```

---

## Output File

```bash
--output results/output.txt
```

If specified, the final statistics are written to disk.

---

# Example Runs

## Standard Beam Search

```bash
python beamsearch.py \
--input instances/test1.txt \
--algorithm bs \
--beam-width 200 \
--heuristic h5 \
--output results/bs.txt
```

---

## IMBS

```bash
python beamsearch.py \
--input instances/test1.txt \
--algorithm imbs \
--beam-width 200 \
--heuristic h5 \
--imbs-iters 50 \
--number-of-roots 20 \
--output results/imbs.txt
```

---

## Large Experiment

```bash
python beamsearch.py \
--input instances/large.txt \
--algorithm imbs \
--beam-width 1000 \
--heuristic h8 \
--imbs-iters 100 \
--number-of-roots 50 \
--max-iters 50000
```

---

# Output

The program prints:

```text
Algorithm
Heuristic
Beam Width
IMBS Iterations
Number of Roots
Runtime
Feasibility
LCS Length
LCS Sequence
Steps
```

and optionally saves the same information to the file specified by:

```bash
--output
```

---

# Time Limit

Both BS and IMBS enforce:

```text
1800 seconds (30 minutes)
```

maximum runtime.

---

# Troubleshooting

## Missing utils1.py

```text
ModuleNotFoundError: No module named 'utils1'
```

Ensure `utils1.py` is in the same directory as `beamsearch.py`.

---

## Invalid Gap Arrays

```text
ValueError: Svaka sekvenca mora imati niz razmaka jednake dužine.
```

Verify that every gap array has the same length as its corresponding sequence.

---

## Runtime Too Long

Reduce:

```bash
--beam-width
```

or

```bash
--imbs-iters
```

or switch to:

```bash
--algorithm bs
```

---

# Author Notes

The implementation contains:

- Forward Beam Search
- Backward Beam Search
- Iterative Multi-Source Beam Search
- Dominance filtering
- Root generation
- Multiple heuristic scoring strategies
- Feasibility validation of returned solutions

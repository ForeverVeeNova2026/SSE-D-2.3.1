# SSE-D 2.3.1

**Created by Benedicta Nsiah**

## What is SSE-D?

SSE-D is a computer program that solves puzzles made from True and False rules.

It is written mainly in Python. The name **SSE-D** means **Structure-Preserving SAT/XOR Solver**.

This is a school and learning project. It is **experimental**, so it has not been proven to work faster than every other solver.

## What does it solve?

Every puzzle variable can be True or False.

### CNF rules

CNF rules use words such as AND, OR, and NOT.

Example:

```text
(A OR B) AND (NOT A OR C)
```

### XOR rules

XOR is a parity rule. It tells us whether an odd or even number of answers are True.

Example:

```text
A XOR B XOR C = 1
```

The result `1` means the odd case. The result `0` means the even case.

## How does the solver work?

SSE-D has several parts:

1. **The CNF parser** reads normal True/False rules.
2. **The XOR parser** reads parity rules.
3. **The component finder** separates independent groups.
4. **The Gaussian engine** simplifies XOR equations.
5. **The watched-literal engine** checks CNF rules efficiently.
6. **The CDCL engine** tries answers and learns from mistakes.
7. **The external-solver adapter** can connect to established PySAT solvers.

## SAT and UNSAT

There are two main answers:

- **SAT:** The rules can all be true. A solution exists.
- **UNSAT:** The rules cannot all be true. No solution exists.

### SAT example

```text
A OR B
NOT A OR C
A XOR B XOR C = 1
```

One answer is:

```text
A = True
B = True
C = True
```

This answer makes all three rules true.

### UNSAT example

```text
A XOR B = 1
NOT A XOR B = 1
```

After simplifying the second rule, the puzzle asks:

```text
A XOR B = 1
A XOR B = 0
```

The same expression cannot be 1 and 0 at the same time, so the answer is **UNSAT**.

## What did the project test?

The project reported these separate test results:

- 60,000 randomized brute-force tests passed.
- 6,000 additional cross-checks matched.
- 500 comparisons with external solvers agreed.
- 229 UNSAT certificates were reported as verified.

These are encouraging learning results, but they do not prove that SSE-D is correct for every possible puzzle or faster than every leading solver.

## Why is it useful?

Possible future uses include:

- Checking circuit designs.
- Finding conflicting software rules.
- Solving logical puzzles.
- Learning about mathematics and computer science.
- Studying cryptographic and Boolean problems.

These are ideas for the future. They are not current commercial uses.

## Important evidence note

The 2.3 development used DRAT proof checking and a separate GF(2) XOR checker.

The separate GF(2) checker still needs independent review. Therefore, this project should not be described as having a fully audited proof system.

## Live demonstration

### 1. Make a mixed SAT/XOR file

Create `mixed_sat.cnf`:

```text
p cnf 3 3
1 2 0
-1 3 0
x1 2 3 0
```

Run:

```powershell
python sse_d_23.py mixed_sat.cnf
```

### 2. Make an UNSAT example

Create `xor_unsat.cnf`:

```text
p cnf 2 2
x1 2 0
x-1 2 0
```

Run:

```powershell
python sse_d_23.py xor_unsat.cnf
```

### 3. Run the built-in tests

```powershell
python sse_d_23.py --test
```

Keep the solver files together in the same project folder. The optional PySAT tools may need additional installation.

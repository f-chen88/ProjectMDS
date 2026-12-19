# Paris-Duchesse Office Relocation: LP, MILP and SDP Relaxations

Course project for **Mathematics of Data Science** (M1 IDD, Université Paris Dauphine–PSL, 2025–2026), by **Franck Chen** and **Clémence Jin**.

During the renovation of a (fictional) university building, wings close one after the other. 18 people from 5 services must be moved between 12 offices over 6 phases, and each service must end up in its assigned offices. The goal is to plan these moves with as few relocations as possible.

The full statement is in [`ProjectMDS.pdf`](ProjectMDS.pdf) and our write-up in [`MDSProject_FranckCHEN_ClemenceJIN.pdf`](MDSProject_FranckCHEN_ClemenceJIN.pdf).

## What the notebook does

| Part | Method | Result |
|---|---|---|
| 1. Linear relaxation | LP with variables z<sub>k,i,p</sub> (person k in office i at phase p), absolute values linearised; dual variables extracted and strong duality checked | 30 relocations, primal–dual gap 5e-10 |
| 1. Separation constraint | MILP forbidding Presidency and Students in adjacent offices | 30 relocations |
| 2. Penalised problem | Extra penalty that pushes people towards their final offices early; dual and convergence analysis | optimal, strong duality verified |
| 3. SDP relaxation | Semidefinite relaxation of the ±1 formulation (1,296 × 1,296 matrix), solved with SCS | lower bound 24.6 |
| 3. Randomized rounding | Goemans–Williamson-style hyperplane rounding of the SDP solution, then repair and local search | best feasible plan: 37 relocations |

Each step comes with plots of office occupancy per phase and per person.

## How to run

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/f-chen88/ProjectMDS.git
cd ProjectMDS
pip install -r requirements.txt
jupyter notebook MDSProject_FranckCHEN_ClemenceJIN.ipynb
```

- Parts 1 and 2 run in under a minute. The MILP tries the CBC solver first and falls back to HiGHS, which ships with CVXPY.
- The SDP of Part 3 is large: building and solving it (10,000 SCS iterations) takes 30 minutes or more and about 4 GB of RAM. The compiled problem is cached in `sdp_scs_compiled.pkl` (about 300 MB, not tracked by git), so later runs skip the compilation step.
- Figures are saved as PNG files next to the notebook.

- 12/14/2026
- Lattice Electrical Storm Optimization (LESO)
- Our new algorithm, LESO
- A MEALPY-compatible variant of Electrical Storm Optimization (ESO)
- Mohammad Kadkhodaei.

# Benchmark Results

## Average Ranking Across Benchmark Functions

| Algorithm | Sphere | Rosenbrock | Rastrigin | Ackley | Griewank | Schwefel | Avg Rank |
|-----------|:------:|:----------:|:---------:|:------:|:--------:|:--------:|:--------:|
| **LESO** | 2 | **1** | **1** | **1** | **1** | 2 | **1.33** |
| LESO-global | **1** | 2 | 2 | 2 | 2 | **1** | 1.67 |
| PSO | 3 | 3 | 4 | 5 | 4 | 3 | 3.67 |
| ESO | 4 | 5 | 5 | 3 | 3 | 5 | 4.17 |
| GWO | 5 | 4 | 3 | 4 | 5 | 4 | 4.17 |

**Note:** Lower rank is better. Bold indicates the best rank per function and overall average.

# Tour of Egypt: One Genetic Algorithm, Three Implementations, CPU vs GPU

A Genetic Algorithm (GA) that solves the Traveling Salesman Problem (TSP) over 20 Egyptian cities using real great-circle (haversine) distances. The same GA design is implemented three ways and compared: NumPy from scratch, PyTorch with the population as a tensor, and the pymoo library.

## Problem
Visit 20 Egyptian cities exactly once and return to the start with the shortest total route.

## GA design
- Chromosome: a permutation of the 20 cities
- Fitness: total route length (km)
- Selection: tournament (k = 5)
- Crossover: order crossover (p = 0.9)
- Mutation: swap (p = 0.2) vs inversion (p = 0.3)
- Elitism: top 2 survive
- Population 200, 300 generations, 10 runs per setup

## Results (CPU, 20 real cities)
| Setup | Mean (km) | Best (km) |
|---|---|---|
| NumPy, swap | 2723.7 | n/a |
| NumPy, inversion | 2589.1 | 2589.1 |
| PyTorch, inversion | 2604.4 | 2589.1 |
| pymoo | 2589.1 | 2589.1 |

All three engines reach the same best route (2589.1 km). Inversion mutation beats swap.

## Is the GPU really faster?
It depends on population size. This is a synthetic scaling benchmark (a fully vectorized variant on 20 random points, 100 generations, Colab T4), not a result on the 20 real cities.

| Population | CPU (s) | GPU (s) | Speedup |
|---|---|---|---|
| 200 | 0.09 | 0.12 | 0.7x |
| 2,000 | 0.44 | 0.13 | 3.5x |
| 20,000 | 3.89 | 0.29 | 13.3x |
| 200,000 | 49.38 | 1.74 | 28.3x |

At the real problem size the GPU is slower. It wins as the population grows.

## Files
- `ga_tsp.ipynb`: the full notebook (NumPy, PyTorch, pymoo, GPU benchmark)
- `images/`: convergence curves and best-route plots

## Run
Open the notebook in Jupyter or Colab and run the cells in order. For the GPU benchmark, use a Colab GPU runtime.

## Author
Taha Mohamed Taha

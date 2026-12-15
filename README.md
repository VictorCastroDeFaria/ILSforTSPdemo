# ILSforTSPdemo

Iterated Local Search (ILS) for the Traveling Salesman Problem (TSP), implemented from scratch in Python.

**Result:** starting from 9 different initial routes, ILS reached the optimal tour (length **88**) in 8 of the 9 runs, with only 10 iterations each. We confirmed optimality by enumerating all 2,520 distinct tours of the instance.

## The problem

A salesman leaves city 1, visits each of the other 7 cities exactly once and returns to city 1. The goal is the shortest closed route. The instance is a symmetric 8 × 8 distance matrix, defined in the notebook.

## Method

| Component | Choice |
|---|---|
| Initial solutions | 9 hand-picked routes, lengths from 108 to 249 |
| Local search | 2-opt, repeated until no improving move remains |
| Perturbation | random swaps of two cities; `perturbation_degree = 0.4` gives round(0.4 × 8) = 3 swaps |
| Acceptance | accept the new solution if it is less than 10% worse than the current one; keep the best solution found |
| Stopping rule | 10 iterations |
| Random seed | 17 |

Each move updates the route length incrementally (only the changed edges are recomputed). The notebook checks every incremental value against a full recomputation.

## Results

| Initial route length | After ILS |
|---|---|
| 108 to 249 (9 routes) | 88 in 8 runs, 95 in 1 run |

The optimal tour is 1 → 5 → 2 → 4 → 8 → 7 → 3 → 6 → 1 (length 88).

## How to run

Open [`tspILSheuristic.ipynb`](tspILSheuristic.ipynb) in Jupyter or Google Colab and run all cells. It uses only the Python standard library.

## Related

- [MTSPmetaheuristics](https://github.com/VictorCastroDeFaria/MTSPmetaheuristics): the same neighborhoods extended to several salesmen, with seven metaheuristics.

## License

GPL-3.0

# Parallel Knapsack

A C++11 solver for the 0/1 knapsack problem using best-first branch and bound, in three versions: sequential, OpenMP and OpenMPI. It was a team project for Brock University COSC 3P93 (Parallel Computing), originally called OptiSack.

## How it works

- The bound is a fractional knapsack relaxation (`src/common/knapsack_utils.cpp`). Nodes are explored best-first with a `std::priority_queue`, and branches are pruned when their bound cannot beat the incumbent.
- OpenMP (`src/openmp/`): one `omp parallel` region with a priority queue per thread. Thread 0 searches from the root. The other threads start from a greedy prefix of items, so their subtrees overlap. The best value is shared as an atomic and updated under an OpenMP lock.
- OpenMPI (`src/openmpi/`): the search starts from 4 prefix patterns that are handed out to ranks round-robin, so at most 4 ranks do work. Best value and node counts are combined with MPI collectives (`MPI_Allreduce`, `MPI_MAXLOC`, `MPI_Bcast`).

## Running it

The scripts need a C++ compiler with OpenMP and Open MPI. They handle macOS (Homebrew `libomp`, `openmpi`) and Linux. I have not rebuilt the project recently, so these commands are untested in their current form.

```bash
./scripts/run.sh 100.txt sequential
./scripts/run.sh 100.txt openmp 4      # 4 threads
./scripts/run.sh 100.txt openmpi 2     # 2 processes
./scripts/benchmark.sh sequential openmp openmpi   # writes results/*.csv
```

Datasets in `data/`: `85.txt`, `100.txt`, `110.txt`, `112.txt`, `121.txt`, `130_subset_sum.txt`, `140_subset_sum.txt` (85 to 140 items).

## Results

Mean time per run over 10 iterations, from `results/sequential_benchmarks.csv`, `results/openmp_benchmarks.csv` and `results/openmpi_benchmarks.csv`. The best thread or process count is shown for each dataset. The hardware and compiler used were not recorded in the CSVs.

| Dataset | Sequential | OpenMP (best) | Speedup | OpenMPI (best) | Speedup |
|---------|-----------:|--------------:|--------:|---------------:|--------:|
| 85 items | 121.4 ms | 81.8 ms (4 threads) | 1.48x | 286.4 ms (2 procs) | 0.42x |
| 100 items | 157.7 ms | 77.5 ms (4 threads) | 2.04x | 2550.8 ms (2 procs) | 0.06x |
| 110 items | 79.7 ms | 66.3 ms (6 threads) | 1.20x | 149.8 ms (2 procs) | 0.53x |
| 112 items | 129.1 ms | 102.1 ms (4 threads) | 1.26x | 5029.3 ms (2 procs) | 0.03x |
| 121 items | 5179.2 ms | 901.7 ms (4 threads) | 5.74x | 1725.7 ms (2 procs) | 3.00x |
| 130 (subset sum) | 2856.7 ms | 359.6 ms (4 threads) | 7.94x | 738.8 ms (2 procs) | 3.87x |
| 140 (subset sum) | 1435.2 ms | 1863.5 ms (4 threads) | 0.77x | 679.4 ms (2 procs) | 2.11x |

- All three versions report the same optimal value on every dataset. That is agreement between the implementations, not a check against an independent solver, and the code uses `float` values.
- OpenMPI is slower than sequential on the 85, 100, 110 and 112 item sets, where it explores about 1.6x to 32x as many nodes as the sequential run (1.58x on 110 items up to 31.5x on 112 items). It is faster on the other three. Two processes was the best count on every dataset, and total nodes explored did not change from 2 to 10 processes.
- The 7.94x OpenMP result at 4 threads is above the 4x a thread count of 4 would normally allow. It explored about 0.43x the sequential node count, so it did less search work than the sequential run.
- The 140 item subset-sum instance is slower with OpenMP (0.77x) and explores about 3.9x the sequential nodes.
- Causes beyond the node counts were not tested.

An earlier version of this README claimed speedups of 4794x and 7990x. Those were wrong and are not in the data.

## Limits

- Largest instance is 140 items. Nothing larger was run.
- No variance or error bars are reported.
- There is no LICENSE file in the repo.
- `scripts/plot_benchmarks.py` makes plots from the CSVs; none are included here.
- Layout: `data/`, `include/`, `src/{common,sequential,openmp,openmpi}/`, `scripts/`, `results/`. Build output goes to `out/` (gitignored).

## Contributing

See `CONTRIBUTING.md`. Please follow `CODE_OF_CONDUCT.md`, and report security issues as described in `SECURITY.md`.

## License

No license has been chosen yet (see Limits above), so no reuse rights are granted for now.

## Credits

Written by Alaqmar Gandhi and Connor Bernard.

## References

1. Martello, S., & Toth, P. (1990). *Knapsack Problems: Algorithms and Computer Implementations*. Wiley.
2. Horowitz, E., & Sahni, S. (1974). Computing partitions with applications to the knapsack problem. *Journal of the ACM*, 21(2), 277-292.
3. Pisinger, D. (2005). Where are the hard knapsack problems? *Computers & Operations Research*, 32(9), 2271-2284.

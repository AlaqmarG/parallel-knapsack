# Contributing

Thanks for taking a look. This is a small course project, so changes are reviewed by hand.

## Set up

You need a C++ compiler with OpenMP and Open MPI (`mpic++`). On macOS, install `libomp` and `openmpi` with Homebrew. On Linux, install `g++` and `openmpi`. There are no other dependencies.

## Run and check

There is no automated test suite. To check a change, build and run it on a dataset:

```bash
./scripts/run.sh 100.txt sequential
./scripts/run.sh 100.txt openmp 4
./scripts/run.sh 100.txt openmpi 2
```

All three versions should report the same optimal value. If you touch performance, run `./scripts/benchmark.sh` and say what hardware you used.

## Branches and pull requests

- Fork or branch from `main`, for example `fix/mpi-reduce` or `docs/readme`.
- Keep a pull request to one change and fill in the template.
- `main` needs a review before merging, so expect to wait for one.

## Commit messages

Short, lowercase prefix then a summary, as in the history: `fix: ...`, `feat: ...`, `docs: ...`, `refactor: ...`, `chore: ...`.

## Conduct and security

See `CODE_OF_CONDUCT.md`. Report security problems as described in `SECURITY.md`, not in a public issue.

# C++ Module 09: STL Applications and Merge-Insertion Sorting

1337 / 42 C++ exercises in time-series lookup, stack evaluation and sorting.

## Architecture and features

`ex00` looks up historical Bitcoin rates for dated inputs. `ex01` evaluates reverse Polish expressions with single-digit operands. `ex02` compares merge-insertion sorting using a vector and a deque.

## Build and use

Use a C++ compiler and Make. Each exercise has its own Makefile. Start `btc` in `ex00/` so the bundled data file resolves.

```bash
make -C ex01
./ex01/RPN "8 2 /"
make -C ex02
./ex02/PmergeMe 9 3 2 8
(cd ex00 && make && ./btc input.txt)
```


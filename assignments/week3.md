# Week 3: Performance
Choose Basic or Intermediate; both are equally valid.

## Basic
Run python bench.py --n 10000, --n 100000 and --n 200000, five repetitions each with same machine/Python/seed 42. Record in a CSV with columns date,machine,python_version,impl,n,seed,run,commands_per_sec,notes. Report median and range, workload, reproducibility, differences and limitations. Provide a concise explanation with your measurements (a README section or short report is sufficient).

## Intermediate
Complete Basic, also use python -m cProfile -s cumtime bench.py --n 50000, analyse submit/cancel/top/depth complexity, try one optimisation, repeat benchmark and report before/after (speedup = optimised/baseline). A negative result is acceptable. Memory profiling or equivalent-workload C++ comparison optional.

Both: retain 7/7 mandatory traces. No absolute throughput target. Optional Cancel Newest only: python grade.py --tier 3.

[Course home](../README.md) · [Previous week](week2.md) · [Next week](week4.md) · [Matching specification](../docs/SPECIFICATION.md)

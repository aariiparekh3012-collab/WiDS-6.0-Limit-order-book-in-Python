# WiDS 6.0 | Limit Order Book in Python

Build a matching engine, test its correctness, benchmark its performance, and investigate a quantitative research question using simulated order flow.

**4 weeks · 6–8 hours/week · Individual project · Python 3.10+**

Basic Python is the only prerequisite. No finance or machine-learning background required.

## Start here

1. Read the [Week 1 assignment](assignments/week1.md), [matching specification](docs/SPECIFICATION.md) and [design guide](docs/DESIGN.md).
2. Fork this repository (or use it as a template if enabled), then clone **your own copy**.
3. Open [`lob/book.py`](lob/book.py). This is where you implement your engine.
4. From the repository root, run:

   ```bash
   python grade.py --tier 1
   ```

   The untouched starter is expected to fail with "not implemented yet". Your first goal is **3/3**.

[Weekly learning guides and curriculum](https://tinyurl.com/WiDS-2026) · [Completion criteria](docs/RUBRIC.md)

## Weekly roadmap

| Week | Build | Assignment | Checkpoint |
|---|---|---|---|
| 1 | Limit/market orders, FIFO, cancel, top and depth | [Core book](assignments/week1.md) | Tier 1: 3/3 |
| 2 | IOC, FOK, passive modify | [Advanced orders](assignments/week2.md) | Tiers 1 + 2: 7/7; five independent tests |
| 3 | Measure performance; optional profiling and optimisation | [Benchmarking](assignments/week3.md) | Repeatable measurements; retain 7/7 |
| 4 | Imbalance, OFI and short-term price prediction | [Research](assignments/week4.md) | Replay check and reproducible notebook |

Basic and Intermediate benchmark tracks are equally valid. Cancel Newest (Tier 3) is an optional challenge, not a mandatory milestone.

## Files you actually need

| File | When to use it |
|---|---|
| [lob/book.py](lob/book.py) | Weeks 1–2: implement your engine |
| [Design notes template](templates/design.md) | Weeks 1–2: explain your choices |
| [tests/test_book.py](tests/test_book.py) | Weeks 1–2: example unit tests; add your own |
| [bench.py](bench.py) | Week 3: benchmark |
| [Research notebook](notebooks/analysis_template.ipynb) | Week 4: analysis |
| [Report template](templates/report.md) | Week 4: final submission |

The supplied grader, router, CLI, types, events, and golden traces are course infrastructure. Do not edit `grade.py`, `lob/events.py`, `lob/types.py`, `lob/exchange.py`, `lob/cli.py` or `traces/`. The matching specification is independent of the C++ engine.

## Check your work

Run commands from the repository root.

```bash
python grade.py --tier 1       # Week 1: 3 traces
python grade.py --tier 2       # Week 2: 4 additional traces
python grade.py --only t1_basic
python grade.py --tier 1 -v   # detailed failure context
```

Tier 2 is not cumulative: run both mandatory tiers. Each trace checks every event and book state after each command. Commit incremental progress and submit your repository link at each weekly checkpoint. Ask your mentor or batch channel if stuck for more than 45 minutes.

<details>
<summary>Automatic GitHub Actions grading</summary>

The starter checks fixture integrity and expected TODO behaviour. Your own copy defaults to Tier 1. In Settings → Secrets and variables → Actions → Variables, set `WIDS_MILESTONE` to `2` for both mandatory tiers, or `3` to also run the optional challenge. You can also select the milestone manually in Actions. Optional Tier 3 failures do not fail the workflow.

The [active manifest](traces/manifest.json) lists nine fixtures: seven mandatory and two optional.

</details>

## Final submission

Your individual repository should include your engine, independent tests, design notes, benchmark results, reproducible research notebook and a concise [project report](templates/report.md) (or equivalent README sections).

Write your own code. Correctness, independent work, reproducibility and interpretation matter more than raw speed or predictive accuracy. Null research results are acceptable.

See the [completion criteria](docs/RUBRIC.md) for the full assessment requirements.

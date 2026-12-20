# run

Google Colab benchmark runner.

| Notebook | What it does | Open |
| :--- | :--- | :--- |
| `benchmark_smoke_test.ipynb` | Downloads BCI Competition IV-2b with MOABB and trains two standard motor imagery decoders, TS+LR with Riemannian re-centring (pyRiemann) and EEGNet (braindecode, GPU when available), on sessions 1–3 → 4–5 per subject; reports accuracy and run time | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/neuraldecoding/run/blob/main/benchmark_smoke_test.ipynb) |

The notebook checks that a Colab runtime can load public EEG data and train the decoders; its short, fixed settings are
not a benchmark result. Package versions are pinned in its install cell (MOABB 1.7.2, pyRiemann 0.12, braindecode
1.8.1). It was run end to end on a local machine before publication (three subjects, 100 EEGNet epochs).

**Checked on Colab** (Tesla T4, 20 Dec 2026, default settings): the TS+LR accuracies were identical to the local run to
two decimals, and the EEGNet accuracies differed by at most 0.4 points (GPU and CPU arithmetic differ, so a fixed seed
does not give bit-identical networks). EEGNet took 2.6–3.1 s per subject on the T4 after the first, CUDA-initialising
one (11.7 s), against about 12 s on a desktop CPU.

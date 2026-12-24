# Same Algorithms, Different Scientist

**Can a model get different credit for choosing from the same algorithms?**
Yes. Reordering or duplicating menu entries can change which behaviours a model
chooses and even change the sign of its advantage over a fixed baseline.
This does not establish a reliable reversal in model rankings.

This is the **2 October 2026 offline replay snapshot** for *Same Algorithms,
Different Scientist: Design Space Bias in AI Discovery* (AI4MetaScience,
NeurIPS 2026). It covers selected results, not every analysis in the revised
workshop paper. It contains no manuscript and is not an anonymous review package.

## What changed when only the order changed?

In the synthetic knapsack study, the same eight algorithms appeared in 24
orders. Both models changed their choices across all six problem families.

```text
Median distance from the original choice distribution (0 to 1)
Qwen2.5-0.5B-Instruct  ████████████                     0.291
Qwen2.5-1.5B-Instruct  ███████████████████████████████  0.771
```

Each value is the median across families of the within-family median total
variation distance across orders. Zero means identical choice probabilities;
one means no overlap. **A larger shift does not mean a better answer.**
See the [frozen values](data/expected_results.json) and
[knapsack check](src/replay_knapsack_transport.py).

## Quickstart

Use Python 3.11 or newer with a version supported by the pinned NumPy release.
From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
bash reproduce.sh
```

After dependency installation the checks run offline. No model downloads,
credentials or GPU are needed. The script verifies the manifest first, stops
on failure and writes JSON reports to `outputs/`. A successful run ends with
`All release checks passed.`

## Four replay suites

| Suite | What the check covers |
| --- | --- |
| [Sampled choices](src/replay_sampled_choices.py) | 8,088 scheduled records, including 31 unavailable responses; mean excess total variation about 0.367. |
| [Confirmatory choices](src/replay_confirmatory_choices.py) | 1,176 frozen distribution cells and 35 numerical checks. |
| [Prompt groups](src/replay_prompt_groups.py) | Shared prompts counted together rather than treating 12 landscapes as independent prompts. |
| [Synthetic knapsack](src/replay_knapsack_transport.py) | Eight distinct behaviours, 24 permutations, six families and six criteria. |

To check a single suite, run `python src/verify_manifest.py` first, then
`python` followed by its linked script path. The sampled **mean excess** is
not the paper's **median distance**. Equivalence is assessed on fixed probes,
not guaranteed for every input. The first three suites use archived records;
they do not recreate the underlying experiments.

The [default-duplication records](data/default_duplication/README.md) are
for inspection only. Both model sizes failed both frozen criteria on the
additional challenge. These results are not a fifth replay suite.

## Provenance and reuse

[Reproducibility contract](REPRODUCIBILITY.md) ·
[Data provenance and exclusions](DATA_PROVENANCE.md) ·
[File checksums](MANIFEST.sha256)

The existing [MIT license](LICENSE) covers the software and associated
documentation. Preserve the copyright and permission notices. Upstream
datasets, models and services retain their own terms. No additional rights
to data or third-party material are granted here.

# Per-sample results

One CSV file per run, named `<benchmark>_<method>.csv`. Each row is one benchmark sample, in the order the agent
saw it.

- `main/`: the main comparison of BoCE with the baseline agents.
- `ablation/`: full BoCE and its three ablations.

## Runs

| File | Model | Samples | Protocol |
|---|---|---|---|
| `main/dsbench_{boce,ace,memq,memp,memrl}.csv` | deepseek-v4-flash | 466 (140 train + 326 online) | pretrain + online |
| `main/dsbench_dccu.csv` | deepseek-v4-flash | 466 online | online only |
| `main/infiagent_{boce,memq,memp,memrl}.csv` | qwen4-35b-a3b | 257 online | online only |
| `ablation/dsbench_boce_{full,no_loop,no_struct_score,no_adaboost}.csv` | qwen3.7-flash | 240 (140 train + 100 online) | pretrain + online |

**Protocols:**
- **pretrain + online:** the agent first learns *with* ground truth on the first 30% of the fixed sample order
  (`phase = train`). It then answers the rest *without* labels (`phase = online`) and keeps learning from its own
  evaluation.
- **online only:** every sample is in the `online` phase, and the agent starts with empty memory.
- **Sample order:** every run of a benchmark uses the same fixed order (seed 42), so files can be compared row by row
  on `phase` and `position`.

**Ablations** (same settings as `full` except the removed component):
- `no_loop`: the Planner plans once and the whole plan runs as a single script, with no replanning.
- `no_struct_score`: the Reflector outputs the satisfaction score directly, instead of a structured evaluation scored
  in code.
- `no_adaboost`: one notebook version (m = 1), and the weight update uses a constant step c = 1.3941 instead of |α|.

The ablation runs cover the first 240 of the 466 DSBench tasks.

## Columns

| Column | Meaning |
|---|---|
| `phase` | `train` (pretraining, ground truth given to the agent's memory update) or `online` (no labels) |
| `position` | place of the sample within its phase (1 = first) |
| `sample_id` | the benchmark's ID of the question (InfiAgent-DABench) or task (DSBench) |
| `status` | `ok`, or `error` if the sample failed before an answer was produced (scored wrong) |
| `correct` | `True` / `False`, from the benchmark's scorer or judge |
| `prediction` | the agent's final answer: first 300 characters, line breaks written as ` / ` |
| `gold` | the reference answer |
| `input_tokens`, `output_tokens`, `reasoning_tokens` | tokens of all the agent's LLM calls for this sample, memory update included (judge calls excluded); reasoning tokens are part of the output tokens |
| `adaptation_s` | seconds spent updating memory after the answer (empty if no update ran) |
| `memory_size` | memory size after this sample, in the agent's own unit (below) |
| `time` | UTC time at which the sample finished |

`memory_size` units:
- **BoCE:** strategies in the planner and generator notebooks.
- **ACE:** playbook bullets.
- **DC-Cu:** characters of the cheatsheet.
- **MemQ, MemP, MemRL:** stored memories.

## Reading the results

- **Accuracy** of a run = share of rows with `correct = True`. To compare methods on unlabeled performance, take
  `phase = online` rows only.
- **Learning curve:** cumulative accuracy over `position` within the `online` phase.
- **Cost profile:** `input_tokens`, `output_tokens` and `adaptation_s` per sample, or their means.

| File | Online accuracy (%) |
|---|---|
| `main/dsbench_boce.csv` | 70.6 |
| `main/dsbench_memrl.csv` | 69.3 |
| `main/dsbench_memq.csv` | 66.6 |
| `main/dsbench_memp.csv` | 64.1 |
| `main/dsbench_ace.csv` | 62.0 |
| `main/dsbench_dccu.csv` | 58.6 |
| `main/infiagent_boce.csv` | 86.0 |
| `main/infiagent_memp.csv` | 72.8 |
| `main/infiagent_memq.csv` | 65.4 |
| `main/infiagent_memrl.csv` | 63.4 |
| `ablation/dsbench_boce_full.csv` | 63.0 |
| `ablation/dsbench_boce_no_loop.csv` | 58.0 |
| `ablation/dsbench_boce_no_struct_score.csv` | 58.0 |
| `ablation/dsbench_boce_no_adaboost.csv` | 53.0 |
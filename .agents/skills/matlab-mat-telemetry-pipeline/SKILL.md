---
name: matlab-mat-telemetry-pipeline
description: "MATLAB .mat Test-Bench Telemetry Pipeline. Use when the user asks to automate matlab .mat test-bench telemetry pipeline, run matlab simulink workflows (scipy.io.loadmat, h5py, matlab.engine), or generate validated engineering outputs (telemetry_summary.json, resampled_signals.csv)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: matlab_simulink
  author: hmp30072003-byte
  version: "1.0.0"
---

# MATLAB .mat Test-Bench Telemetry Pipeline

## Purpose
Hardware-in-the-loop .mat recordings have inconsistent struct nesting, uneven timestamps, and NaN dropouts that break downstream ML and regression scripts.

## Engineering Context
Inspects MAT-file schemas, resamples time-series signals uniformly, computes RMS/crest/THD metrics, and exports Parquet/CSV/JSON summaries.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `process_mat_telemetry.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/process_mat_telemetry.py`

| Flag | Description |
| --- | --- |
| `--input` | CLI parameter for `process_mat_telemetry.py` |
| `--sample-rate` | CLI parameter for `process_mat_telemetry.py` |
| `--channels` | CLI parameter for `process_mat_telemetry.py` |
| `--dry-run` | CLI parameter for `process_mat_telemetry.py` |
| `--output` | CLI parameter for `process_mat_telemetry.py` |

Example invocation:
```bash
python .agents/skills/matlab-mat-telemetry-pipeline/scripts/process_mat_telemetry.py --input .agents/skills/matlab-mat-telemetry-pipeline/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `telemetry_summary.json`
- `resampled_signals.csv`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.

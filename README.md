# MATLAB .mat Test-Bench Telemetry Pipeline

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**MATLAB SIMULINK** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Hardware-in-the-loop .mat recordings have inconsistent struct nesting, uneven timestamps, and NaN dropouts that break downstream ML and regression scripts.

## Engineering Context
Inspects MAT-file schemas, resamples time-series signals uniformly, computes RMS/crest/THD metrics, and exports Parquet/CSV/JSON summaries.

Key integrated APIs and concepts:
- `scipy.io.loadmat`
- `h5py`
- `matlab.engine`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/matlab-mat-telemetry-pipeline/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/process_mat_telemetry.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (scipy.io.loadmat, h5py)"]
    M --> O["Structured Artifacts (telemetry_summary.json, resampled_signals.csv)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/matlab-mat-telemetry-pipeline` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/matlab-mat-telemetry-pipeline ~/.gemini/antigravity/skills/matlab-mat-telemetry-pipeline
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/matlab-mat-telemetry-pipeline .claude/skills/matlab-mat-telemetry-pipeline
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/matlab-mat-telemetry-pipeline ~/.codex/skills/matlab-mat-telemetry-pipeline
```

## Usage Example

```bash
python .agents/skills/matlab-mat-telemetry-pipeline/scripts/process_mat_telemetry.py --input .agents/skills/matlab-mat-telemetry-pipeline/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/matlab-mat-telemetry-pipeline/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/matlab-mat-telemetry-pipeline/scripts/process_mat_telemetry.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/matlab-mat-telemetry-pipeline/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/matlab-mat-telemetry-pipeline/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).

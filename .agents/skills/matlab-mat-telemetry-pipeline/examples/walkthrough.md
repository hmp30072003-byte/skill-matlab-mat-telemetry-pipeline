# Prompt Walkthrough: MATLAB .mat Test-Bench Telemetry Pipeline

## Example User Prompt
> "Use `matlab-mat-telemetry-pipeline` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `matlab-mat-telemetry-pipeline` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/matlab-mat-telemetry-pipeline/scripts/process_mat_telemetry.py --input .agents/skills/matlab-mat-telemetry-pipeline/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.

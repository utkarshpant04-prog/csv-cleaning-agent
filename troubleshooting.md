# Troubleshooting

## Quick reference

| Symptom | Cause | Resolution |
| --- | --- | --- |
| No run starts after 5 minutes | The workflow is inactive, or the file was edited rather than newly added. | Activate the workflow, then re-upload the file as a new file. |
| No run starts, and the workflow is active | The file's Drive ID is already in `processed_files`. | Delete that row from the data table, or upload a fresh copy of the file. |
| `CSV has fewer than 2 lines` | The file is empty or contains only a header row. | Upload a file with at least one data row. |
| `Your code must return a string (the cleaned CSV). Got: object` | The agent's cleaning code returned an array or object. The agent retries automatically, up to twice. | If all retries fail, re-upload the file. Persistent failures usually indicate a malformed source file. |
| `Row count mismatch: expected 500, got 498` | Cleaning dropped rows, or duplicates were removed. | See [Row count mismatch after removing duplicates](#row-count-mismatch-after-removing-duplicates). |
| `First column must be row_id, got: <name>` | The cleaning code didn't add the identifier column. The agent revises once and re-runs. | If it persists, check the source file for a column already named `row_id`. |
| `Column <name> has mixed types` | A column contains both numbers and text after cleaning — often a stray unit or annotation. | Inspect that column in the source file and remove or relocate the non-numeric entries. |
| Output file contains Markdown code fences | The agent wrapped its response in backticks. | The **Convert to Binary** node strips standard fences. If they survive, remove them manually and check the agent's raw output in the execution log. |
| Run fails at **Read as Raw Text** | The uploaded file isn't a UTF-8 CSV. | Re-export the source as CSV with UTF-8 encoding. |
| Every cleaned file triggers another run | Input and output folders are the same. | Point **Upload Cleaned File** at a separate folder. |

## Row count mismatch after removing duplicates

`validate_data` compares the cleaned row count against the original row count, but the agent is also instructed to remove exact duplicate rows. When a dataset contains duplicates, both behaviors are correct and the validator reports a mismatch anyway.

**How to tell the difference:**

1. Open the execution log and find the `validate_data` output.
2. Check whether the reported gap matches the number of duplicates in the source file.
3. If it does, the run is healthy. If the gap is larger, cleaning dropped rows unintentionally — check the source for rows with inconsistent column counts.

The agent revises its code once when validation fails, so a duplicate-driven mismatch costs one extra iteration but doesn't block the run.

## Diagnosing a failed run

1. In n8n, open **Executions** and select the failed run. The node where execution stopped is highlighted in red.
2. If the failure is in **AI Agent**, open the node and read the tool call history in order. Each `execute_cleaning_code` call returns either a success payload or the exact JavaScript error, so you can see what the agent tried and why it failed.
3. If the agent hit its 8-iteration cap without producing output, the source file is usually the problem — inconsistent column counts and unescaped quotes are the most common causes.
4. Fix the source file and upload it as a new file. Editing the existing file doesn't trigger a run.

## Getting a clean baseline

If you're unsure whether a failure is your data or your setup, run `messy-sales-sample.csv` through the workflow and compare the output to `messy-sales-sample_cleaned.csv`. A matching result confirms credentials, folders, and the data table are all configured correctly.

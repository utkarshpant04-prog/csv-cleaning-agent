# CSV Cleaning Agent

An n8n workflow that watches a Google Drive folder, cleans any CSV dropped into it, and uploads an analysis-ready copy to a second folder. No chat, no dashboard, no manual step — you move a file, and a clean version appears.

Built with n8n, Claude Sonnet 4.6, and the Google Drive API.

## Why this exists

Most CSV cleaning is the same eight or ten fixes applied over and over: currency symbols in numeric columns, percentages stored as text, five different spellings of "missing," footnote markers glued to values, headers with spaces and punctuation. Scripting those fixes takes ten minutes per dataset and breaks the moment a column shifts.

This workflow hands the problem to an AI agent that inspects the dataset first, writes JavaScript to clean it, runs that code, and validates the output before finishing. The agent adapts to the file's actual shape rather than assuming a fixed schema.

## How it works

1. **Google Drive Trigger** polls the input folder every 5 minutes for new files.
2. **Skip If Already Processed** checks the file's Drive ID against a `processed_files` data table and stops if it's a repeat.
3. **Download File** and **Read as Raw Text** pull the CSV into memory as UTF-8 text.
4. **AI Agent** (Claude Sonnet 4.6) runs a profile → clean → validate loop with three tools:
   - `profile_data` — returns schema, inferred types, null counts, and 10 sample rows.
   - `execute_cleaning_code` — runs JavaScript the agent writes, returning the result or the exact error.
   - `validate_data` — checks the cleaned output against the original and returns pass/fail metrics.
5. **Convert to Binary** and **Upload Cleaned File** write `<original-name>_cleaned.csv` to the output folder.
6. **Mark as Processed** logs the file ID, name, timestamp, and status.

The agent gets a maximum of 8 iterations: up to 2 retries on a code error, and 1 revision if validation flags an issue.

### Design decision: the agent writes code, it doesn't edit data

The agent never touches values directly. It writes deterministic JavaScript, and the tool executes it. That means every transformation is reproducible, inspectable in the execution log, and impossible to hallucinate a value into — the model can produce bad code, but bad code fails loudly instead of silently altering three cells.

## What it does to your data

| Transformation | Before | After |
| --- | --- | --- |
| Add row identifier | *(none)* | `row_id` as first column, numbered from 1 |
| Normalize headers | `Total Revenue ($)` | `total_revenue` |
| Strip currency and separators | `$1,240,500` | `1240500` |
| Convert percentages | `45%` in `Growth` | `0.45` in `growth_pct` |
| Standardize null sentinels | `NA`, `null`, `-`, `#N/A`, `?` | *(empty cell)* |
| Extract footnote markers | `18.4 [1]` | `18.4`, plus `[1]` in `<column>_footnote` |
| Split year ranges | `2023–2024` | `2023` and `2024` in two integer columns |
| Remove exact duplicates | Two identical rows | One row |

See the two sample CSVs in this repo for a messy input and its cleaned output.

It does **not** impute missing values, drop outliers, delete footnotes, or modify your original file.

## Quick start

Requires an n8n instance, a Google account, and an Anthropic API key.

1. Import [`csv-cleaning-agent.json`](csv-cleaning-agent.json) into n8n.
2. Follow [Set Up the CSV Cleaning Agent](setup.md) to create the folders, data table, and credentials.
3. Drop a CSV into your input folder and wait for the next poll.

The workflow JSON ships with placeholder values (`REPLACE_WITH_INPUT_FOLDER_ID`, `REPLACE_WITH_CREDENTIAL_ID`) rather than working IDs. Setup walks through replacing them.

## Documentation

| Doc | What it covers |
| --- | --- |
| [About the CSV Cleaning Agent](about.md) | What it does, what it deliberately doesn't do, limitations |
| [Set Up the CSV Cleaning Agent](setup.md) | One-time folder, data table, and credential setup |
| [Clean a Dataset](clean-a-dataset.md) | Running a file through and verifying the result |
| [CSV Cleaning Reference](reference-transformations.md) | Every transformation rule, with examples |
| [Troubleshooting](troubleshooting.md) | Error messages, causes, and fixes |

## Repository contents

| File | What it is |
| --- | --- |
| `csv-cleaning-agent.json` | The importable n8n workflow, with credentials stripped |
| `about.md`, `setup.md`, `clean-a-dataset.md`, `reference-transformations.md`, `troubleshooting.md` | Documentation |
| `messy-sales-sample.csv`, `messy-sales-sample_cleaned.csv` | A messy dataset and its cleaned output |

## Limitations

- CSV input only. Other file types in the watched folder cause the run to fail.
- The trigger fires on file *creation*, not modification.
- Files above roughly 5,000 rows may exceed the model's 16,000-token output budget.
- Polling means up to 5 minutes of latency before a run starts.

## License

MIT — see [LICENSE](LICENSE).

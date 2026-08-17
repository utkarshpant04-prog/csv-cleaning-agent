# About the CSV Cleaning Agent

The CSV Cleaning Agent is an automation that turns raw CSV exports into analysis-ready datasets without manual intervention. Drop a CSV into a watched Google Drive folder, and a cleaned copy appears in a second folder a few minutes later.

The agent monitors the **Data Uncleaned** folder and checks for new files every 5 minutes. When it finds one, it downloads the file, reads it as raw text, and hands it to an AI agent running Claude Sonnet 4.6. The agent doesn't edit values directly. Instead, it profiles the dataset, writes JavaScript to clean it, runs that code, and validates the result against the original — retrying if the code fails or validation flags a problem. The cleaned file is uploaded to the **Data cleaned** folder with `_cleaned` appended to the original filename.

Each processed file is recorded in a data table called `processed_files`, so the same file is never cleaned twice.

## The cleaning loop

The agent works in three phases, backed by three tools.

| Phase | Tool | What happens |
| --- | --- | --- |
| Profile | `profile_data` | Returns column names, inferred types, null counts, distinct counts, and up to 10 sample rows. |
| Clean | `execute_cleaning_code` | Runs JavaScript the agent writes against the full dataset. Returns the cleaned CSV or the exact error message. |
| Validate | `validate_data` | Compares the output to the original: row counts, per-column null rates, type consistency, duplicates. Returns pass/fail. |

If cleaning code throws an error, the agent fixes it and retries, up to twice. If validation reports issues, the agent revises its code once and re-runs. The whole loop is capped at 8 iterations.

## What the agent doesn't do

The agent is built to preserve information, not to make judgment calls on your behalf.

- It never imputes missing values. Null-like entries become empty cells, not guesses.
- It never removes outliers or drops rows for being unusual. Only exact duplicate rows are removed.
- It never deletes footnote markers. It moves them into a separate column so the annotation survives.
- It never modifies or deletes your original file.

## Limitations

- CSV input only. Other file types placed in the watched folder cause the run to fail.
- The trigger fires on file *creation*. Editing a file that's already in the folder doesn't start a new run.
- Very large files may exceed the model's 16,000-token output budget. Files under roughly 5,000 rows are a safe working range.
- Polling introduces up to 5 minutes of latency between upload and processing.

## Next steps

- [Set Up the CSV Cleaning Agent](setup.md)
- [Clean a Dataset](clean-a-dataset.md)

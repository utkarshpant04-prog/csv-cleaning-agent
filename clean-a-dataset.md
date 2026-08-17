# Clean a Dataset

Run a CSV file through the agent and verify the output.

## Prerequisites

- Setup is complete. See [Set Up the CSV Cleaning Agent](setup.md).
- The workflow is **Active**. An inactive workflow doesn't poll, and files added while it's off aren't picked up retroactively.

## Steps

1. Upload a `.csv` file to the **Data Uncleaned** folder.
2. Wait for the next poll. A run starts within 5 minutes.
3. Open the **Data cleaned** folder and look for a file named after your original with `_cleaned` appended. For example, `q3_sales.csv` produces `q3_sales_cleaned.csv`.

## Results

The cleaned file contains a `row_id` column as its first column, snake_case headers, and the transformations listed in the [CSV Cleaning Reference](reference-transformations.md). Row order matches the original.

## Verify the run

1. In n8n, open the workflow's **Executions** tab and select the most recent run.
2. Open the **AI Agent** node and review the `validate_data` tool output. It reports:
   - Final row count and column count
   - Per-column null counts and null percentages
   - Any issues found, such as mixed types or duplicate rows
   - A `passed` flag
3. Check the **Mark as Processed** node to confirm the file was logged with `status: completed`.

If the cleaned file is missing or the run failed, see [Troubleshooting](troubleshooting.md).

## Re-run a file

The agent skips any file whose Drive ID already appears in `processed_files`. To clean a file a second time, either delete its row from the data table or upload a fresh copy, which Drive assigns a new ID.

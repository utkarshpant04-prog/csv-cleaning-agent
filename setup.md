# Set Up the CSV Cleaning Agent

Complete this setup once, before processing your first dataset.

## Prerequisites

- An n8n instance, self-hosted or cloud.
- A Google account with Drive access.
- An Anthropic API key.

## Create the Drive folders

1. In Google Drive, create a folder for incoming files. This documentation uses **Data Uncleaned**.
2. Create a second folder for output. This documentation uses **Data cleaned**.

Keep the two folders separate. Pointing input and output at the same folder causes each cleaned file to trigger another run.

## Create the tracking table

1. In n8n, go to **Data Tables** and create a table named `processed_files`.
2. Add four columns:

   | Column | Type |
   | --- | --- |
   | `file_id` | string |
   | `file_name` | string |
   | `processed_at` | date |
   | `status` | string |

The workflow reads this table before downloading a file and writes to it after a successful upload.

## Add credentials

1. Add a **Google Drive OAuth2** credential and grant it access to both folders.
2. Add an **Anthropic** credential using your API key.

## Import and configure the workflow

1. Import `csv-cleaning-agent.json`.
2. Open the **Google Drive Trigger** node and set **Folder to Watch** to your input folder, replacing `REPLACE_WITH_INPUT_FOLDER_ID`.
3. Open the **Upload Cleaned File** node and set **Folder** to your output folder, replacing `REPLACE_WITH_OUTPUT_FOLDER_ID`.
4. In the **Google Drive Trigger**, **Download File**, and **Upload Cleaned File** nodes, select your Google Drive credential.
5. In the **Anthropic Chat Model** node, select your Anthropic credential.
6. Confirm that **Skip If Already Processed** and **Mark as Processed** both point to `processed_files`.
7. Toggle the workflow to **Active**.

## Results

The trigger begins polling every 5 minutes. To change the interval, adjust **Poll Times** in the **Google Drive Trigger** node.

To confirm setup, run [Clean a Dataset](clean-a-dataset.md) with `messy-sales-sample.csv` and compare your output to `messy-sales-sample_cleaned.csv`.

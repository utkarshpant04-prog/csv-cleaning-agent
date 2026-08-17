# CSV Cleaning Reference

The agent applies these transformations to every dataset. Values that don't match any rule pass through unchanged.

## Transformations

| Transformation | Before | After |
| --- | --- | --- |
| Add row identifier | *(no ID column)* | `row_id` as first column, numbered from 1 |
| Normalize headers | `Total Revenue ($)` | `total_revenue` |
| Strip currency and separators | `$1,240,500` | `1240500` |
| Convert percentages | `45%` in `Growth` | `0.45` in `growth_pct` |
| Standardize null sentinels | `NA`, `N/A`, `n/a`, `null`, `NULL`, `None`, `-`, `--`, `#N/A`, `NaN`, `?` | *(empty cell)* |
| Extract footnote markers | `18.4 [1]` | `18.4` in the source column, `[1]` in `<column>_footnote` |
| Split year ranges | `2023–2024` | `2023` in `<column>_start_year`, `2024` in `<column>_end_year` |
| Remove exact duplicates | Two byte-identical rows | One row |

Row order is always preserved. Values are never fabricated or imputed.

## Header normalization

Headers are converted to snake_case: lowercased, trimmed, with spaces and punctuation replaced by underscores and repeated underscores collapsed.

| Original header | Normalized |
| --- | --- |
| `Total Revenue ($)` | `total_revenue` |
| `Units Sold` | `units_sold` |
| `Lead Rep` | `lead_rep` |
| `Fiscal Year` | `fiscal_year` |

Columns created by a transformation take the normalized parent name plus a suffix: `_pct`, `_footnote`, `_start_year`, `_end_year`.

## Worked example

Input (`messy-sales-sample.csv`), first four rows:

```csv
Region,Total Revenue ($),Growth,Units Sold,Fiscal Year,Lead Rep
Northeast,"$1,240,500",45%,3200,2023–2024,A. Chen
South,"$1,105,250 [1]",N/A,3010,2023–2024,M. Diaz
West,"$2,410,000",-3%,5140,2023–2024,K. Osei
```

Output (`messy-sales-sample_cleaned.csv`), same rows:

```csv
row_id,region,total_revenue,total_revenue_footnote,growth_pct,units_sold,fiscal_year_start_year,fiscal_year_end_year,lead_rep
1,Northeast,1240500,,0.45,3200,2023,2024,A. Chen
3,South,1105250,[1],,3010,2023,2024,M. Diaz
4,West,2410000,,-0.03,5140,2023,2024,K. Osei
```

Note three behaviors in the `South` row:

- The footnote marker `[1]` moves to `total_revenue_footnote` instead of being deleted, and `total_revenue` becomes a clean number.
- `N/A` in `Growth` becomes an empty cell in `growth_pct`. The agent doesn't substitute zero.
- The single `Fiscal Year` column becomes two integer columns.

Negative percentages keep their sign: `-3%` becomes `-0.03`.

## Validation checks

After cleaning, `validate_data` runs these checks and returns `passed: true` only if all of them clear.

| Check | Fails when |
| --- | --- |
| Row count | Cleaned row count differs from the original count |
| Row identifier | The first column isn't named `row_id` |
| Type consistency | A column mixes numeric and non-numeric values |
| Duplicates | Exact duplicate rows remain in the output |

The row count check compares against the *original* count, so removing duplicates is reported as a mismatch even though it's correct behavior. See [Troubleshooting](troubleshooting.md#row-count-mismatch-after-removing-duplicates).

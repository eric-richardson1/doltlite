# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-29 20:03 UTC
>
> Commit: [`3dd9504feb5c1d0b4595f4dfd923c94d30ab2534`](https://github.com/dolthub/doltlite/commit/3dd9504feb5c1d0b4595f4dfd923c94d30ab2534)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/eric-richardson1/doltlite/actions/runs/46293536902)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.21s | 9.36s | 1.1× | 1.1% | **PASS** |
| Writes | 1.57s | 2.50s | 1.6× | 0.8% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.92s | 9.47s | 1.1× | 1.1% | **PASS** |
| Writes | 3.25s | 3.52s | 1.1× | 1.7% | **PASS** |
| Autocommit writes | 467.84ms | 1.61s | 3.4× | 5.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 5.5× and 5.0× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.82s | 2.12s | 1.2× | 1.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.13s | 2.41s | 1.1× | 0.8% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.34s | 2.52s | 1.1× | 2.4% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.92s | 2.30s | 1.2× | 1.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 275.02ms | 470.91ms | 1.7× | 0.8% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 449.21ms | 708.25ms | 1.6× | 0.6% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 476.05ms | 731.68ms | 1.5× | 2.7% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 365.03ms | 586.36ms | 1.6× | 0.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.90s | 2.10s | 1.1× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.36s | 2.46s | 1.0× | 0.7% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.59s | 2.60s | 1.0× | 2.5% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.07s | 2.32s | 1.1× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 348.96ms | 505.95ms | 1.4× | 1.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.26s | 1.18s | 0.9× | 2.1% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.18s | 1.20s | 1.0× | 4.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 455.03ms | 647.20ms | 1.4× | 1.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.87s | 2.11s | 1.1× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.21s | 2.47s | 1.1× | 0.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.47s | 2.61s | 1.1× | 2.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.99s | 2.32s | 1.2× | 1.2% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 77.39ms | 302.65ms | 3.9× | 5.0% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 151.47ms | 483.62ms | 3.2× | 5.2% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 159.92ms | 521.77ms | 3.3× | 7.0% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 79.06ms | 299.49ms | 3.8× | 4.9% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.95ms | 19.20ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 7.98ms | 9.09ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 7.48ms | 8.56ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 1.98ms | 2.23ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.63ms | 2.96ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.76ms | 3.92ms | 1.4× | 1.6% | PASS |
| mem_reads | `select_random_points` | 8.84ms | 10.06ms | 1.1× | 1.7% | PASS |
| mem_reads | `select_random_ranges` | 3.13ms | 3.44ms | 1.1× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 4.66ms | 6.73ms | 1.4× | 0.4% | PASS |
| mem_reads | `groupby_scan` | 21.54ms | 24.87ms | 1.2× | 0.5% | PASS |
| mem_reads | `index_join` | 4.19ms | 6.54ms | 1.6× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 2.34ms | 4.34ms | 1.9× | 3.4% | PASS |
| mem_reads | `types_table_scan` | 782.65ms | 909.49ms | 1.2× | 0.7% | PASS |
| mem_reads | `table_scan` | 883.57ms | 1.02s | 1.2× | 3.0% | PASS |
| mem_reads | `oltp_read_only` | 74.91ms | 86.48ms | 1.2× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 101.39ms | 170.05ms | 1.7× | 0.3% | PASS |
| mem_writes | `oltp_insert` | 9.28ms | 16.14ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 35.00ms | 67.15ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 22.56ms | 39.96ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 30.70ms | 49.81ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 15.04ms | 31.17ms | 2.1× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 16.25ms | 22.99ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 44.79ms | 73.66ms | 1.6× | 0.7% | PASS |
| file_reads | `oltp_point_select` | 37.53ms | 24.02ms | 0.6× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 10.18ms | 9.77ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 9.57ms | 9.13ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.21ms | 2.30ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 2.85ms | 3.04ms | 1.1× | 2.4% | PASS |
| file_reads | `oltp_index_scan` | 5.04ms | 4.48ms | 0.9× | 1.5% | PASS |
| file_reads | `select_random_points` | 11.06ms | 10.70ms | 1.0× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 5.32ms | 3.95ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 7.00ms | 7.26ms | 1.0× | 1.1% | PASS |
| file_reads | `groupby_scan` | 22.34ms | 25.04ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 5.44ms | 6.58ms | 1.2× | 1.6% | PASS |
| file_reads | `index_join_scan` | 2.67ms | 4.53ms | 1.7× | 2.0% | PASS |
| file_reads | `types_table_scan` | 786.89ms | 892.79ms | 1.1× | 0.4% | PASS |
| file_reads | `table_scan` | 894.13ms | 1.00s | 1.1× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 99.56ms | 90.05ms | 0.9× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 110.89ms | 179.77ms | 1.6× | 0.7% | PASS |
| file_writes | `oltp_insert` | 12.60ms | 18.30ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 47.80ms | 71.54ms | 1.5× | 1.7% | PASS |
| file_writes | `oltp_update_non_index` | 32.61ms | 43.08ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 39.80ms | 55.08ms | 1.4× | 0.9% | PASS |
| file_writes | `oltp_write_only` | 25.27ms | 34.31ms | 1.4× | 1.1% | PASS |
| file_writes | `types_delete_insert` | 23.53ms | 27.16ms | 1.2× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 56.45ms | 76.70ms | 1.4× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 22.69ms | 23.97ms | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 9.13ms | 9.81ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 8.60ms | 9.26ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_order_range` | 2.12ms | 2.33ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.80ms | 3.07ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_index_scan` | 3.71ms | 4.52ms | 1.2× | 2.6% | PASS |
| ac_reads | `select_random_points` | 10.04ms | 10.81ms | 1.1× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 3.94ms | 4.01ms | 1.0× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 5.58ms | 7.32ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 22.16ms | 25.14ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 4.81ms | 6.82ms | 1.4× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 2.61ms | 4.54ms | 1.7× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 789.12ms | 898.25ms | 1.1× | 0.3% | PASS |
| ac_reads | `table_scan` | 898.66ms | 1.00s | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 80.72ms | 90.79ms | 1.1× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.48ms | 30.49ms | 3.6× | 3.4% | PASS |
| ac_writes | `oltp_insert_ac` | 9.54ms | 36.83ms | 3.9× | 5.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.64ms | 45.08ms | 4.2× | 5.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.76ms | 34.27ms | 3.9× | 5.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.69ms | 40.07ms | 4.1× | 4.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.62ms | 38.66ms | 4.0× | 5.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.55ms | 34.54ms | 4.0× | 4.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.11ms | 42.71ms | 3.5× | 3.4% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.32ms | 29.03ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 13.97ms | 12.58ms | 0.9× | 0.7% | PASS |
| mem_reads | `oltp_sum_range` | 12.15ms | 11.94ms | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_order_range` | 2.75ms | 2.77ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.52ms | 3.59ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.11ms | 5.05ms | 1.6× | 0.9% | PASS |
| mem_reads | `select_random_points` | 17.31ms | 17.17ms | 1.0× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 5.26ms | 5.04ms | 1.0× | 0.7% | PASS |
| mem_reads | `covering_index_scan` | 5.91ms | 8.04ms | 1.4× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 28.84ms | 29.63ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 8.75ms | 8.17ms | 0.9× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 3.12ms | 5.58ms | 1.8× | 1.0% | PASS |
| mem_reads | `types_table_scan` | 888.84ms | 1.04s | 1.2× | 0.4% | PASS |
| mem_reads | `table_scan` | 1.00s | 1.12s | 1.1× | 0.3% | PASS |
| mem_reads | `oltp_read_only` | 106.95ms | 110.78ms | 1.0× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.02ms | 259.13ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 13.64ms | 26.48ms | 1.9× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 51.24ms | 105.05ms | 2.1× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 37.88ms | 59.38ms | 1.6× | 0.6% | PASS |
| mem_writes | `oltp_delete_insert` | 42.48ms | 76.69ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 22.14ms | 39.97ms | 1.8× | 0.5% | PASS |
| mem_writes | `types_delete_insert` | 29.80ms | 42.72ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 73.01ms | 98.84ms | 1.4× | 0.5% | PASS |
| file_reads | `oltp_point_select` | 96.43ms | 45.65ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 21.84ms | 14.30ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 19.86ms | 13.73ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 3.64ms | 3.01ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 4.40ms | 3.81ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.27ms | 6.91ms | 0.7× | 0.7% | PASS |
| file_reads | `select_random_points` | 25.06ms | 18.98ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 12.54ms | 6.85ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 13.23ms | 9.85ms | 0.7× | 0.7% | PASS |
| file_reads | `groupby_scan` | 29.83ms | 29.89ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 13.18ms | 9.21ms | 0.7× | 0.8% | PASS |
| file_reads | `index_join_scan` | 4.04ms | 5.72ms | 1.4× | 1.5% | PASS |
| file_reads | `types_table_scan` | 890.36ms | 1.04s | 1.2× | 0.3% | PASS |
| file_reads | `table_scan` | 1.01s | 1.13s | 1.1× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 208.05ms | 134.85ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 262.19ms | 335.80ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_insert` | 33.70ms | 48.16ms | 1.4× | 4.2% | PASS |
| file_writes | `oltp_update_index` | 175.53ms | 189.24ms | 1.1× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 151.15ms | 120.10ms | 0.8× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 187.84ms | 147.49ms | 0.8× | 1.9% | PASS |
| file_writes | `oltp_write_only` | 125.11ms | 94.47ms | 0.8× | 2.3% | PASS |
| file_writes | `types_delete_insert` | 149.59ms | 86.55ms | 0.6× | 5.0% | PASS |
| file_writes | `oltp_read_write` | 177.10ms | 153.85ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 48.83ms | 45.64ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 17.20ms | 14.36ms | 0.8× | 0.8% | PASS |
| ac_reads | `oltp_sum_range` | 15.22ms | 13.72ms | 0.9× | 0.5% | PASS |
| ac_reads | `oltp_order_range` | 3.22ms | 3.03ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.95ms | 3.82ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.68ms | 6.90ms | 1.2× | 0.7% | PASS |
| ac_reads | `select_random_points` | 20.39ms | 19.02ms | 0.9× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 7.93ms | 6.87ms | 0.9× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 8.54ms | 9.87ms | 1.2× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 29.41ms | 29.87ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 10.86ms | 9.22ms | 0.8× | 1.0% | PASS |
| ac_reads | `index_join_scan` | 3.59ms | 5.70ms | 1.6× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 888.22ms | 1.04s | 1.2× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.01s | 1.13s | 1.1× | 0.3% | PASS |
| ac_reads | `oltp_read_only` | 138.98ms | 134.83ms | 1.0× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.14ms | 49.14ms | 2.9× | 5.1% | PASS |
| ac_writes | `oltp_insert_ac` | 19.35ms | 58.15ms | 3.0× | 5.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.73ms | 70.73ms | 3.6× | 5.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.11ms | 55.03ms | 3.4× | 6.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.01ms | 65.41ms | 3.4× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.02ms | 63.22ms | 3.3× | 5.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.17ms | 54.38ms | 3.2× | 4.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.93ms | 67.56ms | 2.8× | 4.4% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.61ms | 28.81ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 14.26ms | 12.50ms | 0.9× | 4.9% | PASS |
| mem_reads | `oltp_sum_range` | 12.68ms | 11.78ms | 0.9× | 3.7% | PASS |
| mem_reads | `oltp_order_range` | 2.83ms | 2.82ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.63ms | 3.64ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.30ms | 5.32ms | 1.6× | 2.2% | PASS |
| mem_reads | `select_random_points` | 19.28ms | 17.59ms | 0.9× | 6.3% | PASS |
| mem_reads | `select_random_ranges` | 5.60ms | 5.13ms | 0.9× | 2.4% | PASS |
| mem_reads | `covering_index_scan` | 5.91ms | 8.20ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 29.46ms | 29.74ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 9.48ms | 8.84ms | 0.9× | 3.7% | PASS |
| mem_reads | `index_join_scan` | 3.29ms | 5.75ms | 1.8× | 4.7% | PASS |
| mem_reads | `types_table_scan` | 956.14ms | 1.09s | 1.1× | 3.4% | PASS |
| mem_reads | `table_scan` | 1.13s | 1.18s | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_read_only` | 118.97ms | 114.75ms | 1.0× | 2.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 177.49ms | 261.78ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 14.20ms | 27.84ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_index` | 55.78ms | 108.78ms | 2.0× | 3.1% | PASS |
| mem_writes | `oltp_update_non_index` | 43.54ms | 61.83ms | 1.4× | 2.8% | PASS |
| mem_writes | `oltp_delete_insert` | 44.77ms | 80.47ms | 1.8× | 2.1% | PASS |
| mem_writes | `oltp_write_only` | 24.73ms | 42.72ms | 1.7× | 2.7% | PASS |
| mem_writes | `types_delete_insert` | 32.18ms | 44.69ms | 1.4× | 3.4% | PASS |
| mem_writes | `oltp_read_write` | 83.36ms | 103.57ms | 1.2× | 4.5% | PASS |
| file_reads | `oltp_point_select` | 99.03ms | 46.52ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 22.93ms | 14.72ms | 0.6× | 2.5% | PASS |
| file_reads | `oltp_sum_range` | 21.09ms | 14.02ms | 0.7× | 2.7% | PASS |
| file_reads | `oltp_order_range` | 3.70ms | 3.07ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.48ms | 3.85ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.51ms | 7.03ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_points` | 27.17ms | 19.49ms | 0.7× | 3.2% | PASS |
| file_reads | `select_random_ranges` | 12.74ms | 6.92ms | 0.5× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 13.44ms | 9.94ms | 0.7× | 1.6% | PASS |
| file_reads | `groupby_scan` | 30.58ms | 30.07ms | 1.0× | 1.3% | PASS |
| file_reads | `index_join` | 13.71ms | 9.97ms | 0.7× | 3.0% | PASS |
| file_reads | `index_join_scan` | 4.18ms | 6.04ms | 1.4× | 3.3% | PASS |
| file_reads | `types_table_scan` | 993.08ms | 1.11s | 1.1× | 4.2% | PASS |
| file_reads | `table_scan` | 1.11s | 1.18s | 1.1× | 3.3% | PASS |
| file_reads | `oltp_read_only` | 218.34ms | 137.93ms | 0.6× | 2.8% | PASS |
| file_writes | `oltp_bulk_insert` | 243.76ms | 331.64ms | 1.4× | 2.0% | PASS |
| file_writes | `oltp_insert` | 33.32ms | 49.60ms | 1.5× | 7.0% | PASS |
| file_writes | `oltp_update_index` | 170.39ms | 192.13ms | 1.1× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 142.56ms | 121.52ms | 0.9× | 4.2% | PASS |
| file_writes | `oltp_delete_insert` | 168.93ms | 148.42ms | 0.9× | 5.7% | PASS |
| file_writes | `oltp_write_only` | 118.76ms | 101.89ms | 0.9× | 16.9% | PASS |
| file_writes | `types_delete_insert` | 125.07ms | 92.82ms | 0.7× | 11.7% | PASS |
| file_writes | `oltp_read_write` | 180.76ms | 157.46ms | 0.9× | 3.4% | PASS |
| ac_reads | `oltp_point_select` | 50.14ms | 46.53ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_range_select` | 17.87ms | 14.68ms | 0.8× | 3.1% | PASS |
| ac_reads | `oltp_sum_range` | 16.16ms | 13.89ms | 0.9× | 2.8% | PASS |
| ac_reads | `oltp_order_range` | 3.25ms | 3.06ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.00ms | 3.84ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.80ms | 7.09ms | 1.2× | 1.6% | PASS |
| ac_reads | `select_random_points` | 22.31ms | 19.57ms | 0.9× | 3.4% | PASS |
| ac_reads | `select_random_ranges` | 8.03ms | 6.92ms | 0.9× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 8.68ms | 10.06ms | 1.2× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 30.14ms | 30.32ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.31ms | 10.09ms | 0.9× | 3.5% | PASS |
| ac_reads | `index_join_scan` | 3.73ms | 6.25ms | 1.7× | 3.8% | PASS |
| ac_reads | `types_table_scan` | 996.57ms | 1.11s | 1.1× | 3.9% | PASS |
| ac_reads | `table_scan` | 1.13s | 1.19s | 1.1× | 2.8% | PASS |
| ac_reads | `oltp_read_only` | 156.15ms | 141.20ms | 0.9× | 1.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.70ms | 50.81ms | 2.9× | 7.7% | PASS |
| ac_writes | `oltp_insert_ac` | 19.88ms | 65.15ms | 3.3× | 6.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.70ms | 83.38ms | 3.8× | 16.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.36ms | 61.51ms | 3.5× | 12.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.77ms | 64.31ms | 3.3× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.37ms | 65.23ms | 3.4× | 5.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.24ms | 59.89ms | 3.3× | 7.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.89ms | 71.48ms | 2.8× | 6.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.13ms | 25.82ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 13.59ms | 15.36ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 13.17ms | 14.44ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.60ms | 2.86ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.26ms | 3.60ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.13ms | 4.33ms | 1.4× | 1.1% | PASS |
| mem_reads | `select_random_points` | 19.20ms | 22.79ms | 1.2× | 0.7% | PASS |
| mem_reads | `select_random_ranges` | 5.14ms | 6.09ms | 1.2× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 4.70ms | 6.89ms | 1.5× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 24.88ms | 29.47ms | 1.2× | 0.4% | PASS |
| mem_reads | `index_join` | 5.76ms | 8.45ms | 1.5× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.88ms | 4.98ms | 1.7× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 801.53ms | 970.40ms | 1.2× | 0.6% | PASS |
| mem_reads | `table_scan` | 904.58ms | 1.07s | 1.2× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 95.49ms | 114.55ms | 1.2× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.28ms | 199.88ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.92ms | 20.80ms | 1.7× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 45.14ms | 83.21ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_non_index` | 31.94ms | 54.33ms | 1.7× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 32.75ms | 60.17ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 18.24ms | 37.02ms | 2.0× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 20.61ms | 34.00ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 63.15ms | 96.95ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 43.09ms | 30.85ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 16.15ms | 16.05ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 15.32ms | 15.05ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.86ms | 2.95ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.49ms | 3.67ms | 1.1× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 5.42ms | 5.06ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_points` | 21.86ms | 23.79ms | 1.1× | 0.8% | PASS |
| file_reads | `select_random_ranges` | 7.42ms | 6.72ms | 0.9× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 6.98ms | 7.41ms | 1.1× | 0.9% | PASS |
| file_reads | `groupby_scan` | 25.16ms | 29.48ms | 1.2× | 0.5% | PASS |
| file_reads | `index_join` | 7.08ms | 9.11ms | 1.3× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.22ms | 5.35ms | 1.7× | 1.7% | PASS |
| file_reads | `types_table_scan` | 821.26ms | 972.00ms | 1.2× | 1.7% | PASS |
| file_reads | `table_scan` | 965.64ms | 1.07s | 1.1× | 5.6% | PASS |
| file_reads | `oltp_read_only` | 129.05ms | 123.23ms | 1.0× | 1.8% | PASS |
| file_writes | `oltp_bulk_insert` | 151.41ms | 209.68ms | 1.4× | 0.6% | PASS |
| file_writes | `oltp_insert` | 15.48ms | 24.22ms | 1.6× | 1.1% | PASS |
| file_writes | `oltp_update_index` | 60.05ms | 96.61ms | 1.6× | 1.7% | PASS |
| file_writes | `oltp_update_non_index` | 45.50ms | 60.91ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 46.12ms | 71.66ms | 1.6× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 29.23ms | 41.98ms | 1.4× | 1.5% | PASS |
| file_writes | `types_delete_insert` | 28.91ms | 37.53ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 78.33ms | 104.62ms | 1.3× | 1.0% | PASS |
| ac_reads | `oltp_point_select` | 28.82ms | 30.97ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 14.66ms | 15.95ms | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_sum_range` | 14.43ms | 15.08ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 2.77ms | 2.98ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.42ms | 3.68ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_index_scan` | 4.10ms | 5.17ms | 1.3× | 1.4% | PASS |
| ac_reads | `select_random_points` | 20.41ms | 23.78ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 5.97ms | 6.78ms | 1.1× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.56ms | 7.52ms | 1.4× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 25.05ms | 29.42ms | 1.2× | 0.3% | PASS |
| ac_reads | `index_join` | 6.43ms | 9.15ms | 1.4× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.15ms | 5.32ms | 1.7× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 827.57ms | 973.95ms | 1.2× | 2.1% | PASS |
| ac_reads | `table_scan` | 921.62ms | 1.06s | 1.2× | 1.6% | PASS |
| ac_reads | `oltp_read_only` | 110.83ms | 123.02ms | 1.1× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.65ms | 29.29ms | 3.4× | 5.7% | PASS |
| ac_writes | `oltp_insert_ac` | 9.83ms | 37.31ms | 3.8× | 5.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.74ms | 43.96ms | 4.1× | 4.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.91ms | 33.87ms | 3.8× | 6.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.58ms | 38.68ms | 4.0× | 3.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.73ms | 38.78ms | 4.0× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.47ms | 34.22ms | 4.0× | 5.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.14ms | 43.39ms | 3.3× | 4.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 5m 35s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 21.23ms | 38.00ms | 55.9% | 3.3% | PASS |
| `status_dirty_many_tables` | 21.68ms | 42.00ms | 51.6% | 1.6% | PASS |
| `diff_regular_working_one_table` | 17.13ms | 33.00ms | 51.9% | 1.7% | PASS |
| `diff_regular_working_many_tables` | 24.40ms | 50.00ms | 48.8% | 2.1% | PASS |
| `diff_stat_working_many_tables` | 24.07ms | 48.00ms | 50.1% | 1.9% | PASS |
| `diff_schema_working_many_tables` | 25.18ms | 48.00ms | 52.5% | 3.0% | PASS |
| `branch_list_many_branches` | 13.93ms | 25.00ms | 55.7% | 4.9% | PASS |
| `branch_create_delete` | 14.88ms | 27.00ms | 55.1% | 4.2% | PASS |
| `at_literal_deep_history` | 15.46ms | 28.00ms | 55.2% | 3.1% | PASS |
| `diff_literal_deep_history` | 15.30ms | 28.00ms | 54.6% | 3.9% | PASS |
| `history_literal_deep_history` | 16.57ms | 30.00ms | 55.2% | 4.3% | PASS |
| `checkout_branch_clean` | 21.51ms | 43.00ms | 50.0% | 1.9% | PASS |
| `merge_data_no_conflicts` | 18.73ms | 33.00ms | 56.8% | 1.7% | PASS |
| `merge_data_secondary_index` | 685.89ms | 944.00ms | 72.7% | 1.0% | PASS |
| `merge_schema_no_conflicts` | 14.31ms | 24.00ms | 59.6% | 2.2% | PASS |
| `merge_data_conflicts` | 20.95ms | 33.00ms | 63.5% | 1.2% | PASS |
| `merge_data_conflicts_with_resolve` | 21.28ms | 34.00ms | 62.6% | 1.6% | PASS |

Version-control ceiling result: **PASS**.

## File remote performance

Status: passed. Transport: local file-backed remote.

100,000,000 logical payload bytes; 100,000 rows; 1,000 changed rows; 5 repetitions per operation and binary.

SQL timings exclude fixture generation, copies, database open and verification. Each SQL sample uses a fresh process with the OS cache primed by setup verification. SQL client cache: 65,536 KiB. copy_fsync times shutil.copyfile plus fsync.

Throughput uses logical payload bytes; destination growth is file-size change, not transferred bytes.

Nightly median ceilings require three-attempt confirmation; copy_fsync is a control.

| Operation | Ceiling ms | Result |
|---|---:|---|
| push_initial | 2000 | PASS |
| clone_initial | 3000 | PASS |
| push_noop | 10 | PASS |
| fetch_noop | 10 | PASS |
| push_incremental | 750 | PASS |
| fetch_incremental | 300 | PASS |
| pull_fast_forward | 300 | PASS |

Timing gate: PASS after 1 attempt(s).

candidate: 3dd9504.

Fixture file bytes: base 107,968,266; delta 115,878,997.

| Operation | Binary | Median ms | Min–max ms | CPU ms | Payload MB/s | Destination growth bytes |
|---|---|---:|---:|---:|---:|---:|
| copy_fsync | candidate | 394.477 | 387.866–396.290 | 31.832 | 253.50 | 107968266 |
| push_initial | candidate | 741.491 | 738.590–750.501 | 384.665 | 134.86 | 107956772 |
| clone_initial | candidate | 860.618 | 857.618–869.452 | 500.365 | 116.20 | 108475035 |
| push_noop | candidate | 0.574 | 0.564–0.595 | 0.323 | — | 0 |
| fetch_noop | candidate | 0.169 | 0.154–0.174 | 0.170 | — | 0 |
| push_incremental | candidate | 185.626 | 168.826–194.059 | 153.074 | 5.39 | 7909775 |
| fetch_incremental | candidate | 84.492 | 82.053–86.657 | 65.944 | 11.84 | 7910084 |
| pull_fast_forward | candidate | 77.218 | 72.087–78.918 | 56.442 | 12.95 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.58 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 90.74 | 294.931 | 109.784 | 47201 | 2337 |
| push_noop | candidate | 45.98 | 0.073 | 0.000 | 26 | 2 |
| fetch_noop | candidate | 45.98 | 0.135 | 0.000 | 40 | 0 |
| push_incremental | candidate | 45.98 | 96.785 | 7.910 | 22391 | 125 |
| fetch_incremental | candidate | 45.98 | 34.472 | 7.910 | 10808 | 124 |
| pull_fast_forward | candidate | 45.98 | 26.497 | 7.911 | 7031 | 126 |

</details>


<details>
<summary>1 GB file remotes (observational)</summary>

Both database sizes use a fixed 1 MB scattered update and a warm OS cache. 1 GB timings have no ceiling while a baseline is collected.

### 1 GB file remote performance

Status: passed. Transport: local file-backed remote.

1,000,000,000 logical payload bytes; 1,000,000 rows; 1,000 changed rows; 3 repetitions per operation and binary.

SQL timings exclude fixture generation, copies, database open and verification. Each SQL sample uses a fresh process with the OS cache primed by setup verification. SQL client cache: 65,536 KiB. copy_fsync times shutil.copyfile plus fsync.

Throughput uses logical payload bytes; destination growth is file-size change, not transferred bytes.

No speed thresholds are enforced.

candidate: 3dd9504.

Fixture file bytes: base 1,087,718,031; delta 1,103,525,159.

| Operation | Binary | Median ms | Min–max ms | CPU ms | Payload MB/s | Destination growth bytes |
|---|---|---:|---:|---:|---:|---:|
| copy_fsync | candidate | 5537.100 | 5499.995–5543.815 | 381.605 | 180.60 | 1087718031 |
| push_initial | candidate | 7887.012 | 7874.220–7960.622 | 4087.555 | 126.79 | 1079566275 |
| clone_initial | candidate | 9922.550 | 9824.921–9983.940 | 6022.771 | 100.78 | 1102407326 |
| push_noop | candidate | 0.716 | 0.706–0.724 | 0.350 | — | 0 |
| fetch_noop | candidate | 0.177 | 0.172–0.213 | 0.179 | — | 0 |
| push_incremental | candidate | 1090.758 | 1000.947–1121.510 | 935.326 | 0.92 | 15806003 |
| fetch_incremental | candidate | 313.187 | 281.813–347.350 | 224.007 | 3.19 | 15806513 |
| pull_fast_forward | candidate | 290.558 | 268.795–404.962 | 213.073 | 3.44 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.79 | 2092.457 | 1087.622 | 263639 | 20541 |
| clone_initial | candidate | 123.99 | 3521.313 | 1132.819 | 613160 | 32243 |
| push_noop | candidate | 47.22 | 0.078 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 47.22 | 0.137 | 0.000 | 40 | 0 |
| push_incremental | candidate | 48.30 | 617.586 | 15.928 | 150005 | 313 |
| fetch_incremental | candidate | 50.33 | 62.708 | 15.928 | 14011 | 313 |
| pull_fast_forward | candidate | 50.32 | 62.640 | 15.929 | 14007 | 315 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.

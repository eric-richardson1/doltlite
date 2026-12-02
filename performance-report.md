# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-02 09:00 UTC
>
> Commit: [`3dd9504feb5c1d0b4595f4dfd923c94d30ab2534`](https://github.com/dolthub/doltlite/commit/3dd9504feb5c1d0b4595f4dfd923c94d30ab2534)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/eric-richardson1/doltlite/actions/runs/46830598031)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.93s | 10.56s | 1.2× | 1.7% | **PASS** |
| Writes | 1.83s | 3.03s | 1.7× | 1.8% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.71s | 10.74s | 1.1× | 1.6% | **PASS** |
| Writes | 3.57s | 4.06s | 1.1× | 2.4% | **PASS** |
| Autocommit writes | 857.92ms | 2.54s | 3.0× | 6.7% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 5.5× and 5.0× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.45s | 2.90s | 1.2× | 1.7% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.69s | 1.88s | 1.1× | 2.7% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.09s | 2.42s | 1.2× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.71s | 3.36s | 1.2× | 1.5% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 429.52ms | 771.08ms | 1.8× | 1.6% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 354.47ms | 564.62ms | 1.6× | 2.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 462.56ms | 712.85ms | 1.5× | 1.8% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 585.83ms | 981.70ms | 1.7× | 1.2% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.67s | 2.95s | 1.1× | 2.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 1.84s | 1.91s | 1.0× | 2.0% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.33s | 2.48s | 1.1× | 1.2% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.86s | 3.39s | 1.2× | 1.6% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 588.17ms | 831.02ms | 1.4× | 1.9% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.08s | 1.01s | 0.9× | 4.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.14s | 1.16s | 1.0× | 10.7% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 768.25ms | 1.06s | 1.4× | 1.8% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.52s | 2.95s | 1.2× | 1.5% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.89s | 1.98s | 1.0× | 3.0% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.15s | 2.47s | 1.1× | 0.8% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.83s | 3.42s | 1.2× | 1.6% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 185.65ms | 617.20ms | 3.3× | 5.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 179.63ms | 503.41ms | 2.8× | 5.0% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 293.25ms | 783.20ms | 2.7× | 39.4% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 199.38ms | 631.70ms | 3.2× | 6.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.05ms | 31.80ms | 1.3× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 10.79ms | 13.04ms | 1.2× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 9.50ms | 12.31ms | 1.3× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 3.13ms | 1.2× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.62ms | 4.36ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.82ms | 5.61ms | 1.5× | 2.1% | PASS |
| mem_reads | `select_random_points` | 9.90ms | 11.93ms | 1.2× | 2.8% | PASS |
| mem_reads | `select_random_ranges` | 4.58ms | 5.43ms | 1.2× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 7.95ms | 10.95ms | 1.4× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 30.43ms | 35.77ms | 1.2× | 1.0% | PASS |
| mem_reads | `index_join` | 5.73ms | 8.91ms | 1.6× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 3.19ms | 5.82ms | 1.8× | 2.5% | PASS |
| mem_reads | `types_table_scan` | 1.06s | 1.26s | 1.2× | 1.1% | PASS |
| mem_reads | `table_scan` | 1.17s | 1.36s | 1.2× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 103.45ms | 129.45ms | 1.3× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 175.98ms | 302.71ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 14.88ms | 26.86ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 49.61ms | 99.25ms | 2.0× | 2.5% | PASS |
| mem_writes | `oltp_update_non_index` | 34.36ms | 64.04ms | 1.9× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 42.84ms | 78.45ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 21.42ms | 48.51ms | 2.3× | 1.9% | PASS |
| mem_writes | `types_delete_insert` | 23.96ms | 37.63ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 66.47ms | 113.64ms | 1.7× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 92.51ms | 49.52ms | 0.5× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 18.07ms | 14.86ms | 0.8× | 2.5% | PASS |
| file_reads | `oltp_sum_range` | 16.91ms | 14.26ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 3.48ms | 3.38ms | 1.0× | 2.7% | PASS |
| file_reads | `oltp_distinct_range` | 4.46ms | 4.62ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 11.01ms | 7.71ms | 0.7× | 2.3% | PASS |
| file_reads | `select_random_points` | 17.18ms | 14.03ms | 0.8× | 3.4% | PASS |
| file_reads | `select_random_ranges` | 11.72ms | 7.36ms | 0.6× | 1.8% | PASS |
| file_reads | `covering_index_scan` | 15.37ms | 13.04ms | 0.8× | 1.4% | PASS |
| file_reads | `groupby_scan` | 31.56ms | 36.24ms | 1.1× | 1.3% | PASS |
| file_reads | `index_join` | 9.83ms | 10.46ms | 1.1× | 2.2% | PASS |
| file_reads | `index_join_scan` | 4.15ms | 6.17ms | 1.5× | 2.3% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.26s | 1.2× | 0.7% | PASS |
| file_reads | `table_scan` | 1.17s | 1.35s | 1.2× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 204.09ms | 156.49ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 189.88ms | 315.13ms | 1.7× | 1.2% | PASS |
| file_writes | `oltp_insert` | 21.51ms | 30.23ms | 1.4× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 76.85ms | 107.64ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 57.29ms | 70.62ms | 1.2× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 67.21ms | 90.15ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 44.21ms | 54.13ms | 1.2× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 39.91ms | 44.19ms | 1.1× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 91.33ms | 118.94ms | 1.3× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 45.60ms | 49.49ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 13.26ms | 14.87ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 12.11ms | 14.25ms | 1.2× | 1.6% | PASS |
| ac_reads | `oltp_order_range` | 3.06ms | 3.40ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 4.01ms | 4.63ms | 1.2× | 2.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.39ms | 7.75ms | 1.2× | 2.3% | PASS |
| ac_reads | `select_random_points` | 12.46ms | 14.05ms | 1.1× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 7.06ms | 7.39ms | 1.0× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 10.59ms | 13.08ms | 1.2× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 30.93ms | 36.22ms | 1.2× | 0.7% | PASS |
| ac_reads | `index_join` | 7.30ms | 10.46ms | 1.4× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.65ms | 6.24ms | 1.7× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.26s | 1.2× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.17s | 1.35s | 1.2× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 135.96ms | 156.99ms | 1.2× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.96ms | 63.05ms | 3.0× | 7.7% | PASS |
| ac_writes | `oltp_insert_ac` | 23.16ms | 76.87ms | 3.3× | 6.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.86ms | 90.49ms | 3.5× | 5.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.09ms | 71.64ms | 3.4× | 4.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.65ms | 79.21ms | 3.5× | 5.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.59ms | 79.23ms | 3.4× | 7.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.08ms | 70.76ms | 3.5× | 5.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.26ms | 85.95ms | 3.0× | 9.3% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.25ms | 23.38ms | 1.0× | 3.4% | PASS |
| mem_reads | `oltp_range_select` | 12.03ms | 10.27ms | 0.9× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 11.73ms | 10.13ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_order_range` | 2.31ms | 2.17ms | 0.9× | 2.9% | PASS |
| mem_reads | `oltp_distinct_range` | 2.83ms | 2.71ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_index_scan` | 2.45ms | 4.35ms | 1.8× | 2.7% | PASS |
| mem_reads | `select_random_points` | 14.70ms | 13.91ms | 0.9× | 5.1% | PASS |
| mem_reads | `select_random_ranges` | 4.07ms | 3.96ms | 1.0× | 5.4% | PASS |
| mem_reads | `covering_index_scan` | 4.00ms | 6.14ms | 1.5× | 2.2% | PASS |
| mem_reads | `groupby_scan` | 21.37ms | 21.36ms | 1.0× | 1.8% | PASS |
| mem_reads | `index_join` | 7.74ms | 7.05ms | 0.9× | 3.3% | PASS |
| mem_reads | `index_join_scan` | 2.39ms | 5.17ms | 2.2× | 7.0% | PASS |
| mem_reads | `types_table_scan` | 687.07ms | 789.67ms | 1.1× | 1.7% | PASS |
| mem_reads | `table_scan` | 811.99ms | 906.82ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_read_only` | 77.54ms | 77.06ms | 1.0× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.12ms | 200.20ms | 1.4× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 10.28ms | 21.68ms | 2.1× | 2.0% | PASS |
| mem_writes | `oltp_update_index` | 41.27ms | 84.77ms | 2.1× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 31.29ms | 48.81ms | 1.6× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 33.60ms | 62.00ms | 1.8× | 1.9% | PASS |
| mem_writes | `oltp_write_only` | 18.30ms | 34.54ms | 1.9× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 26.08ms | 36.44ms | 1.4× | 2.4% | PASS |
| mem_writes | `oltp_read_write` | 55.53ms | 76.20ms | 1.4× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 76.73ms | 37.54ms | 0.5× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 16.31ms | 11.20ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 16.42ms | 11.33ms | 0.7× | 2.2% | PASS |
| file_reads | `oltp_order_range` | 3.05ms | 2.40ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.50ms | 2.88ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 8.15ms | 5.77ms | 0.7× | 2.2% | PASS |
| file_reads | `select_random_points` | 21.27ms | 15.16ms | 0.7× | 3.8% | PASS |
| file_reads | `select_random_ranges` | 9.95ms | 5.43ms | 0.5× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 9.69ms | 7.58ms | 0.8× | 2.0% | PASS |
| file_reads | `groupby_scan` | 23.10ms | 21.74ms | 0.9× | 1.8% | PASS |
| file_reads | `index_join` | 11.40ms | 7.82ms | 0.7× | 3.4% | PASS |
| file_reads | `index_join_scan` | 3.49ms | 5.09ms | 1.5× | 2.7% | PASS |
| file_reads | `types_table_scan` | 699.27ms | 805.79ms | 1.2× | 2.0% | PASS |
| file_reads | `table_scan` | 786.88ms | 875.48ms | 1.1× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 154.52ms | 98.48ms | 0.6× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 210.87ms | 269.83ms | 1.3× | 3.7% | PASS |
| file_writes | `oltp_insert` | 19.93ms | 42.30ms | 2.1× | 9.8% | PASS |
| file_writes | `oltp_update_index` | 159.46ms | 169.30ms | 1.1× | 5.5% | PASS |
| file_writes | `oltp_update_non_index` | 131.41ms | 104.82ms | 0.8× | 5.3% | PASS |
| file_writes | `oltp_delete_insert` | 161.73ms | 129.49ms | 0.8× | 3.5% | PASS |
| file_writes | `oltp_write_only` | 111.63ms | 86.77ms | 0.8× | 2.3% | PASS |
| file_writes | `types_delete_insert` | 130.50ms | 76.99ms | 0.6× | 9.1% | PASS |
| file_writes | `oltp_read_write` | 151.41ms | 130.32ms | 0.9× | 4.1% | PASS |
| ac_reads | `oltp_point_select` | 39.18ms | 36.62ms | 0.9× | 3.0% | PASS |
| ac_reads | `oltp_range_select` | 12.55ms | 10.94ms | 0.9× | 3.2% | PASS |
| ac_reads | `oltp_sum_range` | 11.99ms | 10.77ms | 0.9× | 3.5% | PASS |
| ac_reads | `oltp_order_range` | 2.54ms | 2.31ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.02ms | 2.79ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_index_scan` | 4.68ms | 5.71ms | 1.2× | 2.7% | PASS |
| ac_reads | `select_random_points` | 17.15ms | 14.95ms | 0.9× | 2.9% | PASS |
| ac_reads | `select_random_ranges` | 6.53ms | 5.51ms | 0.8× | 2.0% | PASS |
| ac_reads | `covering_index_scan` | 6.23ms | 7.57ms | 1.2× | 2.9% | PASS |
| ac_reads | `groupby_scan` | 21.89ms | 21.34ms | 1.0× | 1.6% | PASS |
| ac_reads | `index_join` | 9.24ms | 7.66ms | 0.8× | 3.9% | PASS |
| ac_reads | `index_join_scan` | 3.12ms | 5.02ms | 1.6× | 4.5% | PASS |
| ac_reads | `types_table_scan` | 750.95ms | 829.60ms | 1.1× | 3.4% | PASS |
| ac_reads | `table_scan` | 895.06ms | 915.41ms | 1.0× | 4.6% | PASS |
| ac_reads | `oltp_read_only` | 106.35ms | 99.42ms | 0.9× | 4.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.63ms | 52.07ms | 2.5× | 2.7% | PASS |
| ac_writes | `oltp_insert_ac` | 22.50ms | 59.64ms | 2.7× | 4.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.46ms | 71.39ms | 3.0× | 5.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.54ms | 59.44ms | 2.9× | 5.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.82ms | 67.46ms | 3.0× | 7.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.61ms | 62.91ms | 2.9× | 4.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.78ms | 58.28ms | 2.8× | 5.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.29ms | 72.22ms | 2.6× | 4.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.77ms | 28.72ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 13.70ms | 12.62ms | 0.9× | 3.2% | PASS |
| mem_reads | `oltp_sum_range` | 11.95ms | 11.70ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 2.74ms | 2.77ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 3.50ms | 3.58ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.18ms | 5.18ms | 1.6× | 1.6% | PASS |
| mem_reads | `select_random_points` | 16.59ms | 16.76ms | 1.0× | 2.3% | PASS |
| mem_reads | `select_random_ranges` | 5.18ms | 5.04ms | 1.0× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 5.92ms | 8.09ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 28.61ms | 29.70ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 8.95ms | 8.62ms | 1.0× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.10ms | 5.40ms | 1.7× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 873.88ms | 1.04s | 1.2× | 0.5% | PASS |
| mem_reads | `table_scan` | 978.04ms | 1.13s | 1.2× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 105.93ms | 109.60ms | 1.0× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.16ms | 260.21ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 14.10ms | 27.08ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 51.52ms | 103.41ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 39.96ms | 58.59ms | 1.5× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 42.23ms | 76.00ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 22.95ms | 40.90ms | 1.8× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 32.50ms | 44.19ms | 1.4× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 81.14ms | 102.48ms | 1.3× | 6.0% | PASS |
| file_reads | `oltp_point_select` | 95.90ms | 45.28ms | 0.5× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 20.98ms | 14.22ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 19.89ms | 13.65ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 3.67ms | 3.04ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.48ms | 3.82ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.53ms | 7.02ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 24.62ms | 18.80ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 12.48ms | 6.87ms | 0.6× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 13.28ms | 9.93ms | 0.7× | 0.8% | PASS |
| file_reads | `groupby_scan` | 30.12ms | 30.02ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 13.36ms | 9.73ms | 0.7× | 1.6% | PASS |
| file_reads | `index_join_scan` | 4.07ms | 5.81ms | 1.4× | 1.3% | PASS |
| file_reads | `types_table_scan` | 879.86ms | 1.05s | 1.2× | 1.0% | PASS |
| file_reads | `table_scan` | 985.75ms | 1.13s | 1.1× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 211.23ms | 135.25ms | 0.6× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 246.47ms | 331.60ms | 1.3× | 4.7% | PASS |
| file_writes | `oltp_insert` | 27.85ms | 47.55ms | 1.7× | 12.9% | PASS |
| file_writes | `oltp_update_index` | 158.08ms | 191.27ms | 1.2× | 8.5% | PASS |
| file_writes | `oltp_update_non_index` | 135.94ms | 117.60ms | 0.9× | 4.5% | PASS |
| file_writes | `oltp_delete_insert` | 169.08ms | 145.62ms | 0.9× | 14.6% | PASS |
| file_writes | `oltp_write_only` | 115.06ms | 88.70ms | 0.8× | 13.8% | PASS |
| file_writes | `types_delete_insert` | 118.69ms | 90.08ms | 0.8× | 14.4% | PASS |
| file_writes | `oltp_read_write` | 169.57ms | 147.85ms | 0.9× | 7.0% | PASS |
| ac_reads | `oltp_point_select` | 48.14ms | 45.50ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 16.66ms | 14.34ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 14.90ms | 13.48ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 3.19ms | 3.04ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.96ms | 3.80ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.72ms | 6.95ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 19.66ms | 18.61ms | 0.9× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 7.73ms | 6.85ms | 0.9× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 8.49ms | 9.88ms | 1.2× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 29.02ms | 29.82ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 10.61ms | 9.57ms | 0.9× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.58ms | 5.69ms | 1.6× | 0.8% | PASS |
| ac_reads | `types_table_scan` | 872.42ms | 1.04s | 1.2× | 0.7% | PASS |
| ac_reads | `table_scan` | 972.03ms | 1.13s | 1.2× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 137.28ms | 134.24ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 36.93ms | 84.98ms | 2.3× | 34.8% | PASS |
| ac_writes | `oltp_insert_ac` | 48.57ms | 118.84ms | 2.4× | 47.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.21ms | 96.18ms | 3.0× | 39.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 39.54ms | 98.70ms | 2.5× | 68.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.69ms | 95.56ms | 3.3× | 35.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.78ms | 86.59ms | 2.6× | 34.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 34.63ms | 91.89ms | 2.7× | 39.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 39.91ms | 110.46ms | 2.8× | 44.0% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.41ms | 42.12ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 20.87ms | 23.80ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 17.99ms | 22.57ms | 1.3× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 3.68ms | 4.24ms | 1.2× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 4.65ms | 5.42ms | 1.2× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 4.62ms | 6.72ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 27.31ms | 32.61ms | 1.2× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 7.68ms | 9.35ms | 1.2× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 7.99ms | 11.27ms | 1.4× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 37.10ms | 43.62ms | 1.2× | 0.9% | PASS |
| mem_reads | `index_join` | 7.99ms | 12.13ms | 1.5× | 2.1% | PASS |
| mem_reads | `index_join_scan` | 4.23ms | 6.72ms | 1.6× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.43s | 1.3× | 2.6% | PASS |
| mem_reads | `table_scan` | 1.27s | 1.52s | 1.2× | 2.9% | PASS |
| mem_reads | `oltp_read_only` | 155.65ms | 185.86ms | 1.2× | 1.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 239.39ms | 353.21ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 18.38ms | 34.30ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 67.73ms | 131.06ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 52.03ms | 89.89ms | 1.7× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 48.70ms | 97.35ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 26.59ms | 58.77ms | 2.2× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 32.63ms | 56.49ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 100.38ms | 160.62ms | 1.6× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 103.18ms | 60.22ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 27.85ms | 25.66ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 24.98ms | 24.62ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 4.57ms | 4.52ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 5.59ms | 5.76ms | 1.0× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 11.81ms | 8.64ms | 0.7× | 2.0% | PASS |
| file_reads | `select_random_points` | 35.44ms | 35.06ms | 1.0× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 14.97ms | 11.44ms | 0.8× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 15.49ms | 13.17ms | 0.8× | 1.3% | PASS |
| file_reads | `groupby_scan` | 37.75ms | 43.91ms | 1.2× | 0.8% | PASS |
| file_reads | `index_join` | 12.20ms | 13.16ms | 1.1× | 1.8% | PASS |
| file_reads | `index_join_scan` | 5.03ms | 6.97ms | 1.4× | 1.8% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.41s | 1.3× | 0.9% | PASS |
| file_reads | `table_scan` | 1.23s | 1.51s | 1.2× | 2.2% | PASS |
| file_reads | `oltp_read_only` | 254.85ms | 214.23ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 253.66ms | 366.43ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_insert` | 25.64ms | 38.36ms | 1.5× | 2.2% | PASS |
| file_writes | `oltp_update_index` | 100.27ms | 146.00ms | 1.5× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 79.69ms | 97.76ms | 1.2× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 78.85ms | 112.55ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 52.42ms | 66.81ms | 1.3× | 2.6% | PASS |
| file_writes | `types_delete_insert` | 49.90ms | 62.05ms | 1.2× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 127.81ms | 168.03ms | 1.3× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 56.46ms | 60.44ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 23.30ms | 25.71ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 20.60ms | 24.83ms | 1.2× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 3.94ms | 4.53ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.93ms | 5.75ms | 1.2× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 7.15ms | 8.68ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 30.08ms | 35.20ms | 1.2× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 10.21ms | 11.56ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 10.79ms | 13.25ms | 1.2× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 37.46ms | 44.08ms | 1.2× | 0.5% | PASS |
| ac_reads | `index_join` | 9.72ms | 13.40ms | 1.4× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 4.51ms | 7.05ms | 1.6× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 1.11s | 1.42s | 1.3× | 1.6% | PASS |
| ac_reads | `table_scan` | 1.30s | 1.52s | 1.2× | 2.7% | PASS |
| ac_reads | `oltp_read_only` | 191.55ms | 216.67ms | 1.1× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.97ms | 64.50ms | 2.9× | 6.7% | PASS |
| ac_writes | `oltp_insert_ac` | 23.81ms | 79.81ms | 3.4× | 6.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.16ms | 90.80ms | 3.2× | 9.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.58ms | 73.58ms | 3.1× | 6.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.78ms | 79.67ms | 3.4× | 6.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.38ms | 81.41ms | 3.2× | 5.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.38ms | 74.03ms | 3.5× | 9.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.32ms | 87.89ms | 2.8× | 6.7% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 20s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 31.46ms | 38.00ms | 82.8% | 1.0% | PASS |
| `status_dirty_many_tables` | 35.09ms | 42.00ms | 83.6% | 0.7% | PASS |
| `diff_regular_working_one_table` | 27.00ms | 33.00ms | 81.8% | 0.7% | PASS |
| `diff_regular_working_many_tables` | 40.31ms | 50.00ms | 80.6% | 1.2% | PASS |
| `diff_stat_working_many_tables` | 40.46ms | 48.00ms | 84.3% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 40.48ms | 48.00ms | 84.3% | 0.8% | PASS |
| `branch_list_many_branches` | 19.68ms | 25.00ms | 78.7% | 1.1% | PASS |
| `branch_create_delete` | 21.32ms | 27.00ms | 79.0% | 1.4% | PASS |
| `at_literal_deep_history` | 22.02ms | 28.00ms | 78.6% | 1.8% | PASS |
| `diff_literal_deep_history` | 21.36ms | 28.00ms | 76.3% | 1.2% | PASS |
| `history_literal_deep_history` | 22.48ms | 30.00ms | 74.9% | 1.1% | PASS |
| `checkout_branch_clean` | 29.98ms | 43.00ms | 69.7% | 1.2% | PASS |
| `merge_data_no_conflicts` | 24.25ms | 33.00ms | 73.5% | 1.0% | PASS |
| `merge_data_secondary_index` | 868.48ms | 944.00ms | 92.0% | 1.1% | PASS |
| `merge_schema_no_conflicts` | 17.40ms | 24.00ms | 72.5% | 2.2% | PASS |
| `merge_data_conflicts` | 26.40ms | 33.00ms | 80.0% | 1.6% | PASS |
| `merge_data_conflicts_with_resolve` | 26.94ms | 34.00ms | 79.2% | 1.1% | PASS |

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
| copy_fsync | candidate | 61.683 | 59.502–65.530 | 37.996 | 1621.19 | 107968266 |
| push_initial | candidate | 587.606 | 581.665–592.490 | 567.221 | 170.18 | 107956772 |
| clone_initial | candidate | 761.353 | 757.225–778.412 | 733.891 | 131.35 | 108475035 |
| push_noop | candidate | 0.656 | 0.632–0.727 | 0.412 | — | 0 |
| fetch_noop | candidate | 0.220 | 0.199–0.245 | 0.222 | — | 0 |
| push_incremental | candidate | 229.614 | 229.114–230.409 | 227.150 | 4.36 | 7909775 |
| fetch_incremental | candidate | 95.527 | 94.328–96.641 | 93.354 | 10.47 | 7910084 |
| pull_fast_forward | candidate | 84.298 | 83.951–86.781 | 81.637 | 11.86 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.50 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 90.75 | 295.072 | 109.784 | 47236 | 2337 |
| push_noop | candidate | 46.12 | 0.073 | 0.000 | 26 | 2 |
| fetch_noop | candidate | 46.12 | 0.135 | 0.000 | 40 | 0 |
| push_incremental | candidate | 46.12 | 96.923 | 7.910 | 22426 | 125 |
| fetch_incremental | candidate | 46.12 | 34.472 | 7.910 | 10808 | 124 |
| pull_fast_forward | candidate | 46.12 | 26.497 | 7.911 | 7031 | 126 |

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
| copy_fsync | candidate | 5546.825 | 5522.180–5628.655 | 307.412 | 180.28 | 1087718031 |
| push_initial | candidate | 8298.642 | 8158.846–8482.124 | 4517.269 | 120.50 | 1079566275 |
| clone_initial | candidate | 10220.512 | 10106.679–10388.696 | 6224.256 | 97.84 | 1102407326 |
| push_noop | candidate | 0.655 | 0.631–0.737 | 0.335 | — | 0 |
| fetch_noop | candidate | 0.176 | 0.175–0.207 | 0.178 | — | 0 |
| push_incremental | candidate | 1015.092 | 1007.604–1018.598 | 958.584 | 0.99 | 15806003 |
| fetch_incremental | candidate | 315.966 | 311.218–317.559 | 240.010 | 3.16 | 15806513 |
| pull_fast_forward | candidate | 300.969 | 295.014–309.868 | 233.413 | 3.32 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.73 | 2092.263 | 1087.622 | 263592 | 20541 |
| clone_initial | candidate | 123.98 | 3513.499 | 1132.819 | 611267 | 32243 |
| push_noop | candidate | 47.16 | 0.078 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 47.16 | 0.137 | 0.000 | 40 | 0 |
| push_incremental | candidate | 47.16 | 615.008 | 15.928 | 149380 | 313 |
| fetch_incremental | candidate | 50.37 | 63.114 | 15.928 | 14110 | 313 |
| pull_fast_forward | candidate | 50.37 | 63.047 | 15.929 | 14106 | 315 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.

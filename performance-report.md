# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-03 13:51 UTC
>
> Commit: [`3dd9504feb5c1d0b4595f4dfd923c94d30ab2534`](https://github.com/dolthub/doltlite/commit/3dd9504feb5c1d0b4595f4dfd923c94d30ab2534)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/eric-richardson1/doltlite/actions/runs/47100772973)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.35s | 11.06s | 1.2× | 1.3% | **PASS** |
| Writes | 1.83s | 3.05s | 1.7× | 1.2% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.00s | 11.19s | 1.1× | 1.2% | **PASS** |
| Writes | 2.56s | 3.35s | 1.3× | 1.5% | **PASS** |
| Autocommit writes | 557.41ms | 1.87s | 3.4× | 5.1% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 5.5× and 5.0× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.83s | 2.10s | 1.1× | 1.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.90s | 3.34s | 1.2× | 1.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.70s | 3.31s | 1.2× | 1.7% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.92s | 2.31s | 1.2× | 0.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 274.43ms | 467.45ms | 1.7× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 600.96ms | 1.00s | 1.7× | 1.6% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 583.58ms | 978.54ms | 1.7× | 1.4% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 369.72ms | 599.29ms | 1.6× | 1.0% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.89s | 2.08s | 1.1× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 3.20s | 3.43s | 1.1× | 1.3% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.89s | 3.37s | 1.2× | 1.5% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.02s | 2.31s | 1.1× | 0.8% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 343.85ms | 499.63ms | 1.5× | 1.5% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 942.15ms | 1.11s | 1.2× | 3.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 814.99ms | 1.09s | 1.3× | 1.8% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 457.72ms | 651.55ms | 1.4× | 1.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.84s | 2.08s | 1.1× | 1.9% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.81s | 3.37s | 1.2× | 1.5% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.64s | 3.33s | 1.3× | 1.8% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.97s | 2.32s | 1.2× | 1.1% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 75.56ms | 292.06ms | 3.9× | 4.5% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 204.17ms | 644.13ms | 3.2× | 7.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 198.49ms | 630.84ms | 3.2× | 6.1% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 79.18ms | 301.36ms | 3.8× | 3.8% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.51ms | 18.87ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 7.79ms | 9.01ms | 1.2× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 7.19ms | 8.45ms | 1.2× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 1.96ms | 2.21ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.61ms | 2.93ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.74ms | 3.68ms | 1.3× | 1.6% | PASS |
| mem_reads | `select_random_points` | 8.30ms | 9.52ms | 1.1× | 2.8% | PASS |
| mem_reads | `select_random_ranges` | 3.10ms | 3.38ms | 1.1× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.71ms | 6.64ms | 1.4× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 21.69ms | 25.04ms | 1.2× | 0.6% | PASS |
| mem_reads | `index_join` | 4.28ms | 6.59ms | 1.5× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.40ms | 4.40ms | 1.8× | 3.5% | PASS |
| mem_reads | `types_table_scan` | 779.33ms | 902.45ms | 1.2× | 0.3% | PASS |
| mem_reads | `table_scan` | 893.68ms | 1.01s | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 72.05ms | 84.21ms | 1.2× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 102.32ms | 171.49ms | 1.7× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 9.41ms | 16.29ms | 1.7× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 34.87ms | 65.92ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 22.53ms | 39.70ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 30.64ms | 48.82ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 15.02ms | 30.62ms | 2.0× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 16.04ms | 22.74ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 43.59ms | 71.86ms | 1.6× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 37.16ms | 23.78ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 10.20ms | 9.75ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 9.55ms | 9.10ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.22ms | 2.29ms | 1.0× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 2.85ms | 3.04ms | 1.1× | 2.8% | PASS |
| file_reads | `oltp_index_scan` | 5.04ms | 4.41ms | 0.9× | 1.4% | PASS |
| file_reads | `select_random_points` | 11.06ms | 10.58ms | 1.0× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 5.31ms | 3.97ms | 0.7× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 6.97ms | 7.26ms | 1.0× | 0.7% | PASS |
| file_reads | `groupby_scan` | 22.27ms | 24.95ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 5.51ms | 6.86ms | 1.2× | 1.5% | PASS |
| file_reads | `index_join_scan` | 2.68ms | 4.54ms | 1.7× | 1.4% | PASS |
| file_reads | `types_table_scan` | 782.27ms | 886.20ms | 1.1× | 0.2% | PASS |
| file_reads | `table_scan` | 886.66ms | 996.91ms | 1.1× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 98.08ms | 89.26ms | 0.9× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 110.11ms | 178.87ms | 1.6× | 0.6% | PASS |
| file_writes | `oltp_insert` | 12.62ms | 18.23ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 47.27ms | 71.03ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 32.54ms | 42.90ms | 1.3× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 40.01ms | 55.16ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 25.02ms | 34.14ms | 1.4× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 23.29ms | 26.66ms | 1.1× | 2.8% | PASS |
| file_writes | `oltp_read_write` | 52.99ms | 72.64ms | 1.4× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 21.55ms | 22.72ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 8.23ms | 9.44ms | 1.1× | 2.9% | PASS |
| ac_reads | `oltp_sum_range` | 7.88ms | 8.98ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 1.99ms | 2.22ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 2.63ms | 2.94ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_index_scan` | 3.55ms | 4.18ms | 1.2× | 2.6% | PASS |
| ac_reads | `select_random_points` | 9.39ms | 10.33ms | 1.1× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 3.81ms | 3.85ms | 1.0× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 5.47ms | 7.16ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 22.25ms | 25.02ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 4.80ms | 6.72ms | 1.4× | 2.1% | PASS |
| ac_reads | `index_join_scan` | 2.62ms | 4.57ms | 1.7× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 782.63ms | 886.97ms | 1.1× | 0.4% | PASS |
| ac_reads | `table_scan` | 888.54ms | 995.03ms | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 76.88ms | 88.90ms | 1.2× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.39ms | 28.02ms | 3.3× | 4.2% | PASS |
| ac_writes | `oltp_insert_ac` | 9.42ms | 36.91ms | 3.9× | 4.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.19ms | 42.51ms | 4.2× | 4.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.51ms | 32.38ms | 3.8× | 5.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.31ms | 38.28ms | 4.1× | 4.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.63ms | 39.12ms | 4.1× | 4.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.38ms | 33.75ms | 4.0× | 4.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.73ms | 41.09ms | 3.5× | 3.9% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.30ms | 41.31ms | 1.1× | 3.2% | PASS |
| mem_reads | `oltp_range_select` | 16.42ms | 16.79ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 14.78ms | 15.93ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 3.33ms | 3.61ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_distinct_range` | 4.31ms | 4.82ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.96ms | 6.73ms | 1.7× | 1.6% | PASS |
| mem_reads | `select_random_points` | 21.45ms | 22.57ms | 1.1× | 2.1% | PASS |
| mem_reads | `select_random_ranges` | 6.62ms | 6.95ms | 1.1× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 7.97ms | 11.38ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 35.02ms | 38.70ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 10.35ms | 10.69ms | 1.0× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.74ms | 6.64ms | 1.8× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 1.22s | 1.45s | 1.2× | 1.0% | PASS |
| mem_reads | `table_scan` | 1.37s | 1.55s | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 148.22ms | 158.46ms | 1.1× | 1.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 234.01ms | 360.79ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 17.53ms | 37.40ms | 2.1× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 68.59ms | 146.55ms | 2.1× | 1.8% | PASS |
| mem_writes | `oltp_update_non_index` | 50.06ms | 84.32ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 55.23ms | 106.87ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 28.70ms | 56.80ms | 2.0× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 39.58ms | 61.45ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 107.26ms | 146.03ms | 1.4× | 2.0% | PASS |
| file_reads | `oltp_point_select` | 108.46ms | 60.16ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 25.02ms | 19.20ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 23.39ms | 18.50ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 4.30ms | 3.90ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 5.36ms | 5.15ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 11.38ms | 8.78ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_points` | 31.82ms | 26.36ms | 0.8× | 2.2% | PASS |
| file_reads | `select_random_ranges` | 14.26ms | 9.14ms | 0.6× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 15.64ms | 13.57ms | 0.9× | 1.0% | PASS |
| file_reads | `groupby_scan` | 36.52ms | 39.43ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 15.44ms | 12.22ms | 0.8× | 2.3% | PASS |
| file_reads | `index_join_scan` | 4.75ms | 7.11ms | 1.5× | 2.6% | PASS |
| file_reads | `types_table_scan` | 1.23s | 1.46s | 1.2× | 1.2% | PASS |
| file_reads | `table_scan` | 1.41s | 1.56s | 1.1× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 256.12ms | 189.06ms | 0.7× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 258.85ms | 378.28ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 25.75ms | 43.04ms | 1.7× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 136.73ms | 165.56ms | 1.2× | 10.3% | PASS |
| file_writes | `oltp_update_non_index` | 98.41ms | 98.64ms | 1.0× | 8.6% | PASS |
| file_writes | `oltp_delete_insert` | 99.76ms | 124.28ms | 1.2× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 93.58ms | 69.90ms | 0.7× | 8.7% | PASS |
| file_writes | `types_delete_insert` | 74.64ms | 71.20ms | 1.0× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 154.44ms | 159.40ms | 1.0× | 5.6% | PASS |
| ac_reads | `oltp_point_select` | 60.22ms | 60.21ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 20.12ms | 19.18ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 18.33ms | 18.46ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 3.90ms | 3.91ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 4.85ms | 5.15ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 6.65ms | 8.76ms | 1.3× | 1.3% | PASS |
| ac_reads | `select_random_points` | 26.15ms | 26.58ms | 1.0× | 2.1% | PASS |
| ac_reads | `select_random_ranges` | 9.41ms | 9.11ms | 1.0× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 10.93ms | 13.57ms | 1.2× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 35.70ms | 39.45ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 12.51ms | 11.97ms | 1.0× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 4.20ms | 7.03ms | 1.7× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.43s | 1.3× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.29s | 1.53s | 1.2× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 183.59ms | 187.29ms | 1.0× | 1.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.29ms | 65.53ms | 2.8× | 8.0% | PASS |
| ac_writes | `oltp_insert_ac` | 24.81ms | 77.03ms | 3.1× | 9.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.10ms | 92.70ms | 3.4× | 7.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.64ms | 74.76ms | 3.2× | 6.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.17ms | 85.58ms | 3.3× | 7.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.18ms | 81.95ms | 3.3× | 6.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.61ms | 73.01ms | 3.2× | 4.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.37ms | 93.57ms | 3.0× | 7.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 37.60ms | 41.64ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 17.15ms | 16.74ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 15.47ms | 16.09ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_order_range` | 3.33ms | 3.56ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 4.32ms | 4.80ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 4.04ms | 6.87ms | 1.7× | 2.0% | PASS |
| mem_reads | `select_random_points` | 23.19ms | 23.03ms | 1.0× | 2.9% | PASS |
| mem_reads | `select_random_ranges` | 6.77ms | 7.04ms | 1.0× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 8.10ms | 11.30ms | 1.4× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 34.99ms | 38.39ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 10.40ms | 10.97ms | 1.1× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 3.77ms | 6.47ms | 1.7× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.43s | 1.3× | 0.7% | PASS |
| mem_reads | `table_scan` | 1.28s | 1.54s | 1.2× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 143.81ms | 154.74ms | 1.1× | 1.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 236.81ms | 363.02ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 18.08ms | 37.30ms | 2.1× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 65.99ms | 139.92ms | 2.1× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 48.94ms | 81.11ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 53.11ms | 103.60ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 27.55ms | 55.16ms | 2.0× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 38.10ms | 59.04ms | 1.5× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 94.99ms | 139.41ms | 1.5× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 104.58ms | 58.66ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 24.13ms | 18.60ms | 0.8× | 2.2% | PASS |
| file_reads | `oltp_sum_range` | 22.92ms | 18.07ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 4.21ms | 3.84ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 5.22ms | 5.05ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 11.37ms | 8.83ms | 0.8× | 1.3% | PASS |
| file_reads | `select_random_points` | 31.25ms | 26.21ms | 0.8× | 3.0% | PASS |
| file_reads | `select_random_ranges` | 14.16ms | 9.01ms | 0.6× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 15.83ms | 13.28ms | 0.8× | 1.3% | PASS |
| file_reads | `groupby_scan` | 35.73ms | 38.61ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 15.19ms | 12.40ms | 0.8× | 2.1% | PASS |
| file_reads | `index_join_scan` | 4.80ms | 6.87ms | 1.4× | 2.3% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.44s | 1.3× | 1.7% | PASS |
| file_reads | `table_scan` | 1.24s | 1.53s | 1.2× | 1.6% | PASS |
| file_reads | `oltp_read_only` | 246.55ms | 184.65ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 256.31ms | 379.64ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 25.66ms | 43.00ms | 1.7× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 97.78ms | 156.41ms | 1.6× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 85.76ms | 93.72ms | 1.1× | 9.0% | PASS |
| file_writes | `oltp_delete_insert` | 88.82ms | 119.60ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 60.50ms | 69.23ms | 1.1× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 66.30ms | 70.98ms | 1.1× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 133.87ms | 155.93ms | 1.2× | 1.9% | PASS |
| ac_reads | `oltp_point_select` | 58.83ms | 59.90ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 19.84ms | 18.90ms | 1.0× | 2.9% | PASS |
| ac_reads | `oltp_sum_range` | 17.99ms | 18.28ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 3.78ms | 3.88ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_distinct_range` | 4.75ms | 5.08ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.60ms | 8.87ms | 1.3× | 2.1% | PASS |
| ac_reads | `select_random_points` | 24.77ms | 25.81ms | 1.0× | 2.1% | PASS |
| ac_reads | `select_random_ranges` | 9.25ms | 9.06ms | 1.0× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 10.85ms | 13.32ms | 1.2× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 35.18ms | 38.65ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 12.66ms | 12.40ms | 1.0× | 3.3% | PASS |
| ac_reads | `index_join_scan` | 4.27ms | 6.92ms | 1.6× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 1.41s | 1.3× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.20s | 1.51s | 1.3× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 171.13ms | 182.11ms | 1.1× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.13ms | 63.42ms | 2.7× | 6.6% | PASS |
| ac_writes | `oltp_insert_ac` | 24.82ms | 79.10ms | 3.2× | 8.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.29ms | 91.42ms | 3.6× | 5.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.77ms | 71.85ms | 3.3× | 6.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.47ms | 82.03ms | 3.4× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.30ms | 79.80ms | 3.3× | 6.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.37ms | 75.98ms | 3.4× | 6.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.36ms | 87.23ms | 2.7× | 5.5% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.25ms | 25.87ms | 1.2× | 0.8% | PASS |
| mem_reads | `oltp_range_select` | 13.67ms | 15.44ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_sum_range` | 13.10ms | 14.42ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.61ms | 2.88ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.29ms | 3.61ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.16ms | 4.40ms | 1.4× | 1.6% | PASS |
| mem_reads | `select_random_points` | 18.98ms | 22.61ms | 1.2× | 0.6% | PASS |
| mem_reads | `select_random_ranges` | 5.16ms | 6.08ms | 1.2× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 4.69ms | 6.78ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 25.00ms | 29.49ms | 1.2× | 0.5% | PASS |
| mem_reads | `index_join` | 5.83ms | 8.73ms | 1.5× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 2.90ms | 4.98ms | 1.7× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 799.65ms | 970.73ms | 1.2× | 0.5% | PASS |
| mem_reads | `table_scan` | 901.91ms | 1.08s | 1.2× | 2.0% | PASS |
| mem_reads | `oltp_read_only` | 98.73ms | 115.86ms | 1.2× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 142.51ms | 202.60ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 12.03ms | 21.04ms | 1.7× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 45.72ms | 85.02ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 33.06ms | 56.50ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 33.44ms | 62.98ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 18.49ms | 38.16ms | 2.1× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 20.73ms | 34.67ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 63.73ms | 98.33ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 42.95ms | 30.61ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 15.63ms | 15.88ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 15.20ms | 15.03ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.87ms | 2.97ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.52ms | 3.66ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 5.44ms | 5.04ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_points` | 21.72ms | 23.69ms | 1.1× | 0.7% | PASS |
| file_reads | `select_random_ranges` | 7.40ms | 6.71ms | 0.9× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 7.00ms | 7.40ms | 1.1× | 0.8% | PASS |
| file_reads | `groupby_scan` | 25.24ms | 29.63ms | 1.2× | 0.7% | PASS |
| file_reads | `index_join` | 7.06ms | 8.84ms | 1.3× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.18ms | 5.23ms | 1.6× | 1.7% | PASS |
| file_reads | `types_table_scan` | 808.76ms | 964.05ms | 1.2× | 0.6% | PASS |
| file_reads | `table_scan` | 918.72ms | 1.07s | 1.2× | 2.5% | PASS |
| file_reads | `oltp_read_only` | 133.48ms | 123.84ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 151.92ms | 211.37ms | 1.4× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.35ms | 24.18ms | 1.6× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 59.96ms | 96.01ms | 1.6× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 45.80ms | 61.25ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 46.66ms | 72.18ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 29.74ms | 42.74ms | 1.4× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 29.38ms | 38.39ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_read_write` | 78.91ms | 105.43ms | 1.3× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 28.73ms | 31.01ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 14.63ms | 16.01ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_sum_range` | 14.16ms | 15.14ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.75ms | 2.96ms | 1.1× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.40ms | 3.67ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 4.09ms | 5.04ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_points` | 20.39ms | 23.76ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 5.99ms | 6.73ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.53ms | 7.46ms | 1.3× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 25.11ms | 29.61ms | 1.2× | 0.5% | PASS |
| ac_reads | `index_join` | 6.39ms | 8.97ms | 1.4× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.12ms | 5.21ms | 1.7× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 809.64ms | 964.42ms | 1.2× | 0.5% | PASS |
| ac_reads | `table_scan` | 917.56ms | 1.07s | 1.2× | 2.4% | PASS |
| ac_reads | `oltp_read_only` | 112.87ms | 124.22ms | 1.1× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.64ms | 29.47ms | 3.4× | 4.9% | PASS |
| ac_writes | `oltp_insert_ac` | 9.74ms | 38.41ms | 3.9× | 2.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.63ms | 44.46ms | 4.2× | 3.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.89ms | 33.30ms | 3.7× | 3.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.72ms | 38.97ms | 4.0× | 3.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.88ms | 38.89ms | 3.9× | 5.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.55ms | 34.61ms | 4.0× | 5.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.12ms | 43.25ms | 3.3× | 2.7% | PASS |

</details>

</details>

## Version-control latency

Wall time: 6m 8s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 28.95ms | 38.00ms | 76.2% | 2.1% | PASS |
| `status_dirty_many_tables` | 32.41ms | 42.00ms | 77.2% | 1.8% | PASS |
| `diff_regular_working_one_table` | 23.91ms | 33.00ms | 72.5% | 2.0% | PASS |
| `diff_regular_working_many_tables` | 35.86ms | 50.00ms | 71.7% | 1.9% | PASS |
| `diff_stat_working_many_tables` | 35.16ms | 48.00ms | 73.2% | 2.1% | PASS |
| `diff_schema_working_many_tables` | 35.65ms | 48.00ms | 74.3% | 1.4% | PASS |
| `branch_list_many_branches` | 16.00ms | 25.00ms | 64.0% | 2.3% | PASS |
| `branch_create_delete` | 17.64ms | 27.00ms | 65.4% | 1.6% | PASS |
| `at_literal_deep_history` | 17.62ms | 28.00ms | 62.9% | 1.9% | PASS |
| `diff_literal_deep_history` | 17.83ms | 28.00ms | 63.7% | 2.4% | PASS |
| `history_literal_deep_history` | 18.54ms | 30.00ms | 61.8% | 2.4% | PASS |
| `checkout_branch_clean` | 27.59ms | 43.00ms | 64.2% | 1.2% | PASS |
| `merge_data_no_conflicts` | 20.22ms | 33.00ms | 61.3% | 1.7% | PASS |
| `merge_data_secondary_index` | 818.42ms | 944.00ms | 86.7% | 1.0% | PASS |
| `merge_schema_no_conflicts` | 16.40ms | 24.00ms | 68.3% | 1.8% | PASS |
| `merge_data_conflicts` | 23.70ms | 33.00ms | 71.8% | 1.5% | PASS |
| `merge_data_conflicts_with_resolve` | 25.03ms | 34.00ms | 73.6% | 1.3% | PASS |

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
| copy_fsync | candidate | 413.576 | 412.686–545.829 | 38.800 | 241.79 | 107968266 |
| push_initial | candidate | 803.010 | 797.436–811.892 | 427.875 | 124.53 | 107956772 |
| clone_initial | candidate | 925.994 | 924.402–944.209 | 554.891 | 107.99 | 108475035 |
| push_noop | candidate | 0.702 | 0.649–0.817 | 0.271 | — | 0 |
| fetch_noop | candidate | 0.153 | 0.138–0.200 | 0.154 | — | 0 |
| push_incremental | candidate | 195.157 | 193.679–201.375 | 174.313 | 5.12 | 7909775 |
| fetch_incremental | candidate | 93.372 | 92.236–96.259 | 75.311 | 10.71 | 7910084 |
| pull_fast_forward | candidate | 87.213 | 86.001–90.156 | 67.171 | 11.47 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.52 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 90.94 | 295.173 | 109.784 | 47260 | 2337 |
| push_noop | candidate | 46.10 | 0.073 | 0.000 | 26 | 2 |
| fetch_noop | candidate | 46.10 | 0.135 | 0.000 | 40 | 0 |
| push_incremental | candidate | 46.10 | 96.727 | 7.910 | 22378 | 125 |
| fetch_incremental | candidate | 46.10 | 34.472 | 7.910 | 10808 | 124 |
| pull_fast_forward | candidate | 46.10 | 26.497 | 7.911 | 7031 | 126 |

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
| copy_fsync | candidate | 4153.828 | 3165.829–4167.539 | 585.625 | 240.74 | 1087718031 |
| push_initial | candidate | 6564.669 | 6492.633–7441.575 | 3821.070 | 152.33 | 1079566275 |
| clone_initial | candidate | 5363.658 | 5358.101–5413.168 | 5319.419 | 186.44 | 1102407326 |
| push_noop | candidate | 0.487 | 0.480–0.512 | 0.259 | — | 0 |
| fetch_noop | candidate | 0.105 | 0.099–0.107 | 0.107 | — | 0 |
| push_incremental | candidate | 790.981 | 789.164–791.877 | 787.435 | 1.26 | 15806003 |
| fetch_incremental | candidate | 195.492 | 193.240–197.173 | 193.379 | 5.12 | 15806513 |
| pull_fast_forward | candidate | 194.859 | 188.623–195.585 | 192.090 | 5.13 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.36 | 2091.501 | 1087.622 | 263406 | 20541 |
| clone_initial | candidate | 123.96 | 3521.236 | 1132.819 | 613142 | 32243 |
| push_noop | candidate | 47.33 | 0.078 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 47.33 | 0.137 | 0.000 | 40 | 0 |
| push_incremental | candidate | 48.38 | 617.689 | 15.928 | 150027 | 313 |
| fetch_incremental | candidate | 50.48 | 62.393 | 15.928 | 13934 | 313 |
| pull_fast_forward | candidate | 50.41 | 62.326 | 15.929 | 13930 | 315 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.

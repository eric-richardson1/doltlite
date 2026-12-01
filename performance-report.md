# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-01 00:40 UTC
>
> Commit: [`3dd9504feb5c1d0b4595f4dfd923c94d30ab2534`](https://github.com/dolthub/doltlite/commit/3dd9504feb5c1d0b4595f4dfd923c94d30ab2534)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/eric-richardson1/doltlite/actions/runs/46531166776)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.34s | 9.25s | 1.1× | 2.0% | **PASS** |
| Writes | 1.57s | 2.55s | 1.6× | 1.5% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.14s | 9.26s | 1.0× | 1.4% | **PASS** |
| Writes | 4.20s | 4.14s | 1.0× | 4.0% | **PASS** |
| Autocommit writes | 827.60ms | 2.27s | 2.7× | 5.5% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 5.5× and 5.0× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.47s | 2.81s | 1.1× | 1.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.36s | 2.50s | 1.1× | 2.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.74s | 1.98s | 1.1× | 2.4% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.77s | 1.95s | 1.1× | 2.6% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 369.05ms | 641.20ms | 1.7× | 0.8% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 498.41ms | 745.48ms | 1.5× | 1.6% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 349.24ms | 578.41ms | 1.7× | 1.4% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 357.11ms | 585.59ms | 1.6× | 1.9% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.67s | 2.85s | 1.1× | 0.8% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.61s | 2.56s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 1.79s | 1.87s | 1.0× | 1.8% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.07s | 1.98s | 1.0× | 2.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 937.37ms | 985.46ms | 1.1× | 1.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.41s | 1.28s | 0.9× | 10.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 976.53ms | 967.38ms | 1.0× | 4.5% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 876.44ms | 900.64ms | 1.0× | 3.9% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.45s | 2.76s | 1.1× | 1.0% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.54s | 2.59s | 1.0× | 1.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.69s | 1.88s | 1.1× | 2.2% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.76s | 1.95s | 1.1× | 1.8% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 243.23ms | 704.49ms | 2.9× | 4.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 170.73ms | 565.68ms | 3.3× | 14.3% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 214.56ms | 491.27ms | 2.3× | 4.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 199.08ms | 504.67ms | 2.5× | 6.4% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.46ms | 25.11ms | 1.2× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 9.41ms | 11.85ms | 1.3× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 8.68ms | 10.79ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.37ms | 2.87ms | 1.2× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.23ms | 3.87ms | 1.2× | 1.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.41ms | 4.46ms | 1.3× | 1.9% | PASS |
| mem_reads | `select_random_points` | 9.71ms | 11.09ms | 1.1× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 3.91ms | 4.35ms | 1.1× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 6.19ms | 9.15ms | 1.5× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 30.06ms | 33.92ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 5.19ms | 8.01ms | 1.5× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 2.83ms | 5.24ms | 1.9× | 1.2% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 1.21s | 1.2× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.25s | 1.36s | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 95.92ms | 115.49ms | 1.2× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.43ms | 233.52ms | 1.7× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 12.71ms | 21.84ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 46.60ms | 91.87ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 30.55ms | 54.95ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 40.09ms | 68.18ms | 1.7× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 19.40ms | 43.13ms | 2.2× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 21.00ms | 31.05ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 60.27ms | 96.66ms | 1.6× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 51.61ms | 31.75ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 13.10ms | 13.06ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 12.73ms | 11.99ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 2.89ms | 3.11ms | 1.1× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.75ms | 4.14ms | 1.1× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 6.94ms | 5.63ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_points` | 14.22ms | 12.75ms | 0.9× | 0.7% | PASS |
| file_reads | `select_random_ranges` | 7.21ms | 5.14ms | 0.7× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 9.58ms | 10.00ms | 1.0× | 0.8% | PASS |
| file_reads | `groupby_scan` | 30.63ms | 34.09ms | 1.1× | 0.4% | PASS |
| file_reads | `index_join` | 7.26ms | 8.63ms | 1.2× | 1.1% | PASS |
| file_reads | `index_join_scan` | 3.32ms | 5.53ms | 1.7× | 1.4% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.22s | 1.1× | 0.3% | PASS |
| file_reads | `table_scan` | 1.29s | 1.36s | 1.1× | 0.3% | PASS |
| file_reads | `oltp_read_only` | 139.29ms | 124.55ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 191.53ms | 290.22ms | 1.5× | 1.1% | PASS |
| file_writes | `oltp_insert` | 28.72ms | 37.34ms | 1.3× | 2.8% | PASS |
| file_writes | `oltp_update_index` | 151.78ms | 149.53ms | 1.0× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 122.37ms | 100.99ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_delete_insert` | 129.84ms | 122.09ms | 0.9× | 0.9% | PASS |
| file_writes | `oltp_write_only` | 96.35ms | 84.30ms | 0.9× | 0.8% | PASS |
| file_writes | `types_delete_insert` | 82.23ms | 64.33ms | 0.8× | 4.0% | PASS |
| file_writes | `oltp_read_write` | 134.54ms | 136.66ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 30.63ms | 31.40ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 10.58ms | 12.80ms | 1.2× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 10.22ms | 11.67ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 3.06ms | 1.2× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.51ms | 4.08ms | 1.2× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 4.83ms | 5.51ms | 1.1× | 1.3% | PASS |
| ac_reads | `select_random_points` | 11.76ms | 12.47ms | 1.1× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 5.18ms | 5.10ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 7.40ms | 9.93ms | 1.3× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 30.02ms | 33.82ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 6.13ms | 8.38ms | 1.4× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.12ms | 5.41ms | 1.7× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 1.02s | 1.18s | 1.2× | 0.7% | PASS |
| ac_reads | `table_scan` | 1.20s | 1.32s | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_read_only` | 105.93ms | 121.52ms | 1.1× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.49ms | 76.89ms | 2.7× | 4.5% | PASS |
| ac_writes | `oltp_insert_ac` | 30.55ms | 86.19ms | 2.8× | 4.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.05ms | 100.77ms | 3.1× | 4.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.58ms | 81.33ms | 2.8× | 2.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.35ms | 89.97ms | 3.0× | 3.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.45ms | 90.26ms | 3.0× | 3.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.60ms | 82.69ms | 2.9× | 4.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.16ms | 96.40ms | 2.8× | 4.3% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.45ms | 29.71ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 13.83ms | 12.75ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 12.72ms | 12.10ms | 1.0× | 3.3% | PASS |
| mem_reads | `oltp_order_range` | 2.80ms | 2.83ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.58ms | 3.64ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.16ms | 5.26ms | 1.7× | 2.1% | PASS |
| mem_reads | `select_random_points` | 17.36ms | 17.39ms | 1.0× | 2.0% | PASS |
| mem_reads | `select_random_ranges` | 5.25ms | 5.14ms | 1.0× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 5.93ms | 8.19ms | 1.4× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 29.26ms | 29.96ms | 1.0× | 1.6% | PASS |
| mem_reads | `index_join` | 9.36ms | 8.52ms | 0.9× | 4.1% | PASS |
| mem_reads | `index_join_scan` | 3.63ms | 5.88ms | 1.6× | 3.7% | PASS |
| mem_reads | `types_table_scan` | 908.31ms | 1.06s | 1.2× | 2.1% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.19s | 1.0× | 3.5% | PASS |
| mem_reads | `oltp_read_only` | 128.56ms | 116.13ms | 0.9× | 2.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.43ms | 263.21ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 14.15ms | 27.57ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_update_index` | 62.46ms | 115.79ms | 1.9× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 46.10ms | 63.54ms | 1.4× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 49.07ms | 82.84ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 25.65ms | 42.85ms | 1.7× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 35.33ms | 46.38ms | 1.3× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 86.21ms | 103.31ms | 1.2× | 4.2% | PASS |
| file_reads | `oltp_point_select` | 97.02ms | 46.20ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 22.07ms | 14.54ms | 0.7× | 2.6% | PASS |
| file_reads | `oltp_sum_range` | 20.03ms | 13.91ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 3.67ms | 3.08ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.49ms | 3.85ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 10.45ms | 7.01ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_points` | 25.00ms | 19.34ms | 0.8× | 0.8% | PASS |
| file_reads | `select_random_ranges` | 12.75ms | 6.99ms | 0.5× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 13.38ms | 9.92ms | 0.7× | 1.4% | PASS |
| file_reads | `groupby_scan` | 30.52ms | 30.26ms | 1.0× | 1.3% | PASS |
| file_reads | `index_join` | 13.53ms | 9.59ms | 0.7× | 2.7% | PASS |
| file_reads | `index_join_scan` | 4.22ms | 6.09ms | 1.4× | 2.4% | PASS |
| file_reads | `types_table_scan` | 953.52ms | 1.07s | 1.1× | 3.9% | PASS |
| file_reads | `table_scan` | 1.17s | 1.18s | 1.0× | 3.4% | PASS |
| file_reads | `oltp_read_only` | 224.37ms | 139.56ms | 0.6× | 1.9% | PASS |
| file_writes | `oltp_bulk_insert` | 285.22ms | 354.10ms | 1.2× | 10.1% | PASS |
| file_writes | `oltp_insert` | 30.73ms | 52.65ms | 1.7× | 5.0% | PASS |
| file_writes | `oltp_update_index` | 193.47ms | 214.16ms | 1.1× | 13.2% | PASS |
| file_writes | `oltp_update_non_index` | 161.89ms | 126.33ms | 0.8× | 10.2% | PASS |
| file_writes | `oltp_delete_insert` | 212.43ms | 155.83ms | 0.7× | 7.1% | PASS |
| file_writes | `oltp_write_only` | 146.20ms | 111.06ms | 0.8× | 25.7% | PASS |
| file_writes | `types_delete_insert` | 157.56ms | 95.34ms | 0.6× | 5.5% | PASS |
| file_writes | `oltp_read_write` | 218.83ms | 174.29ms | 0.8× | 20.9% | PASS |
| ac_reads | `oltp_point_select` | 52.50ms | 46.89ms | 0.9× | 3.1% | PASS |
| ac_reads | `oltp_range_select` | 16.89ms | 14.50ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_sum_range` | 15.81ms | 13.90ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 3.31ms | 3.09ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.04ms | 3.85ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.81ms | 7.04ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_points` | 24.13ms | 20.01ms | 0.8× | 5.4% | PASS |
| ac_reads | `select_random_ranges` | 8.11ms | 6.97ms | 0.9× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 8.57ms | 9.88ms | 1.2× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 29.51ms | 30.05ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 11.12ms | 9.58ms | 0.9× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.77ms | 6.02ms | 1.6× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 901.43ms | 1.06s | 1.2× | 2.1% | PASS |
| ac_reads | `table_scan` | 1.29s | 1.22s | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 160.64ms | 143.00ms | 0.9× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.42ms | 59.38ms | 2.9× | 26.8% | PASS |
| ac_writes | `oltp_insert_ac` | 22.11ms | 70.56ms | 3.2× | 17.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.39ms | 79.85ms | 3.7× | 14.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.64ms | 62.98ms | 3.6× | 8.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.71ms | 74.82ms | 3.4× | 13.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.61ms | 74.77ms | 3.6× | 11.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.99ms | 65.98ms | 3.5× | 13.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.86ms | 77.34ms | 2.8× | 18.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.19ms | 22.14ms | 1.2× | 2.4% | PASS |
| mem_reads | `oltp_range_select` | 8.72ms | 9.18ms | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 8.29ms | 8.88ms | 1.1× | 3.4% | PASS |
| mem_reads | `oltp_order_range` | 1.85ms | 2.05ms | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.38ms | 2.55ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.46ms | 4.29ms | 1.7× | 2.3% | PASS |
| mem_reads | `select_random_points` | 14.31ms | 13.83ms | 1.0× | 3.8% | PASS |
| mem_reads | `select_random_ranges` | 4.11ms | 3.97ms | 1.0× | 3.2% | PASS |
| mem_reads | `covering_index_scan` | 4.12ms | 6.34ms | 1.5× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 20.87ms | 21.27ms | 1.0× | 2.0% | PASS |
| mem_reads | `index_join` | 7.76ms | 7.87ms | 1.0× | 2.7% | PASS |
| mem_reads | `index_join_scan` | 2.58ms | 5.54ms | 2.2× | 7.4% | PASS |
| mem_reads | `types_table_scan` | 741.33ms | 856.65ms | 1.2× | 1.1% | PASS |
| mem_reads | `table_scan` | 823.70ms | 935.08ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 77.75ms | 81.39ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 145.25ms | 216.27ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 11.25ms | 23.06ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 41.83ms | 90.14ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 31.73ms | 52.03ms | 1.6× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 30.52ms | 59.22ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 16.65ms | 32.96ms | 2.0× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 22.35ms | 32.96ms | 1.5× | 3.3% | PASS |
| mem_writes | `oltp_read_write` | 49.66ms | 71.77ms | 1.4× | 1.2% | PASS |
| file_reads | `oltp_point_select` | 71.50ms | 35.34ms | 0.5× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 14.79ms | 10.48ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 15.61ms | 10.75ms | 0.7× | 3.1% | PASS |
| file_reads | `oltp_order_range` | 2.86ms | 2.40ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.33ms | 2.85ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 8.44ms | 5.94ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_points` | 20.90ms | 15.48ms | 0.7× | 3.1% | PASS |
| file_reads | `select_random_ranges` | 10.03ms | 5.58ms | 0.6× | 2.2% | PASS |
| file_reads | `covering_index_scan` | 10.03ms | 7.75ms | 0.8× | 2.6% | PASS |
| file_reads | `groupby_scan` | 22.37ms | 21.98ms | 1.0× | 1.6% | PASS |
| file_reads | `index_join` | 10.86ms | 7.93ms | 0.7× | 3.4% | PASS |
| file_reads | `index_join_scan` | 3.17ms | 4.75ms | 1.5× | 1.8% | PASS |
| file_reads | `types_table_scan` | 680.29ms | 781.78ms | 1.1× | 1.1% | PASS |
| file_reads | `table_scan` | 769.86ms | 864.70ms | 1.1× | 1.1% | PASS |
| file_reads | `oltp_read_only` | 149.60ms | 96.71ms | 0.6× | 1.8% | PASS |
| file_writes | `oltp_bulk_insert` | 199.46ms | 259.98ms | 1.3× | 3.2% | PASS |
| file_writes | `oltp_insert` | 19.23ms | 42.85ms | 2.2× | 10.8% | PASS |
| file_writes | `oltp_update_index` | 140.73ms | 161.21ms | 1.1× | 2.8% | PASS |
| file_writes | `oltp_update_non_index` | 120.36ms | 105.14ms | 0.9× | 6.3% | PASS |
| file_writes | `oltp_delete_insert` | 144.72ms | 123.25ms | 0.9× | 3.6% | PASS |
| file_writes | `oltp_write_only` | 100.25ms | 78.63ms | 0.8× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 101.71ms | 69.04ms | 0.7× | 5.4% | PASS |
| file_writes | `oltp_read_write` | 150.08ms | 127.29ms | 0.8× | 6.5% | PASS |
| ac_reads | `oltp_point_select` | 40.45ms | 37.90ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_range_select` | 12.38ms | 11.17ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_sum_range` | 12.10ms | 10.92ms | 0.9× | 2.7% | PASS |
| ac_reads | `oltp_order_range` | 2.51ms | 2.39ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 2.75ms | 2.75ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_index_scan` | 4.18ms | 5.55ms | 1.3× | 2.5% | PASS |
| ac_reads | `select_random_points` | 15.91ms | 14.88ms | 0.9× | 3.8% | PASS |
| ac_reads | `select_random_ranges` | 6.04ms | 5.66ms | 0.9× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 5.84ms | 7.46ms | 1.3× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 20.53ms | 21.05ms | 1.0× | 1.7% | PASS |
| ac_reads | `index_join` | 8.42ms | 7.80ms | 0.9× | 2.7% | PASS |
| ac_reads | `index_join_scan` | 2.82ms | 4.74ms | 1.7× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 673.17ms | 779.03ms | 1.2× | 1.4% | PASS |
| ac_reads | `table_scan` | 766.69ms | 860.92ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_read_only` | 115.33ms | 107.34ms | 0.9× | 2.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.41ms | 51.91ms | 2.0× | 3.7% | PASS |
| ac_writes | `oltp_insert_ac` | 28.62ms | 61.72ms | 2.2× | 5.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.79ms | 70.81ms | 2.5× | 4.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.41ms | 56.54ms | 2.3× | 4.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.18ms | 63.15ms | 2.2× | 2.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.31ms | 61.76ms | 2.3× | 5.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.47ms | 58.19ms | 2.8× | 6.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.37ms | 67.19ms | 2.2× | 2.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.32ms | 24.15ms | 1.1× | 3.6% | PASS |
| mem_reads | `oltp_range_select` | 11.62ms | 12.25ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 10.93ms | 12.14ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_order_range` | 2.33ms | 2.42ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_distinct_range` | 2.88ms | 2.92ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 3.03ms | 4.47ms | 1.5× | 2.9% | PASS |
| mem_reads | `select_random_points` | 17.77ms | 20.43ms | 1.2× | 3.2% | PASS |
| mem_reads | `select_random_ranges` | 4.69ms | 5.45ms | 1.2× | 2.6% | PASS |
| mem_reads | `covering_index_scan` | 4.07ms | 6.37ms | 1.6× | 3.8% | PASS |
| mem_reads | `groupby_scan` | 22.69ms | 23.98ms | 1.1× | 1.4% | PASS |
| mem_reads | `index_join` | 4.91ms | 7.98ms | 1.6× | 5.3% | PASS |
| mem_reads | `index_join_scan` | 2.90ms | 5.16ms | 1.8× | 5.1% | PASS |
| mem_reads | `types_table_scan` | 756.12ms | 821.38ms | 1.1× | 3.3% | PASS |
| mem_reads | `table_scan` | 818.05ms | 906.77ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 83.67ms | 95.30ms | 1.1× | 2.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.91ms | 213.43ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 11.49ms | 21.34ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 43.31ms | 81.71ms | 1.9× | 2.5% | PASS |
| mem_writes | `oltp_update_non_index` | 34.02ms | 56.24ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 31.18ms | 60.08ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 16.70ms | 36.81ms | 2.2× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 19.82ms | 32.52ms | 1.6× | 3.4% | PASS |
| mem_writes | `oltp_read_write` | 52.68ms | 83.48ms | 1.6× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 72.23ms | 37.10ms | 0.5× | 2.2% | PASS |
| file_reads | `oltp_range_select` | 16.73ms | 13.69ms | 0.8× | 2.7% | PASS |
| file_reads | `oltp_sum_range` | 16.11ms | 13.38ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 2.85ms | 2.50ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.48ms | 3.12ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 8.57ms | 5.50ms | 0.6× | 2.0% | PASS |
| file_reads | `select_random_points` | 21.72ms | 20.21ms | 0.9× | 2.1% | PASS |
| file_reads | `select_random_ranges` | 10.16ms | 6.87ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 10.15ms | 7.64ms | 0.8× | 2.2% | PASS |
| file_reads | `groupby_scan` | 23.12ms | 24.15ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 8.38ms | 8.39ms | 1.0× | 3.3% | PASS |
| file_reads | `index_join_scan` | 3.63ms | 4.95ms | 1.4× | 4.2% | PASS |
| file_reads | `types_table_scan` | 754.05ms | 809.62ms | 1.1× | 3.1% | PASS |
| file_reads | `table_scan` | 952.40ms | 906.38ms | 1.0× | 2.8% | PASS |
| file_reads | `oltp_read_only` | 168.79ms | 117.04ms | 0.7× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 190.96ms | 252.06ms | 1.3× | 2.7% | PASS |
| file_writes | `oltp_insert` | 19.46ms | 30.21ms | 1.6× | 3.3% | PASS |
| file_writes | `oltp_update_index` | 141.43ms | 139.19ms | 1.0× | 4.0% | PASS |
| file_writes | `oltp_update_non_index` | 120.89ms | 99.71ms | 0.8× | 4.5% | PASS |
| file_writes | `oltp_delete_insert` | 121.09ms | 114.27ms | 0.9× | 2.9% | PASS |
| file_writes | `oltp_write_only` | 85.86ms | 77.47ms | 0.9× | 5.9% | PASS |
| file_writes | `types_delete_insert` | 75.95ms | 65.01ms | 0.9× | 4.2% | PASS |
| file_writes | `oltp_read_write` | 120.80ms | 122.73ms | 1.0× | 3.8% | PASS |
| ac_reads | `oltp_point_select` | 35.93ms | 36.28ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 12.30ms | 13.24ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 11.67ms | 12.90ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 2.37ms | 2.50ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 2.93ms | 3.00ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 4.62ms | 5.44ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_points` | 17.07ms | 20.05ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 6.20ms | 6.71ms | 1.1× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 5.97ms | 7.44ms | 1.2× | 2.0% | PASS |
| ac_reads | `groupby_scan` | 22.14ms | 23.86ms | 1.1× | 1.6% | PASS |
| ac_reads | `index_join` | 6.05ms | 8.13ms | 1.3× | 2.5% | PASS |
| ac_reads | `index_join_scan` | 3.12ms | 4.77ms | 1.5× | 3.9% | PASS |
| ac_reads | `types_table_scan` | 705.07ms | 791.09ms | 1.1× | 1.8% | PASS |
| ac_reads | `table_scan` | 822.23ms | 905.89ms | 1.1× | 2.1% | PASS |
| ac_reads | `oltp_read_only` | 106.98ms | 112.11ms | 1.0× | 1.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.96ms | 53.41ms | 2.4× | 5.5% | PASS |
| ac_writes | `oltp_insert_ac` | 25.77ms | 62.98ms | 2.4× | 6.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.38ms | 70.98ms | 2.6× | 6.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.28ms | 58.89ms | 2.8× | 5.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.45ms | 66.53ms | 2.6× | 4.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.70ms | 63.26ms | 2.6× | 7.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.44ms | 60.31ms | 2.4× | 8.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.10ms | 68.32ms | 2.5× | 7.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 6m 45s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 25.71ms | 38.00ms | 67.7% | 1.4% | PASS |
| `status_dirty_many_tables` | 27.76ms | 42.00ms | 66.1% | 1.5% | PASS |
| `diff_regular_working_one_table` | 21.14ms | 33.00ms | 64.1% | 1.2% | PASS |
| `diff_regular_working_many_tables` | 32.19ms | 50.00ms | 64.4% | 1.2% | PASS |
| `diff_stat_working_many_tables` | 32.42ms | 48.00ms | 67.5% | 1.6% | PASS |
| `diff_schema_working_many_tables` | 31.94ms | 48.00ms | 66.5% | 1.0% | PASS |
| `branch_list_many_branches` | 15.91ms | 25.00ms | 63.6% | 1.5% | PASS |
| `branch_create_delete` | 16.86ms | 27.00ms | 62.4% | 1.7% | PASS |
| `at_literal_deep_history` | 17.29ms | 28.00ms | 61.7% | 1.3% | PASS |
| `diff_literal_deep_history` | 17.81ms | 28.00ms | 63.6% | 1.3% | PASS |
| `history_literal_deep_history` | 18.88ms | 30.00ms | 62.9% | 1.5% | PASS |
| `checkout_branch_clean` | 24.67ms | 43.00ms | 57.4% | 1.9% | PASS |
| `merge_data_no_conflicts` | 20.31ms | 33.00ms | 61.5% | 5.4% | PASS |
| `merge_data_secondary_index` | 781.39ms | 944.00ms | 82.8% | 2.9% | PASS |
| `merge_schema_no_conflicts` | 15.49ms | 24.00ms | 64.5% | 3.5% | PASS |
| `merge_data_conflicts` | 21.73ms | 33.00ms | 65.9% | 1.3% | PASS |
| `merge_data_conflicts_with_resolve` | 22.30ms | 34.00ms | 65.6% | 1.3% | PASS |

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
| copy_fsync | candidate | 460.744 | 410.705–524.613 | 32.023 | 217.04 | 107968266 |
| push_initial | candidate | 782.041 | 780.540–806.899 | 402.666 | 127.87 | 107956772 |
| clone_initial | candidate | 1075.662 | 900.919–2441.931 | 521.949 | 92.97 | 108475035 |
| push_noop | candidate | 0.655 | 0.591–16.121 | 0.346 | — | 0 |
| fetch_noop | candidate | 0.183 | 0.171–0.193 | 0.186 | — | 0 |
| push_incremental | candidate | 196.167 | 193.529–203.199 | 165.440 | 5.10 | 7909775 |
| fetch_incremental | candidate | 101.039 | 94.417–331.972 | 71.550 | 9.90 | 7910084 |
| pull_fast_forward | candidate | 94.132 | 90.072–150.478 | 63.416 | 10.62 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.53 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 90.79 | 295.056 | 109.784 | 47232 | 2337 |
| push_noop | candidate | 46.07 | 0.073 | 0.000 | 26 | 2 |
| fetch_noop | candidate | 46.07 | 0.135 | 0.000 | 40 | 0 |
| push_incremental | candidate | 46.07 | 96.632 | 7.910 | 22353 | 125 |
| fetch_incremental | candidate | 46.07 | 34.472 | 7.910 | 10808 | 124 |
| pull_fast_forward | candidate | 46.07 | 26.497 | 7.911 | 7031 | 126 |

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
| copy_fsync | candidate | 5435.128 | 4554.860–5442.387 | 317.488 | 183.99 | 1087718031 |
| push_initial | candidate | 7601.961 | 7528.579–7631.002 | 3912.753 | 131.55 | 1079566275 |
| clone_initial | candidate | 9658.669 | 9476.840–9695.777 | 5987.026 | 103.53 | 1102407326 |
| push_noop | candidate | 0.756 | 0.724–0.782 | 0.351 | — | 0 |
| fetch_noop | candidate | 0.168 | 0.152–0.299 | 0.170 | — | 0 |
| push_incremental | candidate | 950.141 | 928.343–956.065 | 898.709 | 1.05 | 15806003 |
| fetch_incremental | candidate | 260.290 | 250.498–264.411 | 188.279 | 3.84 | 15806513 |
| pull_fast_forward | candidate | 254.773 | 233.910–266.217 | 187.785 | 3.93 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.07 | 2091.437 | 1087.622 | 263390 | 20541 |
| clone_initial | candidate | 124.00 | 3516.063 | 1132.819 | 611936 | 32243 |
| push_noop | candidate | 47.30 | 0.078 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 47.30 | 0.137 | 0.000 | 40 | 0 |
| push_incremental | candidate | 48.22 | 615.955 | 15.928 | 149629 | 313 |
| fetch_incremental | candidate | 50.41 | 61.843 | 15.928 | 13800 | 313 |
| pull_fast_forward | candidate | 50.46 | 61.776 | 15.929 | 13796 | 315 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.

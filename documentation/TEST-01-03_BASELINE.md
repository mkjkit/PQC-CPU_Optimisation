# Stock OpenSSL 3.5.10 — ML-KEM-768 baseline (2026-12-24)
Scope: stock versus future QS optimised build of the same version; ML-KEM-768 only. No prior benchmark data or preset improvement target. Primary metrics: minimum, P50, P95, P99; retain other percentiles and maximum as evidence. Root cause of variability deferred.

## TEST-01: throughput
Run: results/stock/TEST-01/20261224T111131Z; script scripts/test-01-kem-baseline.sh. Five 10-second rounds per operation, elapsed time, single worker, warm-up.
| Round | KeyGen/s | Encaps/s | Decaps/s |
|---|---:|---:|---:|
|1|26878.3|48446.8|32094.5|
|2|26785.2|49808.1|32003.5|
|3|25542.4|49745.1|31669.6|
|4|25283.8|51393.7|32352.8|
|5|26207.3|50682.3|32969.8|

Reported perf stat: cycles 96508085776; instructions 392186260278; cache misses 17962572; task clock 30020.19 ms; elapsed 30.032824027 s; user 29.844990 s; sys 0.172282 s; reported context switches and migrations zero. IPC approximately 4.064. WSL counter validity not independently established. Combined workload, not per-operation counters.

## TEST-02: individual EVP operation latency
Run: results/stock/TEST-02/20261224T131941Z/summary.csv. Source benchmarks/primitives/mlkem768_latency.c; analysis scripts/analyse_mlkem_latency.py. Five blocks of 5000 measured exchanges, 1000 warm-up per block. Context setup excluded; shared secret comparison outside timing. User supplied pooled summary; raw CSV and correctness logs not independently inspected.
| Metric (us) | KeyGen | Encaps | Decaps |
|---|---:|---:|---:|
|Min|30.268|17.092|26.480|
|P1|30.709|17.273|26.650|
|P5|30.939|17.323|26.711|
|P25|31.520|17.444|26.881|
|P50|37.201|20.680|31.530|
|Mean|46.276|25.315|37.077|
|P95|81.728|41.860|63.352|
|P99|157.039|82.517|116.687|
|Max|5357.328|9634.697|1178.750|
|P50 minus min|6.933|3.588|5.050|
|P95 minus P50|44.527|21.180|31.822|
|P99 minus P50|119.838|61.837|85.157|

Near-minimum performance is repeatable; causes of higher latency remain unresolved. No optimisation claim.

## TEST-03: profiling
Attempted perf record -e cycles:u -F 999 --call-graph dwarf on stock speed benchmark. Failed to open event; perf_event_paranoid=2. No hotspot findings. Next: privileged diagnostic, then user-space profiling with lower sampling rate; software CPU-clock fallback if hardware sampling unavailable. No permanent security changes. Source mapping and operation-specific profiles remain to be reviewed.

## Evidence status
This Markdown report contains user-reported numerical evidence and graph source tables. Local raw logs, scripts, plots and Word report are not uploaded by this commit. No QS optimised executable yet.

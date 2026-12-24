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

## TEST-03D / TEST-04A-C — reviewed evidence, 2026-12-24
Elevated profiling succeeded: run 20261224T133401Z, 14715 samples, 118.200 MB, zero lost samples in report; /proc/schedstat unavailable. Approximate event count 96076125752. Profiled throughput 26740.0 / 48111.9 / 31580.3 ops/s (KeyGen/Encaps/Decaps). Combined workload, not per-operation attribution.

| Symbol | Self share (%) |
|---|---:|
| scalar_ntt |20.96|
| __KeccakF1600 |19.57|
| scalar_inverse_ntt |17.20|
| encrypt_cpa |11.27|
| matrix_expand |5.91|
| scalar_mult |3.44|
| decap |2.56|
| ossl_ml_kem_genkey |2.38|
| Remaining |16.71|

NTT pair 38.16%; top three 57.73%; top six 78.35%. Source crypto/ml_kem/ml_kem.c lines 835–857 and 867–890: in-place seven-stage transforms, 128 butterflies per stage, 896 total each; inverse final coefficient scaling. Barrett reduction at 806; reduce_once at 792. Assembly shows packed SSE2 arithmetic (pmullw, pmulhuw, paddw, psubd), not purely scalar. Forward 78 and inverse 93 disassembly lines referencing XMM; zero YMM/ZMM references in both supplied disassemblies. Static counts are not dynamic instruction counts. Directory search shows build.info and ml_kem.c only, no AVX-specific dispatch matches in that directory; not a whole-library audit. Next: operation-specific profiling, controlled kernel microbenchmark and correctness checks, then AVX2/AVX-512 evaluation. No optimisation implemented or speedup claimed. Latency variability causes deferred.

Reviewed archive TEST-04-NTT-Analysis.zip contains eight text files: profiling/stock/TEST-04/{forward-ntt-assembly.txt,inverse-ntt-assembly.txt,forward-ntt-source.txt,inverse-ntt-source.txt,implementation-dispatch.txt,mlkem-source-files.txt,ntt-function-map.txt}; results/stock/TEST-03/20261224T133401Z/function-profile.txt. Raw archive not included in this text commit.

## TEST-04D and TEST-05 — mathematical baseline and compiler architecture
Run TEST-04D 20261224T135846Z; TEST-05 20261224T140149Z. Five blocks of 5000 samples per operation, 1000 warmup iterations. Extracted stock mathematical code, not full libcrypto. All times microseconds. Min/P50/P95/P99 primary; mean and max retained.

| Run/build | Operation | Min | P50 | Mean | P95 | P99 | Max |
|---|---|---:|---:|---:|---:|---:|---:|
|04D stock|forward|2.394|2.435|2.956|3.386|3.707|1445.350|
|04D stock|inverse|2.755|2.796|3.331|3.967|4.308|1004.694|
|04D stock|combined|5.129|5.190|6.588|7.294|8.146|7929.707|
|05 stock|forward|2.394|2.435|3.039|3.246|3.718|1237.653|
|05 stock|inverse|2.755|2.795|3.462|3.817|4.328|1328.917|
|05 stock|combined|5.129|5.190|6.462|6.954|8.105|4256.246|
|05 avx2|forward|2.645|2.685|3.272|3.717|4.178|889.459|
|05 avx2|inverse|2.274|2.314|2.672|3.106|3.557|504.037|
|05 avx2|combined|4.899|4.950|5.813|6.743|7.805|933.076|
|05 avx512|forward|1.603|3.096|3.079|4.178|4.789|804.737|
|05 avx512|inverse|1.303|2.534|2.864|3.346|3.927|8786.641|
|05 avx512|combined|2.905|5.590|5.519|7.444|8.747|1743.839|
|05 native|forward|3.176|3.216|3.800|4.659|5.681|538.549|
|05 native|inverse|2.565|2.615|3.073|3.747|4.459|739.076|
|05 native|combined|5.731|5.801|6.884|8.376|10.570|1245.048|

All -O3. Stock -march=x86-64 -mtune=generic; AVX2 -march=x86-64-v3; AVX512 -march=x86-64-v4; native -march=native (automatic compile-time CPU detection, not runtime performance selection). AVX2 combined median reduction 4.62%; AVX512 minimum reduction 43.36%, median degradation 7.71%. AVX512 block variability retained; causes unknown. No source-level optimisation or production speedup claimed. Next TEST-06: function-specific compilation with equal translation-unit boundaries, independent reference correctness, batched timings and CPU counters. Evidence: summary.csv, TEST-04D-Mathematical-Source.zip, TEST-05-CPU-Architecture.zip; raw files not committed by this text update.

## TEST-06A — Function-specific compilation
Five blocks of 5000 samples per operation per combination, separate translation units, no LTO. Combined latency (microseconds):

| Forward/inverse | Min | P50 | P95 | P99 |
|---|---:|---:|---:|---:|
|stock/stock|5.190|5.260|6.883|8.406|
|stock/avx2|4.649|4.709|6.211|7.163|
|stock/avx512|4.869|4.949|6.562|7.604|
|avx2/stock|5.420|5.490|7.785|8.567|
|avx2/avx2|4.869|4.939|6.983|7.815|
|avx2/avx512|5.119|5.180|7.354|8.386|
|avx512/stock|3.106|5.962|7.925|9.168|
|avx512/avx2|5.310|5.371|7.214|8.847|
|avx512/avx512|5.741|5.811|7.875|9.709|

Selected stock/AVX2: median reduction 10.48%, P99 reduction 14.79%. Forward median 2.435 unchanged; inverse 2.875 to 2.315 us. Reported 540000 successful round-trip checks, 675000 latency values. Evidence TEST-06A-Function-Specific.zip; raw archive not committed. No mathematical source changes or production speedup claims. Next TEST-06B batched throughput and CPU counters, with setup overhead distinguished from kernel time. Independent reference correctness and constant-time validation outstanding.

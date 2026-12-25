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


## TEST-06B — Batched NTT CPU efficiency
Run 20261224T165645Z; TEST-06B-CPU-Efficiency.zip. Five rotated blocks, 1M iterations per workload, 10k warmup, deterministic 64-polynomial dataset, reference checks before timing. perf stat user cycles/instructions/cache misses. 80M timed transforms and 5M copy iterations.
| Forward/inverse | Combined ns/pair | Cycles/pair | Instructions/pair |
|---|---:|---:|---:|
| stock/stock | 1988.303 | 8943.2332 | 39864.8555 |
| avx2/avx2 | 1924.777 | 8172.358 | 36898.2976 |
| stock/avx2 | 1722.968 | 7779.9088 | 35591.2743 |
| avx512/avx512 | 2046.728 | 9330.918 | 42590.0082 |
Selected stock/AVX2: 13.34% time, 13.01% cycles, 10.72% instructions reduction. Forward/inverse ns respectively stock 883.5/1059.887, selected 949.4/857.507. Copy control 13.781 ns. Whole-process counters include setup/warmup; WSL PMU uncalibrated; batch medians not per-call percentiles. Variation root cause deferred.

## TEST-07A — Barrett mechanism
Evidence TEST-07A-Barrett-Analysis.zip. crypto/ml_kem/ml_kem.c: reduce_once subtracts q and selects with mask; reduce uses t=(x*5039)>>24, r=x-t*3329 then single correction. q=3329. Upstream contract x < q+2q² = 22167811; reduce_once x < 6658. Forward/inverse 896 butterflies each, 896/1152 full reductions and 1792/896 direct single corrections. Inverse includes 256 normalization products. Assembly already uses reciprocal multiplication and vector arithmetic. No GCC modification. Inverse product bound 3328*6657=22154496. 

## TEST-07B — Exhaustive arithmetic validation
Run 20261224T172329Z; TEST-07B-Reduction-Correctness.zip. Extracted stock_ntt.h vs x % 3329.
| Range | Inputs | Failures | Maximum preliminary remainder |
|---|---:|---:|---:|
| Single | 6658 | 0 | — |
| Product | 11075585 | 0 | 4903 |
| Extended | 22164482 | 0 | 6479 |
Total 33246725 comparisons per execution; normal and UBSan logs PASS. Maximum quotient error 1. Extended max 22164481, leaving 3329 inputs of upstream contract untested. Extracted masking macro differs from upstream context; not constant-time certification.

## TEST-07C — Alternative reduction formulations
Run 20261224T172835Z; TEST-07C-Reduction-Optimisation.zip. RED-01 stock; RED-02 subtract/add-back correction; RED-03 x % 3329u; RED-04 reciprocal floor(2^32/3329)=1290167. Four candidates × three architectures × five rotated blocks; 4096 inputs ×5000 repeats per block; 1,228,800,000 timed reductions. All candidates pass 22,164,482 inputs each; 88,657,928 comparisons. GCC executable checksum OK.
| Candidate | Scalar ns | Generic ns | AVX2 ns |
|---|---:|---:|---:|
| RED-01 | 0.840207 | 0.295767 | 0.211368 |
| RED-02 | 0.831258 | 0.270414 | 0.200982 |
| RED-03 | 0.751507 | 0.408836 | 0.126085 |
| RED-04 | 0.831699 | 0.272965 | 0.199882 |
AVX2 RED-03 40.35% amortized time reduction, cycles 0.88542→0.53522, instructions 2.94798→2.11824. Generic RED-02 8.57% improvement. RED-03 generic regression ~38.23%. AVX2 constant modulo uses compiler reciprocal arithmetic and packed 32-bit multiplication; fewer correction/rearrangement instructions plausibly explain result. Established technique, not novelty claim. No full NTT or TLS speedup established. Candidate UBSan and constant-time validation pending.
Next TEST-08A: full documented range correctness, independent forward/inverse output comparison with stock, boundary vectors, four formulations × generic/AVX2 independently; min/P50/P95/P99, then batched counters. Stock OpenSSL and original GCC unchanged. Scope only stock and QS OpenSSL 3.5.10 ML-KEM-768; no predetermined improvement target.


## TEST-08A — NTT correctness
Full range 0..22167810: four formulations, 88,671,244 comparisons PASS. Extracted NTT headers preserve twiddles, butterfly structure and normalization. RED02 replaces full and direct single correction; RED03/04 replace full reduction only. Generic and x86-64-v3, UBSan, 100000 random and 262 boundary polynomials per configuration; independent forward, inverse and round-trip comparisons against extracted stock. 8 configurations, 616009728 coefficient comparisons, zero mismatches. Not independent FIPS conformance or side-channel proof.

## TEST-08B — NTT performance
Run 20261224T174611Z. Separate translation units, -O3, no LTO or sanitizer, 5 rotated blocks of 5000 measured and 1000 warmup samples. 600000 latency measurements, 480000 round trips. Table cells min/P50/P95/P99 in microseconds.
| Variant | Forward | Inverse | Combined |
|---|---|---|---|
| stock_red1 | .931/.952/.962/1.112 | 1.092/1.122/1.133/1.322 | 2.033/2.063/2.074/2.435 |
| stock_red2 | .831/.852/.862/1.002 | 1.041/1.062/1.072/1.243 | 1.863/1.894/1.904/2.234 |
| stock_red3 | .991/1.012/1.022/1.132 | 1.001/1.022/1.032/1.122 | 1.974/2.013/2.024/2.235 |
| stock_red4 | .931/.942/.952/1.162 | 1.062/1.082/1.093/1.323 | 1.983/2.014/2.024/2.485 |
| avx2_red1 | 1.021/1.042/1.052/1.203 | .891/.902/.912/1.052 | 1.903/1.934/1.944/2.284 |
| avx2_red2 | .902/.932/.942/1.513 | .841/.862/.872/1.393 | 1.743/1.773/1.784/2.906 |
| avx2_red3 | .942/.962/1.002/1.262 | .781/.792/.832/1.032 | 1.713/1.743/1.813/2.304 |
| avx2_red4 | 1.031/1.052/1.073/1.383 | .871/.891/.912/1.132 | 1.893/1.924/1.964/2.534 |
Generic RED02 forward and AVX2 RED03 inverse selected. Absolute baseline changed from TEST06A; cause unresolved, compare within runs only.

## TEST-08C — Mixed function selection
Run 20261224T175507Z. Reuse separate objects, 6 configurations, 5 rotated blocks, 450000 latency values, 360000 round trips.
| Variant | Forward/inverse | Combined min/P50/P95/P99 (us) |
|---|---|---|
| base01 | generic R1/R1 | 2.033/2.064/2.074/2.485 |
| base02 | AVX2 R1/R1 | 1.903/1.934/2.114/2.665 |
| base03 | generic R1/AVX2 R1 | 1.813/1.843/1.854/2.385 |
| math01 | generic R2/R2 | 1.863/1.894/1.914/2.625 |
| math02 | AVX2 R3/R3 | 1.713/1.743/1.754/2.154 |
| qs_opt01 | generic R2/AVX2 R3 | 1.603/1.633/1.644/2.023 |
QS-OPT-01 reductions 21.15/20.88/20.73/18.59 percent. Mixed independent correctness still required.

## TEST-09 — Bounded lazy reduction
Run 20261224T180413Z, TEST-09-Lazy-NTT.zip (72 files, CRC PASS). RED05 modifies forward RED02 only: defer output correction at offsets 128,32,8; canonicalize even input at 64,16,4. Lazy range 0..6657, product <=22154496, within validated range. 1792 to 1408 direct corrections (21.43% count reduction). Two UBSan configurations each 77001216 coefficient comparisons PASS. 20 latency logs PASS; GCC checksum OK. 5 blocks of 5000 samples per variant.
| Variant | Forward min/P50/P95/P99 us | Inverse | Combined | Median process cycles | Instructions | Cache misses |
|---|---|---|---|---:|---:|---:|
| base01 | .931/.952/1.273/1.763 | 1.092/1.123/1.503/2.074 | 2.023/2.064/2.755/3.827 | 116334937 | 522536348 | 4917 |
| qs_opt01 | .831/.852/.862/1.032 | .781/.801/.832/.992 | 1.603/1.633/1.663/2.034 | 94347288 | 433294954 | 4577 |
| lazy_stock | .811/.832/.842/1.113 | .771/.792/.841/1.073 | 1.583/1.613/1.654/2.194 | 93681663 | 437723331 | 4896 |
| lazy_avx2 | .871/.892/.902/1.232 | .781/.792/.802/1.052 | 1.643/1.673/1.683/2.245 | 96328785 | 435779506 | 5046 |
Lazy generic vs QS-OPT-01: P50 -1.22%, P99 +7.87%, process cycles -0.71%, instructions +1.02%. Retain QS-OPT-01 for V1; defer lazy candidate. Baseline tails differ across runs; no cross-run causal claim. Counters include harness and WSL PMU is not independently calibrated.
V1 remaining: TEST10 SHAKE/Keccak focused screening, TEST11 integration, TEST12 ML-KEM-768 primitive validation, TEST13 TLS key exchange. Defer Montgomery, explicit SIMD rewrite, AVX512, butterfly fusion and other lower-priority kernels. Original GCC and stock source unchanged. No production speedup or certification claim.


## TEST-10A — Keccak profiling
Evidence TEST-10A-Keccak-Analysis.zip: 41 entries, CRC PASS, GCC checksum OK, stock source status empty. Runtime profiling: 14K samples, zero lost; forward NTT 21.59%, internal __KeccakF1600 20.21%, inverse NTT 17.15%, matrix_expand 6.24%. Wrapper KeccakF1600 0.12%. Stock x86-64 assembly selected. SHAKE128/256 whole-process counters respectively 123393500442/125717306496 cycles and 629309401019/642550831971 instructions, approximately 30 seconds each; not per-permutation costs.

## TEST-10B — Architecture compatibility
Evidence TEST-10B-KECCAK-Candidates.zip, run 20261224T182806Z: 38 entries, CRC PASS, GCC checksum OK, stock source status empty. AVX2, AVX512VL and AVX512 generated objects expose SHA3_absorb and SHA3_squeeze. Static YMM/ZMM/VPROL/VPTERNLOG references: AVX2 147/0/0/0; AVX512VL 133/0/8/14; AVX512 0/156/12/24. Stock generator emitted shell option warnings; retain installed stock baseline. No candidate runtime correctness or performance test executed.
OpenSSL crypto/sha/build.info explicitly states these alternative generators are not yet used and do not support multi-squeeze. ML-KEM matrix rejection sampling requires continued XOF output. Direct substitution is not justified.

**This does not mean Keccak optimisation is ineffective. It means we have identified a compatibility limitation that requires a separate, properly validated engineering effort.**

Future research: preserve SHAKE state across repeated squeezes, validate split versus continuous output, known-answer vectors, ML-KEM conformance, CPU dispatch and side-channel properties before benchmarking. TEST-10C deferred, not failed. V1 retains stock Keccak and QS-OPT-01 (generic RED02 forward, AVX2 RED03 inverse). TEST-11 integration next, then TEST-12 primitive and TEST-13 TLS benchmarking. No production speedup claim yet.


## TEST-11 — QS-OPT-01 integration
TEST-11A-Integration-Source.zip (10 entries) and QS-OPT-01-TEST11.patch: generic RED02 forward NTT, GCC x86-64-v3 RED03 inverse NTT including normalization, runtime CPU capability check and original inverse fallback. Stock Keccak and global compiler flags retained. Shared ML-KEM routines can affect other parameter sets; only ML-KEM-768 performance evaluated. TEST-11B build and full test suite reported passed by operator; separate integration evidence archive not supplied, so independent full-suite verification remains pending.

## TEST-12A — Primitive throughput
TEST-12A-Stock-vs-QS.zip (26 entries, CRC PASS). Five 10-second blocks per operation, median operations/s:
| Operation | Stock | QS-V1 | Increase |
|---|---:|---:|---:|
| KeyGen | 38416.9 | 39167.2 | 1.95% |
| Encapsulation | 70005.6 | 78448.0 | 12.06% |
| Decapsulation | 45436.4 | 49869.9 | 9.76% |
Encapsulation and decapsulation improved in all five blocks; key generation in three. Reciprocal throughput is not directly measured operation latency.

## TEST-12B/C — Primitive latency and fixed-workload CPU
TEST-12BC-Stock-vs-QS.zip (69 entries, CRC PASS). Five blocks per build, 5000 measured plus 1000 warmup iterations each, separate latency and CPU runs. Latency in microseconds:
| Operation | Metric | Stock | QS-V1 |
|---|---|---:|---:|
| KeyGen | Min/P50/P95/P99 | 23.285/26.130/32.282/45.257 | 22.594/25.970/30.979/44.555 |
| Encaps | Min/P50/P95/P99 | 13.205/14.107/16.040/26.861 | 11.763/13.316/14.237/24.807 |
| Decaps | Min/P50/P95/P99 | 20.479/21.701/24.246/37.712 | 18.405/20.839/21.912/34.256 |
Sum of mean primitive latencies 63.572 to 59.144 us, 6.96% reduction (not TLS latency).
| Whole-process metric per iteration | Stock | QS-V1 | Change |
|---|---:|---:|---:|
| Cycles | 280384.727 | 259856.088 | -7.32% |
| Instructions | 1168687.234 | 1091436.726 | -6.61% |
| Cache misses | 19.549 | 20.225 | +3.46% |
| IPC | 4.168 | 4.200 | +0.77% |
Counters include harness and warmup; WSL PMU not independently calibrated.
Encapsulation outlier: QS block 1 sample 2691, 1178.422 us, one of 25000 (0.004%), next highest 143.123 us. Full QS mean/max/SD 13.076844/1178.422/7.903301 us; supplementary exclusion of that one observation (n=24999) 13.030228/143.123/2.852539 us. Stock 14.616437/166.001/3.102964 us. Raw evidence and primary statistics unchanged; cause unknown.

## TEST-13 — Fresh TLS 1.3
TEST-13-TLS-Stock-vs-QS.zip (53 entries, CRC PASS). Independently recalculated 30000 raw samples, 15/15 formal logs PASS, 5/5 smoke logs PASS including bidirectional stock/QS interoperability. GCC checksum OK, stock source status empty, client libssl/libcrypto linking matches respective installs. Persistent C client times SSL_connect only, excludes TCP connect and process startup; verifies peer, hostname, TLS1.3, negotiated group and no session reuse. Loopback, sequential fresh connections, same ECDSA P-256 certificate and TLS_AES_256_GCM_SHA384; five rotating blocks of 2000 measured + 200 warmup per configuration.
| Metric (us) | Classical stock | Hybrid stock | Hybrid QS | Total hybrid reduction |
|---|---:|---:|---:|---:|
| Min | 515.133 | 566.181 | 571.792 | -0.99% |
| P50 | 602.406 | 721.119 | 706.690 | 2.00% |
| P95 | 798.099 | 917.960 | 915.901 | 0.22% |
| P99 | 1016.377 | 1095.283 | 1139.306 | -4.02% |
| Mean | 638.052 | 747.499 | 734.496 | 1.74% |
| Max | 3439.846 | 2100.006 | 1934.196 | 7.90% |
| SD | 97.401 | 99.058 | 104.149 | -5.14% |
Median hybrid penalty 19.71% to 17.31%; additional median overhead reduction 12.15% (118.714 to 104.284 us). Mean penalty 17.15% to 15.12%; additional mean overhead reduction 11.88%. These are differences relative to classical baseline, not isolated cryptographic timings.
| Block | Stock hybrid P50 us | QS hybrid P50 us |
|---|---:|---:|
| 1 | 740.293 | 694.596 |
| 2 | 744.063 | 736.932 |
| 3 | 709.049 | 706.449 |
| 4 | 706.950 | 705.698 |
| 5 | 708.869 | 696.721 |
Median improves all five blocks; mean four of five. P99 and SD worsen overall; no uniform tail improvement claim. No WAN, concurrent workload, resumption, signatures or production security qualification. Server runtime identity not independently attested by archive. V1 experimental performance campaign concluded; defer Keccak multi-squeeze, variability/DevOps, independent KAT, invalid ciphertext, side-channel and production conformance qualification.


## TEST-11B — Evidence closure
Configured OpenSSL regression suite PASS: 349 recipe files, 4530 reported tests, 629 seconds, no reported failures. TEST-11B-QS-OpenSSL-Integration.zip supplied; FIPS/external tests skipped as configured. Supersedes earlier pending evidence status; not FIPS certification.

## TEST-14A-01 — Actual CPU execution time (completed)
Evidence: TEST-14A-01-CPU-Execution-Time-R02.zip, 59 entries, CRC PASS; ten logs report 101000 verified exchanges each. Five alternating-order blocks per build, 100000 measured + 1000 warmup per block, one million measured exchanges and 3030000 primitive operations including warmup. Same stock/QS OpenSSL 3.5.10 and GCC; dedicated benchmark changes sample count only. WSL environment. GNU Time user+system and perf task-clock:u, whole process including harness, warmup, CSV and verification; perf also includes timing wrapper. Normalize by 101000 exchanges per block. Median of five blocks:
| Metric | Stock | QS-V1 | Reduction or gain |
|---|---:|---:|---:|
| CPU seconds | 6.440 | 5.960 | 7.45% reduction |
| CPU us/exchange | 63.762 | 59.010 | 7.45% reduction |
| Task-clock us/exchange | 63.861 | 59.170 | 7.35% reduction |
| Exchanges/CPU-second | 15683.230 | 16946.309 | 8.05% gain |
| Exchanges/wall-second | 15658.915 | 16917.923 | 8.04% gain |
| Cycles/exchange | 279824.243 | 258560.572 | 7.60% reduction |
| Instructions/exchange | 1167165.114 | 1089924.750 | 6.62% reduction |
| Cache misses/exchange | 14.818 | 11.786 | 20.46% reduction |
| IPC | 4.171 | 4.215 | 1.06% gain |
| Peak RSS KiB | 9204 | 9148 | 0.61% reduction |

Paired block CPU seconds (stock/QS): 6.58/6.10, 6.42/6.14, 6.52/5.96, 6.44/5.95, 6.42/5.94. Improvement in 5/5 blocks.

Raw elapsed primitive latency independently recalculated, 500000 samples per operation per build, microseconds:
| Operation | Build | Min | P50 | P95 | P99 | Mean | Max |
|---|---|---:|---:|---:|---:|---:|---:|
| KeyGen | Stock | 23.125 | 24.968 | 32.552 | 45.267 | 26.096 | 8503.236 |
| KeyGen | QS | 22.563 | 24.327 | 31.720 | 44.184 | 25.424 | 918.732 |
| Encaps | Stock | 13.175 | 13.886 | 16.432 | 28.364 | 14.428 | 9754.634 |
| Encaps | QS | 11.772 | 12.323 | 14.828 | 25.359 | 12.816 | 902.082 |
| Decaps | Stock | 20.459 | 21.411 | 23.575 | 37.852 | 22.116 | 9001.203 |
| Decaps | QS | 18.415 | 19.236 | 21.831 | 35.177 | 19.912 | 1975.924 |

Sum of mean primitive latencies 62.640 to 58.153 us (7.16% reduction). No samples removed; maximum variation cause not established. Prior TEST-12C cycles/instructions reductions 7.32%/6.61%, consistent with 7.60%/6.62% here. Not isolated primitive CPU time or TLS server CPU time; WSL PMU requires native validation. Phase II extends the previously concluded V1 campaign without changing the optimisation. Next: TEST-14A-02 individual primitive CPU time; TEST-14B client/server TLS CPU, concurrency and saturation; TEST-14C native Linux validation. No new results claimed for these pending tests.


## TEST-14B-02 — Concurrent TLS capacity (completed; negative comparative result)
Evidence TEST-14B-02-TLS-Capacity.zip: 645 entries, CRC PASS, 90 runs, 4389450 raw measured attempts verified against summary, all status=1, 1860 late completions. Original GCC checksum PASS; stock source clean. Runtime library paths and CPU affinities checked across runs. Stock client for all configurations, server stock or QS-V1, ECDSA P-256, TLS 1.3, no resumption, loopback WSL. Two workers on CPUs 0,2; clients 4-9; 10s warmup, 30s measurement, five blocks.
| Clients | Classical h/s | Hybrid stock h/s | Hybrid QS h/s | Stock CPU us/handshake | QS CPU us/handshake | Stock P99 us | QS P99 us |
|---:|---:|---:|---:|---:|---:|---:|---:|
|1|870.4|813.7|703.1|602.57|712.81|1944.27|2273.94|
|4|2054.5|1819.6|1669.7|631.75|682.96|3599.37|4971.63|
|8|1976.8|1779.3|1705.2|638.82|668.97|6934.31|7803.93|
|16|1969.0|1716.0|1709.5|654.62|660.88|13913.06|13087.30|
|32|1971.4|1728.8|1672.0|648.61|672.05|24503.14|26221.70|
|64|1944.1|1703.8|1670.7|653.44|674.14|51788.39|50218.27|

Median of five runs. QS throughput lower at every level (0.38–13.60%); server CPU cost higher (0.96–18.29%). No demonstrated concurrent server benefit. Allocated CPU utilisation plateaus around 55–57%; not demonstrated CPU saturation. Snapshot offsets maximum 9.20 ms start, 2.85 ms end; all client snapshots present. Window boundary effects and WSL scheduling remain limitations. Cause not established. Primitive improvements remain separate from TLS capacity results.

## Remaining scope and final end-to-end validation
Exclude TEST-14A-02 and separate TEST-14B-01. Prioritise TEST-14C native Linux validation; TEST-14B-03 controlled-rate saturation only if needed to resolve capacity, preferably native. No new mathematical optimisation.
Final TLS matrix: P-256/RSA-2048, X25519MLKEM768/RSA-2048, X25519/ECDSA P-256, X25519MLKEM768/ECDSA P-256, X25519MLKEM768/ML-DSA-44, -65, -87; optional X25519/RSA-2048 and X25519/ML-DSA matched controls to isolate KEM overhead. Run stock and QS with matched certificate chains, group and signature negotiation; QS modifies KEM only. Measure handshake latency and TLS record bytes in both directions (KiB = bytes/1024), separate TCP payload and retransmissions, report certificate chain sizes and exact hybrid-minus-classical byte delta. ML-KEM-768 public key 1184 B and ciphertext 1088 B sum 2272 B = 2.21875 KiB before framing; stock and QS expected same protocol sizes, not yet measured. AWS supplied figure is external reference (Graviton4/s2n-tls), not directly comparable to WSL/OpenSSL. No KEM+signature measurements yet.

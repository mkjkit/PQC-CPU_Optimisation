# QryptShield — PQC CPU Optimisation Research
Version 0.1 | 2026-12-24 | Research plan, not a results report

## Purpose
Understand and measure the mathematical and implementation costs of ML-KEM and ML-DSA on general-purpose CPUs, then investigate safe optimisation. This is separate from WAN/MTU, rollback and transaction-integrity research. No predefined speedup target. Begin on WSL laptop; validate hardware conclusions on native Linux when necessary.

## Why this matters
Fresh TLS key exchange and authentication incur cryptographic computation. Reducing verified CPU cost can improve capacity and latency, but primitive speedups do not automatically translate to TLS or banking throughput. Study arithmetic, hashing, randomness, memory, dispatch and API lifecycle separately.

## Research roadmap
| ID | Activity | Method and deliverable |
|---|---|---|
| TEST-00 | Environment | Record CPU model, flags, cache, OS, compiler, source revisions, build flags and runtime linkage; explain registers, SIMD and cache. |
| TEST-01 | Stock OpenSSL 3.5.10 | Verify provider and linkage; speed ML-KEM-768, five independent 10-second runs; perf counters if available; source function map. Throughput-derived mean only. |
| TEST-02 | Per-call baseline | C EVP harness, normal randomness, warm-up, five blocks of 5000 calls initially; separate keygen, encaps, decaps; record wall and thread CPU time, min/P1/P5/P25/P50, mean/P95/P99/max; timer overhead and correctness checks. |
| TEST-03 | ML-KEM mathematics | Explain FIPS 203, n=256, q=3329, k=2/3/4, matrix sampling, noise, NTT/inverse NTT, modular reduction, compression and SHAKE; map to source. |
| TEST-04 | Function profiling | Separate arithmetic, Keccak, RNG, allocation and EVP lifecycle; profile symbols and call stacks; distinguish instrumentation overhead. |
| TEST-05 | CPU instructions | Inspect assembly and runtime dispatch; compare supported scalar/SIMD paths, cycles and instructions where available; do not infer execution from source filenames. |
| TEST-06 | liboqs | Pin release/commit, compare portable and accelerated builds; verify selected backend and equal API boundaries. |
| TEST-07 | mlkem-native | Pin commit, portable and supported native builds, correctness and comparable timings. |
| TEST-08 | Cross-library | Compare same parameter sets, inputs, randomness, lifecycle and compiler conditions; note shared upstream implementations; AWS-LC optional comparator. |
| TEST-09 | ML-KEM experiments | One change at a time: arithmetic, data layout, vectorisation, hashing, compiler or allocation; retain patches and controls; no parameter or security weakening. |
| TEST-10 | ML-DSA mathematics | FIPS 204, NTT, sampling, rejection loops, rounding, signing and verification; explain intrinsic variability. |
| TEST-11 | ML-DSA baseline | OpenSSL, liboqs and mldsa-native; 44/65/87; fixed message sizes and signing mode; keygen/sign/verify separately. |
| TEST-12 | ML-DSA experiments | Profile and test safe implementation changes; distinguish rejection variability from scheduling. |
| TEST-13 | Correctness/security | Known-answer tests, interoperability, negative tests, malformed inputs, constant-time review, sanitizers and regression checks; required before accepting any change, not just at end. |
| TEST-14 | TLS | Loopback client/server, TLS 1.3 classical vs hybrid with same certs, then signature variants; verify negotiated group and provider. liboqs/native TLS requires verified integration; no assumption of direct compatibility. |
| TEST-15 | Consolidation | Validated findings, plots, reproducibility package, limitations and banking applicability. |

## Measurement rules
Start with ML-KEM-768; extend to 512/1024. Primary metrics min through P50; retain tail and throughput as secondary. Minimum is an observed sample, not a theoretical lower bound. Separate core operations from allocation/import/export/context setup; label each boundary. Use matched conditions and randomized paired repetitions for comparisons. Record sample count, units, percentile method, uncertainty and environment. Never sum separate minima as observed end-to-end latency. WSL hardware counters may be unavailable; report missing data. Do not silently remove outliers.

## Folder contract
- sources/ — local upstream checkouts; pin URL and revision in environment/source-manifest.tsv.
- builds/, install/ — local isolated build and install trees, never replace system OpenSSL.
- benchmarks/{mathematical,primitives,tls,adapters}/ — owned benchmark code.
- scripts/ — reproducible build, run and analysis scripts.
- environment/ — sanitized CPU, OS, toolchain, source/build/runtime manifests.
- configurations/ — non-secret test settings.
- certificates/ — local test keys/certs, excluded from Git.
- profiling/ — source maps, profiles and assembly evidence.
- optimisation/ — owned patches and experiment descriptions.
- correctness-tests/ — test harnesses and validation.
- results/stock/TEST-01/ — existing baseline path; subsequent results/<variant>/<test-id>/<run-id>/.
- plots/ — generated figures with source data and scripts.
- documentation/ — master plan, validated findings and per-test reports.

## Evidence and acceptance
For each test document objective, simple explanation, hypothesis, source URL/revision/path/function, script paths, exact commands, environment, result paths, units, correctness, repeatability, findings, limitations and next action. Run IDs are immutable UTC timestamps. Record SHA256 of evidence files where practical. Keep raw measurements locally including failed/negative runs; publish only validated findings to the findings register, including valid null or negative findings to avoid selection bias. No unverified speedup claims. Keep secrets, host identifiers and private keys out of Git. Review files before pushing; large traces stay local with manifest/hash.

## Current status
User supplied source listing and speed help from local stock OpenSSL. TEST-00 setup is reported, not independently verified. TEST-01 is in progress; no timing results or backend dispatch confirmed. TEST-02 onward planned. Existing prior measurements are not this lab's validated baseline.

## References to verify and pin
- https://csrc.nist.gov/pubs/fips/203/final
- https://csrc.nist.gov/pubs/fips/204/final
- https://github.com/openssl/openssl
- https://github.com/open-quantum-safe/liboqs
- https://github.com/pq-code-package/mlkem-native
- https://github.com/pq-code-package/mldsa-native
- https://github.com/aws/aws-lc
- https://aws.amazon.com/blogs/security/make-post-quantum-cryptography-updates-routine-with-aws-lc/

No external performance claims are adopted as lab results.

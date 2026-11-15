# PR #9493: synthetic TPEP benchmark figures

Main figures show balanced per-expert M: 108 workloads per GPU, 36 per GPU/path. Skewed-M sensitivity figures are separate and are not pooled into main averages. Both distributions are constructed benchmarks, not production routing traces. Exact per-expert row counts are supplied below.

Measurements are archived from 2026-11-11 on baseline `2d134f98d88351c499e09259d32cf3b9b82a34b4`. The full matrix has not been rerun on the current PR code; the later 12-fixture/GPU final-code acceptance is separate. Each version uses native autotune. NCU times include same-call builder + GEMM sums, application replay, cache none and clock none; host, routing/quantization/finalization and communication costs are excluded. H20 Humming is unchanged and labeled as a baseline reference.

Plotted gain is `100*(baseline_us/candidate_us-1)`. Geometric means are over per-workload speedups, separately for each M distribution. Original numeric data and complete metadata remain unchanged for traceability.

## Figures

- [balanced: INT4 × FP8](flashinfer-pr9493-int4-fp8-tpep-h100-h20-20261115.png)
- [balanced: MXFP4 × BF16](flashinfer-pr9493-mxfp4-bf16-tpep-h100-h20-20261115.png)
- [balanced: MXFP4 × FP8 (Humming)](flashinfer-pr9493-mxfp4-fp8-humming-premma-tpep-h100-h20-20261115.png)
- [varm: INT4 × FP8](flashinfer-pr9493-int4-fp8-tpep-h100-h20-skewed-m-20261115.png)
- [varm: MXFP4 × BF16](flashinfer-pr9493-mxfp4-bf16-tpep-h100-h20-skewed-m-20261115.png)
- [varm: MXFP4 × FP8 (Humming)](flashinfer-pr9493-mxfp4-fp8-humming-premma-tpep-h100-h20-skewed-m-20261115.png)

## Data

- [Summary separated by M distribution](flashinfer-pr9493-summary-by-m-distribution-20261115.json)
- [Complete point data](flashinfer-pr9493-selected-policy-tpep-h100-h20-20261115.csv)
- [Exact routing fixtures](flashinfer-pr9493-tpep-routing-fixtures-20261115.json)
- [Original combined-distribution metadata](flashinfer-pr9493-selected-policy-summary-20261115.json)

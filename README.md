# PR #9493: selected-policy TPEP performance evidence

This branch contains only public figures and their numeric inputs for [FlashInfer PR #9493](https://github.com/flashinfer-ai/flashinfer/pull/9493). It is separate from the PR's code branch.

The dataset is the archived 2026-11-11 native-autotune **policy-selection** sweep on base `2d134f98d88351c499e09259d32cf3b9b82a34b4`, not a complete rerun of cleaned/rebased PR commit `861da8d310740433e32086c040f0460b5f8f3adc`. The later 12-fixture/GPU final-code acceptance is a separate dataset. Subsequent upstream autotuner changes also mean these numbers should not be presented as new-main measurements.

## Coverage and policy

- H100 SXM 80GB HBM3 and ordinary H20; 216 physical fixtures per GPU.
- INT4×FP8, MXFP4×BF16 and MXFP4×FP8 Humming; four TP/EP pairs, nine batch sizes and balanced/skewed expert-row counts.
- H100 uses the measured full-K arm on all paths. H20 uses K≤3072 on post-MMA and the original Humming policy.
- H20 Humming rows marked `reference_only=True` are reference ratios by construction, not new candidate or A/A measurements.
- TP/EP determines local shard shapes; no distributed communication is measured.

## Metric and sampling

NCU `gpu__time_duration.sum`; FC1/FC2 each include the adjacent builder and GEMM. Combined time is the same-call sum before the median. Native autotune selects tactics independently for each version; no fixed-tactic restriction. Application replay, cache none, clock none, 20 warmups, 10 measured calls, discard first two, two reversed-order rounds. Kernel time excludes routing/quantization/finalization and host/communication overhead. All regressions remain in the data.

Plotted gain is `100*(baseline_us/candidate_us-1)`. Aggregate values are unweighted geometric means of per-fixture speedups. Do not average plotted percentages to reproduce a geometric mean or sum separate stage medians to reproduce `total`.

`balanced` divides the same routed-row budget as evenly as integer counts permit. `varm` contains deterministic nonuniform per-expert M; the routing-fixture JSON supplies the exact vectors. Both distributions use the same per-version native autotune cache for a given API shape; they are not separately retuned for routing distribution.

H100 and H20 have different native baselines (generic versus existing prebuilt D). H20 captures span allocation sessions after an interruption; baseline/candidate pairs remain within matched capture cohorts on the verified same GPU/environment. The policies were selected using this sweep; this is not a held-out benchmark.

## Results

| GPU | Path | FC1 GM | FC2 GM | FC1+FC2 GM | Per-case total range | Total <1× |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| H100 | INT4 × FP8 | 1.0154× | 1.1049× | 1.0544× | 1.0091–1.1412× | 0/72 |
| H100 | MXFP4 × BF16 | 1.0376× | 1.1067× | 1.0671× | 1.0216–1.1351× | 0/72 |
| H100 | MXFP4 × FP8 (Humming) | 1.0169× | 1.0269× | 1.0199× | 0.9784–1.1632× | 14/72 |
| H20 | INT4 × FP8 | 1.0001× | 1.0345× | 1.0152× | 0.9491–1.0474× | 8/72 |
| H20 | MXFP4 × BF16 | 1.0011× | 1.0378× | 1.0160× | 0.9936–1.1894× | 3/72 |
| H20 | MXFP4 × FP8 (Humming) | 1.0000× ref. | 1.0000× ref. | 1.0000× ref. | reference | — |

| GPU | Path | TP1/EP8 | TP2/EP4 | TP4/EP2 | TP8/EP1 |
| --- | --- | ---: | ---: | ---: | ---: |
| H100 | INT4 × FP8 | 1.0270× | 1.0267× | 1.0537× | 1.1126× |
| H100 | MXFP4 × BF16 | 1.0357× | 1.0464× | 1.0778× | 1.1101× |
| H100 | MXFP4 × FP8 (Humming) | 1.0205× | 1.0289× | 1.0234× | 1.0071× |
| H20 | INT4 × FP8 | 1.0009× | 1.0095× | 1.0173× | 1.0334× |
| H20 | MXFP4 × BF16 | 1.0036× | 1.0064× | 1.0284× | 1.0258× |
| H20 | MXFP4 × FP8 (Humming) | 1.0000× ref. | 1.0000× ref. | 1.0000× ref. | 1.0000× ref. |

## Files

- [INT4 × FP8 figure](flashinfer-pr9493-int4-fp8-tpep-h100-h20-20261115.png)
- [MXFP4 × BF16 figure](flashinfer-pr9493-mxfp4-bf16-tpep-h100-h20-20261115.png)
- [MXFP4 × FP8 (Humming) figure](flashinfer-pr9493-mxfp4-fp8-humming-premma-tpep-h100-h20-20261115.png)
- [All selected points and absolute times](flashinfer-pr9493-selected-policy-tpep-h100-h20-20261115.csv)
- [Aggregate statistics](flashinfer-pr9493-selected-policy-summary-20261115.json)
- [Exact routing fixtures](flashinfer-pr9493-tpep-routing-fixtures-20261115.json)

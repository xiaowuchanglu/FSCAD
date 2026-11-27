# FSCAD

**FSCAD: Service-Wise Failure Diagnosis for Microservice Systems With Multimodal Sub-Feature Learning**

FSCAD is a multimodal failure diagnosis framework for microservice systems that jointly performs failure type identification and root-cause localization using metrics, logs, traces, and service invocation graphs.

## Core implementation

`FSCAD.ipynb` contains the core model definitions:

- `ConvNet`, `TraceModel`, and `MetricModel`: channel-wise temporal feature extraction.
- `FSCADLayer`: sub-feature interaction and cross-modal graph message passing.
- `MultiSourceEncoder`: multimodal pairwise fusion, adaptive weighting, and graph-level pooling.
- `MainModel`: failure type identification and root-cause localization heads.

## Dependencies and inputs

The notebook uses Python, PyTorch, DGL, NumPy, and Jupyter. The model expects a DGL graph (or a batch of graphs) constructed from service invocation relations, with preprocessed node features:

| Node feature | Shape | Description |
| --- | --- | --- |
| `metrics` | `[N, T, M]` | Metric time series |
| `traces` | `[N, T, 2]` | Trace time series |
| `logs` | `[N, M_log]` | Precomputed log-event features |

Here, `N` is the number of nodes (across the batch for batched graphs), `T` is the number of time steps, `M` is the number of metric channels, and `M_log` is the number of log-event features. The diagnostic heads operate on the graph-level representation.

## Scope of this release

This repository provides the core model implementation for inspection. It does not currently include the full data preprocessing, dataset partitioning, training, or evaluation pipeline and is not a standalone end-to-end reproduction package.

The experimental pipeline draws upon prior work, including Eadro, HolisticRCA, Medicine, and TVDiag. Any redistribution of reused or adapted third-party code is subject to the applicable licenses and permissions.

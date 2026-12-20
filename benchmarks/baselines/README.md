# Benchmark Baselines

This folder stores the versioned performance baselines used to compare Stellar-K8s benchmark results and detect regressions.

- [`crd-performance-v0.1.0.json`](./crd-performance-v0.1.0.json) — Records the v0.1.0 CRD validation, Helm rendering, operator API, and reconciliation performance metrics and regression thresholds.
- [`helm-rendering-v0.1.0.json`](./helm-rendering-v0.1.0.json) — Records the v0.1.0 Helm rendering performance metrics and Helm regression threshold.
- [`operator-api-v0.1.0.json`](./operator-api-v0.1.0.json) — Records the v0.1.0 operator API request, latency, throughput, and regression metrics.
- [`v0.1.0.json`](./v0.1.0.json) — Contains the initial general v0.1.0 Stellar-K8s operator performance baseline, including throughput, HTTP, reconciliation, API, health-check, CRD, and error-rate metrics with thresholds.
- [`webhook-v0.1.0.json`](./webhook-v0.1.0.json) — Contains the initial v0.1.0 admission webhook validation and mutation performance metrics, thresholds, and comparison data.

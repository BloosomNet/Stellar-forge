<<<<<<< HEAD
# Benchmark Baselines

This folder stores the versioned performance baselines used to compare Stellar-K8s benchmark results and detect regressions.

- [`crd-performance-v0.1.0.json`](./crd-performance-v0.1.0.json) — Records the v0.1.0 CRD validation, Helm rendering, operator API, and reconciliation performance metrics and regression thresholds.
- [`helm-rendering-v0.1.0.json`](./helm-rendering-v0.1.0.json) — Records the v0.1.0 Helm rendering performance metrics and Helm regression threshold.
- [`operator-api-v0.1.0.json`](./operator-api-v0.1.0.json) — Records the v0.1.0 operator API request, latency, throughput, and regression metrics.
- [`v0.1.0.json`](./v0.1.0.json) — Contains the initial general v0.1.0 Stellar-K8s operator performance baseline, including throughput, HTTP, reconciliation, API, health-check, CRD, and error-rate metrics with thresholds.
- [`webhook-v0.1.0.json`](./webhook-v0.1.0.json) — Contains the initial v0.1.0 admission webhook validation and mutation performance metrics, thresholds, and comparison data.
=======
# Performance Baselines

This folder stores JSON performance baselines for Stellar-K8s v0.1.0. These files record benchmark metrics, test environments, and regression thresholds used to compare future performance.

## Files

- [`crd-performance-v0.1.0.json`](./crd-performance-v0.1.0.json) — Records CRD validation, Helm rendering, operator API, and reconciliation metrics with regression thresholds for each area.
- [`helm-rendering-v0.1.0.json`](./helm-rendering-v0.1.0.json) — Records Helm chart rendering duration, throughput, and regression thresholds for the `stellar-operator` chart.
- [`operator-api-v0.1.0.json`](./operator-api-v0.1.0.json) — Records operator API request rates, latency, error rates, and API regression thresholds.
- [`v0.1.0.json`](./v0.1.0.json) — Contains the initial general operator performance baseline, including TPS, HTTP, reconciliation, API, health-check, CRD-operation, and error-rate metrics with thresholds.
- [`webhook-v0.1.0.json`](./webhook-v0.1.0.json) — Records validation and mutation webhook latency, throughput, error rates, thresholds, and comparison notes for Go-based webhooks.
>>>>>>> 839ad7c2d82c9ba4ffad4ae890a8dcf474913dde

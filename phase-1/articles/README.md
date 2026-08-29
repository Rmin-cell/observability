# Hamamooz phase 1 article order

This is the recommended order for the Phase 1 articles and classroom
discussion. It starts with the concepts, introduces the Prometheus pull model,
and ends with the reader querying and graphing their own application.

Phase 1 has no prerequisites. Phase 2 assumes everything here: observability,
availability and reliability, logs and metrics, Prometheus, Grafana, recording
rules, and the exporter concept.

## 1. What is observability, and why does it matter

Define observability as the ability to ask new questions about a system from
its outputs. Contrast it with monitoring, which answers pre-planned questions.
Explain the payoff: shorter distance between symptom and cause, fewer
unknown-unknowns, and the confidence to change the system.

Reference: [OpenTelemetry observability primer](https://opentelemetry.io/docs/concepts/observability-primer/)

## 2. Reliability versus availability

Separate the two ideas: availability asks whether the service answers at all,
reliability asks whether it does the right thing within expectations. Use the
"200 with the wrong data" example. Keep SLOs and error budgets as a mention,
not a lesson.

Reference: [Google SRE, Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

## 3. Logs and metrics

Compare the two signals: logs are detailed per-event records, metrics are
cheap numeric aggregates over time. Show when each one is the right tool and
name the phase 3 signals (logs pipelines, traces) without teaching them yet.

Reference: [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/)

## 4. Prometheus and Grafana: the pull model

Introduce the division of labor—Prometheus scrapes, stores, and answers
PromQL; Grafana queries and visualizes. Explain `/metrics`, scrapes, targets,
and the `up` metric. Introduce the workshop Helm installation and the roles of
Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics, and the
operator.

End this article with **Live assignment 1**.

References:

- [Prometheus overview](https://prometheus.io/docs/introduction/overview/)
- [kube-prometheus-stack chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)

## 5. Exposing /metrics from Django

Add `django-prometheus` and verify the endpoint locally before Kubernetes is
introduced. Then connect the deployed app with a `ServiceMonitor` and confirm
`up == 1`. Emphasize that the endpoint is a contract: text format, one port,
no authentication surprises.

End this article with **Live assignment 2**.

Reference: [django-prometheus](https://github.com/django-commons/django-prometheus)

## 6. Metric types, labels, and first queries

Teach counters, gauges, and histograms through concrete Django metrics, then
labels and the cardinality cost of unbounded values. Build the PromQL mental
model in the same order students will type it: select series, transform over
time with `rate`, aggregate across series, and compute percentiles with
`histogram_quantile`.

References:

- [Prometheus metric types](https://prometheus.io/docs/concepts/metric_types/)
- [Metric and label naming](https://prometheus.io/docs/practices/naming/)
- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)

## 7. Recording rules

Explain a recording rule as a scheduled expression stored as a new, ordinary
metric. Show the cost argument—expensive queries computed once and reused by
dashboards and alerts—and walk through the workshop rule from
`app-monitoring.yaml`.

End this article with **Homework assignment 3**.

Reference: [Prometheus recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)

## 8. Exporters: whitebox and blackbox

Define an exporter as a translator between some state and a Prometheus text
endpoint. Contrast whitebox instrumentation (the app exposes its own
internals) with blackbox probing (measuring what a client sees). Position
node-exporter and kube-state-metrics as examples already running in the
workshop cluster, and the student's instrumented Django app as a whitebox
exporter they wrote themselves.

End this article with **Homework assignment 4** and close by tracing the full
path from a business action in Django to a panel in Grafana.

Reference: [Prometheus exporters and integrations](https://prometheus.io/docs/instrumenting/exporters/)

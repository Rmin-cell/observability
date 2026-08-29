# Hamamooz phase 1 assignments

These four assignments follow the path taught in the workshop:

`Django /metrics → Prometheus scrape → PromQL → Grafana`

Tasks 1–2 are completed live with the instructor. Tasks 3–4 are homework.

## Assignment map

| # | Assignment | Mode | Main outcome |
|---|---|---|---|
| 1 | Install and map the stack | **Live** | A working Prometheus + Grafana stack and a component map |
| 2 | Expose `/metrics` | **Live** | A healthy scrape of the student Django app |
| 3 | Query and record | **Homework** | Four PromQL queries and one working recording rule |
| 4 | Whitebox monitoring | **Homework** | A custom counter and gauge born in the student's own code |

## Live assignments

The instructor demonstrates the main path, pauses at checkpoints, and helps
students recover from cluster, discovery, or instrumentation problems.

### 1. Install and map the stack

Install the pinned `kube-prometheus-stack` chart using
[`../labs/stack-values.yaml`](../labs/stack-values.yaml). Verify that its
workloads are ready, then classify each component as a collector, storage
engine, query endpoint, or visualization tool.

Students must provide:

- Output showing the monitoring workloads are ready.
- A map containing Prometheus, Grafana, Alertmanager, node-exporter,
  kube-state-metrics, and the Prometheus operator.
- A short explanation of where a metric comes from and where it goes next.

The task is complete when the stack is healthy and the student can explain the
pull model without relying on pod names alone.

### 2. Expose /metrics

Follow [`../labs/django-instrumentation.md`](../labs/django-instrumentation.md)
to serve `/metrics`, verify it locally with `curl`, then adapt and apply
[`../labs/app-monitoring.yaml`](../labs/app-monitoring.yaml) so the Prometheus
operator discovers the application Service.

Students must provide:

- A successful local `curl` response from `/metrics`.
- The application target showing `up == 1` in the Prometheus targets page.
- Data returned by a `django_http_` query in the Prometheus query box.

The task is complete when a stored sample in Prometheus came from the
student's own application.

## Homework assignments

Homework should be completed independently after the live path works.
Students submit reproducible evidence rather than only screenshots.

### 3. Query and record

Write four queries against the metrics the app already exposes—one gauge, one
counter as a rate, one histogram percentile, and one filtered by a label. Then
add the `PrometheusRule` recording rule from
[`../labs/app-monitoring.yaml`](../labs/app-monitoring.yaml), confirm the
recorded metric appears in Prometheus, and graph it in a Grafana panel.

Students must submit:

- All four query expressions and the question each one answers.
- The applied `PrometheusRule` YAML.
- A Grafana panel backed by the recorded metric.

The homework is accepted when units and legends are correct, the recorded
metric is queryable, and no user IDs or raw paths are used as labels.

### 4. Whitebox monitoring

An exporter translates state into metrics. In this homework the exporter is
the student's own application: add one `Counter` and one `Gauge` with
`prometheus_client`, measure a real business action, and follow both series
into Prometheus.

```python
from prometheus_client import Counter, Gauge

DEMO_EVENTS = Counter(
    "student_demo_events_total",
    "Completed demo business actions",
    ["kind"],
)
DEMO_ACTIVE = Gauge("student_demo_active", "Currently active demo operations")

# Only after the business action succeeds:
DEMO_EVENTS.labels(kind="item_created").inc()
DEMO_ACTIVE.set(current_active_count)
```

Students must submit:

- The code diff and both metric names.
- Both series returning data in Prometheus.
- One sentence on the question each metric answers.

The homework is accepted when the counter only increases, the gauge tracks
current state, and all labels stay bounded.

## Common troubleshooting order

1. Confirm the application itself returns `/metrics`.
2. Confirm the Service labels and named port match the `ServiceMonitor`.
3. Query `up` and inspect the Prometheus targets page.
4. Run the query directly against the Prometheus web UI.
5. Check the `PrometheusRule` status and the operator logs.

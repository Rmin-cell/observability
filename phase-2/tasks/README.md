# Hamamooz phase 2 assignments

These five assignments follow the path taught in the workshop:

`Django /metrics → VMAgent → VMSingle → Grafana / VMAlert → Alertmanager`

Tasks 1–3 are completed live with the instructor. Tasks 4–5 are homework.

## Assignment map

| # | Assignment | Mode | Main outcome |
|---|---|---|---|
| 1 | Deploy and map the stack | **Live** | A working VictoriaMetrics stack and a component map |
| 2 | Investigate exporters | **Live** | An explanation of what each metric source observes |
| 3 | Instrument and connect Django | **Live** | A Django business metric stored in VMSingle |
| 4 | Query and visualize | **Homework** | A Grafana dashboard based on four useful queries |
| 5 | Trigger an alert | **Homework** | A firing rule visible in VMAlert and Alertmanager |

## Live assignments

The instructor demonstrates the main path, pauses at checkpoints, and helps
students recover from cluster, discovery, or instrumentation problems.

### 1. Deploy and map the stack

Install the pinned `victoria-metrics-k8s-stack` chart using
[`../labs/stack-values.yaml`](../labs/stack-values.yaml). Verify that its
workloads are ready, then classify each component as a collector, storage
engine, query endpoint, visualization tool, rule evaluator, or alert router.

Students must provide:

- Output showing the monitoring workloads are ready.
- A map containing VMAgent, VMSingle, Grafana, VMAlert, and Alertmanager.
- A short explanation of where a metric sample goes next at every step.

The task is complete when the stack is healthy and the student can explain the
pipeline without relying on pod names alone.

### 2. Investigate exporters

Inspect the metrics exposed by node-exporter, kube-state-metrics, and the
student Django application. Identify at least one counter, one gauge, and one
labeled metric, then connect every metric to the system it observes.

Students must provide:

- Three metric names and their types.
- The source of each metric and what causes its value to change.
- One question that each metric source cannot answer.

The task is complete when the student can distinguish host metrics, Kubernetes
object-state metrics, and application metrics.

### 3. Instrument and connect Django

Follow [`../labs/django-instrumentation.md`](../labs/django-instrumentation.md)
to expose `/metrics` and increment
`hamamooz_business_events_total{event="item_created"}` after a successful
create operation. Adapt and apply
[`../labs/app-observability.yaml`](../labs/app-observability.yaml) so VMAgent
discovers the application Service.

Students must provide:

- A successful response from the application `/metrics` endpoint.
- A healthy application target in VMAgent.
- The custom series returned by a VMSingle query.

The task is complete when generating an item-created event changes the series
stored in VMSingle.

## Homework assignments

Homework should be completed independently after the live pipeline works.
Students submit reproducible evidence rather than only screenshots of running
pods.

### 4. Query and visualize

Write queries for request rate by method, the 5xx response ratio, p95 request
latency, and the item-created event rate. Use them to build one Grafana
dashboard, then inspect one dashboard bundled with the Helm chart.

Students must submit:

- All four query expressions.
- Exported dashboard JSON or readable screenshots.
- One sentence explaining the operational value of every panel.
- The name of the bundled dashboard they inspected and one useful observation.

The homework is accepted when units and legends are correct, panels react to
traffic changes, and no user IDs or raw paths are used as labels.

### 5. Trigger an alert

Apply the `VMRule` from
[`../labs/app-observability.yaml`](../labs/app-observability.yaml), create at
least six items within two minutes, and follow the alert from Pending to Firing
in VMAlert and then into Alertmanager.

Students must submit:

- The applied `VMRule` YAML.
- Evidence of the alert in both VMAlert and Alertmanager.
- A short explanation of what `for: 30s` changes.

The homework is accepted when the rule expression returns data, the alert
reaches Firing state, and the matching alert appears in Alertmanager.

## Common troubleshooting order

1. Confirm the application itself returns `/metrics`.
2. Confirm the Service labels and named port match `VMServiceScrape`.
3. Query `up` and inspect VMAgent target health.
4. Run the query directly against VMSingle.
5. Inspect the `VMRule` status and VMAlert logs.

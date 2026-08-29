# Hamamooz observability

Phase 2 is a half-day, hands-on workshop that takes a deployed Django app from
`/metrics` to VictoriaMetrics, Grafana, and Alertmanager.

## Prerequisites

- A working Kubernetes cluster and namespace permissions
- `kubectl` and Helm 3
- A deployed Django app with a Service whose port is named `http`
- Python 3.9+ and Django 4.2+

## Open the slides

Open [`phase-2/index.html`](phase-2/index.html) directly in a browser. No build
step or internet connection is required for the slideshow itself.

Use the arrow keys or Space to move, Home/End to jump, and `F` for fullscreen.

## Course material

- [`phase-2/tasks/README.md`](phase-2/tasks/README.md) separates the three live
  assignments from the two homework assignments and defines their evidence and
  acceptance criteria.
- [`phase-2/articles/README.md`](phase-2/articles/README.md) lists the Phase 2
  articles in teaching order.

## Lab order

1. Install the stack with [`phase-2/labs/stack-values.yaml`](phase-2/labs/stack-values.yaml).
2. Instrument the Django app with [`phase-2/labs/django-instrumentation.md`](phase-2/labs/django-instrumentation.md).
3. Change the namespace, Service label, and port in [`phase-2/labs/app-observability.yaml`](phase-2/labs/app-observability.yaml), then apply it.
4. Complete the assignments in the
   [`phase-2/tasks/README.md`](phase-2/tasks/README.md) order.

The workshop pins `victoria-metrics-k8s-stack` chart `0.87.0` (VictoriaMetrics
`v1.148.0`). Its VMSingle storage is intentionally ephemeral and retains one
day of data.

## Cleanup

```sh
helm uninstall vm -n monitoring
kubectl delete namespace monitoring
kubectl delete -f phase-2/labs/app-observability.yaml
```

# Hamamooz observability

Phase 1 is a half-day, hands-on workshop that teaches observability concepts
and takes a deployed Django app from `/metrics` to Prometheus queries and
Grafana panels.

## Prerequisites

- A working Kubernetes cluster and namespace permissions
- `kubectl` and Helm 3
- A deployed Django app with a Service whose port is named `http`
- Python 3.9+ and Django 4.2+

## Open the slides

Open [`phase-1/index.html`](phase-1/index.html) directly in a browser. No build
step or internet connection is required for the slideshow itself.

Use the arrow keys or Space to move, Home/End to jump, and `F` for fullscreen.

## Course material

- [`phase-1/tasks/README.md`](phase-1/tasks/README.md) separates the three live
  assignments from the two homework assignments and defines their evidence and
  acceptance criteria.
- [`phase-1/articles/README.md`](phase-1/articles/README.md) lists the Phase 1
  articles in teaching order.

## Lab order

1. Install the stack with [`phase-1/labs/stack-values.yaml`](phase-1/labs/stack-values.yaml).
2. Instrument the Django app with [`phase-1/labs/django-instrumentation.md`](phase-1/labs/django-instrumentation.md).
3. Change the namespace, Service label, and port in [`phase-1/labs/app-monitoring.yaml`](phase-1/labs/app-monitoring.yaml), then apply it.
4. Deploy the blackbox exporter with [`phase-1/labs/blackbox-exporter.yaml`](phase-1/labs/blackbox-exporter.yaml), pointing the Probe target at the student app.
5. Complete the assignments in the
   [`phase-1/tasks/README.md`](phase-1/tasks/README.md) order.

The workshop pins `kube-prometheus-stack` chart `88.6.1` and
`blackbox-exporter` `v0.25.0`. Prometheus storage is intentionally ephemeral
and retains one day of data.

## Cleanup

```sh
helm uninstall kps -n monitoring
kubectl delete namespace monitoring
kubectl delete -f phase-1/labs/app-monitoring.yaml
kubectl delete -f phase-1/labs/blackbox-exporter.yaml
```

# Hamamooz observability · phase 3

Phase 3 is a half-day, hands-on workshop that teaches the logs path:
container logs on Kubernetes, collected by Vector, stored in Loki, queried
with LogQL from Grafana Explore.

## Prerequisites

- A working Kubernetes cluster with at least one node
- `kubectl` and Helm 3
- The phase-1/phase-2 Grafana release, or any Grafana in the `monitoring` namespace
- A deployed app writing to stdout (or use the bundled log generator)

## Open the slides

Open [`phase-3/index.html`](phase-3/index.html) directly in a browser. No build
step or internet connection is required for the slideshow itself.

Use the arrow keys or Space to move, Home/End to jump, and `F` for fullscreen.

## Speaker material

- [`phase-3/roadmap.md`](phase-3/roadmap.md) is the per-slide speaker roadmap:
  what to say, what to ask, where students get stuck.
- [`phase-3/tasks/README.md`](phase-3/tasks/README.md) separates the three live
  assignments from the two homework assignments and defines evidence and
  acceptance criteria.

## Lab order

1. Install Loki with [`phase-3/labs/loki-values.yaml`](phase-3/labs/loki-values.yaml).
2. Install Vector with [`phase-3/labs/vector-values.yaml`](phase-3/labs/vector-values.yaml).
3. Smoke-test Loki with the five steps on slide 23.
4. Optional, for teaching internals: the raw equivalents in
   [`phase-3/labs/raw/manual/`](phase-3/labs/raw/manual/) — a hand-written
   Loki StatefulSet, a single Vector Deployment with explicit RBAC and
   hostPath, and a JSON log generator pod.
5. Complete the assignments in [`phase-3/tasks/README.md`](phase-3/tasks/README.md) order.

The workshop pins `grafana/loki` chart `6.30.1` and `vector` chart `0.45.0`
(Loki 3.x, Vector 0.45). Loki storage is intentionally ephemeral and retains
one day of data.

## Cleanup

```sh
helm uninstall vector -n monitoring
helm uninstall loki -n monitoring
```

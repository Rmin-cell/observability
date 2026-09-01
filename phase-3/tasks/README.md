# Hamamooz phase 3 assignments

These five assignments follow the path taught in the workshop:

`container stdout → runtime file → Vector Agent → Loki → Grafana Explore → alert`

Tasks 1–3 are completed live with the instructor. Tasks 4–5 are homework.

## Assignment map

| # | Assignment | Mode | Main outcome |
|---|---|---|---|
| 1 | Deploy and map the stack | **Live** | A working Vector + Loki stack and a component map |
| 2 | Trace one log line end to end | **Live** | The same line seen on disk and in Loki, with every hop named |
| 3 | Parse and label app logs | **Live** | A `level` label coming from parsed JSON |
| 4 | Dashboard and alert on logs | **Homework** | Four LogQL panels and one alert that fires |
| 5 | Cardinality and cost | **Homework** | A before/after stream-count number and a team rule |

## Live assignments

The instructor demonstrates the main path, pauses at checkpoints, and helps
students recover from collection, parsing, or sink problems.

### 1. Deploy and map the stack

Install Loki and Vector with the pinned charts using
[`../labs/loki-values.yaml`](../labs/loki-values.yaml) and
[`../labs/vector-values.yaml`](../labs/vector-values.yaml). Verify workloads,
then classify each component: tail, transform, push, route, store, query.

Students must provide:

- Output showing the workloads are Ready (one vector pod per node, `loki-0` Ready).
- A map covering source → transform → sink → distributor → ingester → querier.
- A short explanation of where a log line goes next at every step.

The task is complete when the stack is healthy and the student can explain the
pipeline without relying on pod names alone.

### 2. Trace one log line end to end

Generate a distinctive line from the
[log generator](../labs/raw/manual/03-log-generator.yaml) or their own app,
find it in `/var/log/containers` on the node, then find the same line in
Grafana Explore.

Students must provide:

- Two sightings of the same line: on disk and in Loki.
- The spoken path: runtime → Vector (source, transform, sink) → distributor →
  ingester → querier.
- Time from write to visible, under two minutes.

### 3. Parse and label app logs

Emit one JSON line per request, add a `remap` transform with
`. = parse_json!(.message)`, promote `level` to a Loki label, redeploy.

Students must provide:

- Streams in Explore carrying `level`.
- `{app="web", level="error"}` returning only errors.
- A one-sentence answer to why `user_id` must not become a label.

## Homework assignments

### 4. Dashboard and alert on logs

Build a dashboard with four panels — log volume, error rate, top pods by
errors, recent 5xx lines — and one Grafana alert on error rate exceeding
5 per minute for 2 minutes.

Deliverables:

- Screenshot of the dashboard with real traffic.
- The alert firing and resolving in Grafana Alerting.
- Every panel's LogQL read aloud.

### 5. Cardinality and cost

Add `user_id` as a Loki label, generate traffic, record the stream-count
explosion, then revert to the JSON body and label only `level`.

Deliverables:

- Before/after stream counts and chunk-store size.
- A one-paragraph rule for the team: what may become a label.
- A LogQL query that finds user u42's events without the label.

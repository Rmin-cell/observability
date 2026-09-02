# Phase 3 speaker roadmap — what to say, slide by slide

Half-day workshop, ~3.5 hours plus breaks. The deck is
[`phase-3/index.html`](index.html); every slide below has a number.
Each section: what to say, what to ask, and where students get stuck.

---

## Section A · Opening (slides 1–3, ~10 min)

**1 · Cover** — "Metrics told you something is wrong. Today you build the half
that tells you what exactly happened." One sentence, move on.

**2 · Roadmap** — Callback: phase 1 = metrics path, phase 2 = scale + alerting.
Phase 3 is the logs path, same shape: collect → transform → push → label →
store → query. Point out the symmetry with slide 22 later.

**3 · Outcome** — Read the four verbs. Promise: by the end, everyone queries
their own logs in Grafana.

**Ask:** "Who has run `kubectl logs` and then lost the pod? That is the problem
we solve." Get hands.

---

## Section B · Theory: collection (slides 4–10, ~45 min)

**4 · Part 1 divider** — "Eight slides, then your cluster."

**5 · Where logs live** — The one fact everything rests on: the container
runtime writes `/var/log/pods/.../0.log`; `/var/log/containers/*.log` are
symlinks; `kubectl logs` reads the same bytes via the kubelet. Logs never
leave the node alone.

**6 · Three ways out** — App-push, sidecar, node agent. Kill the first two in
one line each ("crashes lose logs", "doubles cost per workload"). Node agent
wins because apps stay dumb.

**7 · Why Vector** — Rust binary, backpressure, disk checkpoints,
`kubernetes_logs` source. Don't bad-mouth Promtail; say "Vector does the same
job with a general pipeline you'll reuse for every other destination."

**8 · Vector mental model** — sources → transforms → sinks. This is the mental
model of the whole day. Draw it with your hands every time.

**9 · Vector architecture** — three stages, each with a what and a why:
source = one glob finds every pod; transform = labels decided at push, not
at query time; sink = one protocol to debug. Scaling note: one pod reads one
node's directory — `role: Agent` turns this into a DaemonSet when nodes
multiply.

**10 · What the agent needs** — hostPath, RBAC, data dir. Say the security
line: "If a collector asks for secrets or exec, ask why."

**Demo cue:** run `ls /var/log/containers | head` live on the lab node.

---

## Section C · Theory: storage (slides 11–16, ~45 min)

**11 · Loki mental model** — "Prometheus for logs." Stream = unique label set;
index is tiny; chunks are compressed lines in a store. "You pay for labels,
not for lines."

**12 · Loki architecture** — walk the write path left to right, then the read
path right to left. Each component gets a what and a why: distributor routes
and rejects bad labels; ingester holds + WAL so accepted lines survive a
restart; querier reads only matching chunks; compactor makes retention real.

**13 · Golden rule** — Good labels: namespace, app, level. Label bombs:
user_id, trace_id. Tell the cardinality-bomb story from homework 2 now — it
lands later.

**Ask:** "You want to find all logs of user u42. Label or body?" (Body —
parse at query time. This is the exam question.)

**14 · LogQL anatomy** — selector uses the index; everything after `|` runs on
lines. "Filter early, parse late."

**15 · Four queries** — read them out loud, plain English each.

**16 · Deployment modes** — components never change, only pod counts. Lab =
single binary. One line on simple-scalable.

**Break (~10 min).**

---

## Section D · Theory: the lab config (slides 17–18, ~15 min)

**17 · Loki values** — replication_factor 1 = "one copy, lab only". Retention
24h. Point at `retention_enabled` in the raw manifest — values alone do
nothing.

**18 · Vector values** — the remap promotes `.kubernetes.*` into plain fields;
labels pull from them. `user_id` stays in the body. Chart wires RBAC and
hostPath — students verify against slide 10.

---

## Section E · Hands on: install and map (slides 19–23, ~50 min)

**19 · Part 2 divider.**

**20 · Install** — students run the two helm installs. Circulate; the common
failure is the namespace not existing or a stale phase-2 release.

**21 · Live task 1** — deploy + component map. Acceptance: the spoken map
source → transform → sink → distributor → ingester → querier.

**22 · The push contract** — show the exact JSON Vector POSTs: stream =
label set, values = [epoch-nanoseconds, raw line]. Students can now name
every field before seeing it automated.

**23 · Smoke-test Loki** — five steps, run live: ready, labels, push one line
by hand with curl, read it back, datasource check in Grafana. Point out that
step 03 is the exact API Vector automates — students learn the contract
before the collector hides it.

---

## Section F · Hands on: query (slides 24–28, ~50 min)

**24 · Live task 2** — trace one line end to end. Acceptance: seen on disk,
seen in Explore, and the carrying components named. Under 2 minutes write →
visible.

**25 · Explore** — datasource URL, Explore, Live tail. "Watch your own request
appear" always gets a reaction. Mention logcli for terminal folks.

**26 · Live task 3** — parse JSON, promote `level` to a label. Common
failure: VRL compile error — point at `vector vrl` for offline testing.

**27 · LogQL at work** — the four questions. Query 4 is the bridge to alerting.

**28 · Cost control** — drop health-check noise at the agent, retention
honest. "Drop what you never queried; you can't recover what Loki never
received."

**Break (~10 min).**

---

## Section G · Homework briefings (slides 29–31, ~20 min)

**29 · Homework 1** — dashboard with four panels + one Grafana alert that
fires and resolves. They must read every panel's LogQL aloud.

**30 · Homework 2** — the label bomb: add `user_id` as a label, watch stream
count explode, then revert. Deliverable: the before/after number and a
one-paragraph team rule.

**31 · Wrap-up** — metrics (ph1) + logs (ph3), two of three signals. Next:
traces. Closing line: "The next useful log query starts with an incident —
not with a dashboard."

---

## Troubleshooting cheat sheet

| Symptom | First check | Usual cause |
|---|---|---|
| No logs in Explore | Vector sink metrics (:8686) | Sink error — Loki URL, port |
| Vector pod crashloops | `kubectl describe` | hostPath mount missing |
| Streams carry no namespace/pod | Vector remap transform | `.kubernetes.*` deleted before use |
| Loki never Ready | `kubectl logs loki-0` | Config error — schema/ring |
| retention not deleting | compactor config | `retention_enabled` missing |

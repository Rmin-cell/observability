# Hamamooz phase 2 article order

This is the recommended order for the Phase 2 articles and classroom
discussion. It starts with the storage decision, follows one metric through the
complete pipeline, and ends with visualization and alerting.

Phase 1 is assumed knowledge: observability, availability and reliability,
logs and metrics, Prometheus, Grafana, and the basic exporter concept.

## 1. VictoriaMetrics: purpose and advantages

Introduce VictoriaMetrics as a time-series database that accepts Prometheus
metrics and query APIs. Explain what remains familiar and what VictoriaMetrics
adds: VMAgent buffering, MetricsQL, multiple ingestion protocols, and a path
from a single process to a cluster.

Readers should finish able to explain why the workshop uses VictoriaMetrics
without describing it as a replacement for application instrumentation.

Reference: [VictoriaMetrics documentation](https://docs.victoriametrics.com/victoriametrics/)

## 2. VictoriaMetrics architecture and installation

Compare VMSingle with the cluster components `vminsert`, `vmstorage`, and
`vmselect`. Then introduce the workshop Helm installation and the roles of
VMSingle, VMAgent, VMAlert, Alertmanager, Grafana, node-exporter, and
kube-state-metrics.

Keep production HA, persistence, authentication, multitenancy, logs, and
traces out of scope. End this article with **Live assignment 1**.

References:

- [Single-server VictoriaMetrics](https://docs.victoriametrics.com/victoriametrics/single-server-victoriametrics/)
- [Cluster VictoriaMetrics](https://docs.victoriametrics.com/victoriametrics/cluster-victoriametrics/)
- [VictoriaMetrics Kubernetes stack](https://docs.victoriametrics.com/helm/victoria-metrics-k8s-stack/)

## 3. Exporters and application instrumentation

Explain the boundary between an exporter and code-level instrumentation.
Compare what node-exporter, kube-state-metrics, and a Django application can
observe. Introduce counters, gauges, histograms, and labels through concrete
examples rather than as an isolated glossary.

End this article with **Live assignment 2**.

References:

- [Prometheus exporters](https://prometheus.io/docs/instrumenting/exporters/)
- [Python client metric types](https://prometheus.github.io/client_python/instrumenting/)

## 4. Exposing useful metrics from Django

Add `django-prometheus` for framework-level HTTP metrics and
`prometheus_client` for the workshop business counter. Explain why the counter
increments only after the business operation succeeds and why user IDs, email
addresses, raw paths, and request IDs are dangerous metric labels.

The article should end with a local `/metrics` verification before Kubernetes
is introduced.

References:

- [django-prometheus](https://github.com/django-commons/django-prometheus)
- [Prometheus instrumentation practices](https://prometheus.io/docs/practices/instrumentation/)
- [Metric and label naming](https://prometheus.io/docs/practices/naming/)

## 5. Building the collection and storage pipeline

Follow one sample from the Django `/metrics` endpoint through Service
discovery, `VMServiceScrape`, VMAgent scraping and buffering, remote write, and
VMSingle storage. Separate scrape failures from remote-write failures and
explain that a stored-data query does not call the application.

End this article with **Live assignment 3**.

References:

- [VMServiceScrape](https://docs.victoriametrics.com/operator/resources/vmservicescrape/)
- [VMAgent](https://docs.victoriametrics.com/victoriametrics/vmagent/)

## 6. Querying metrics with PromQL and MetricsQL

Teach the query sequence: select series, calculate change over time, and
aggregate across series. Cover `rate`, label filters, aggregation, ratios, and
`histogram_quantile` using the Django metrics from the previous articles.
Introduce MetricsQL as a compatible extension and show when explicit windows
remain clearer and more portable.

References:

- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus histograms](https://prometheus.io/docs/practices/histograms/)
- [MetricsQL](https://docs.victoriametrics.com/MetricsQL.html)

## 7. Connecting Grafana and building useful dashboards

Show how the chart provisions the VictoriaMetrics datasource and bundled
dashboards. Build panels for request rate, error ratio, p95 latency, and the
business-event rate. Emphasize units, legends, decision value, and validating
queries in Explore before creating panels.

End this article with **Homework assignment 4**.

Reference: [VictoriaMetrics and Grafana](https://docs.victoriametrics.com/victoriametrics/integrations/grafana/)

## 8. Alerting with VMRule, VMAlert, and Alertmanager

Explain the separate responsibilities of the rule definition, evaluator, and
alert router. Walk through the custom rule expression, evaluation interval,
Pending and Firing states, the `for` duration, grouping, and routing. Keep
external receivers out of scope for the workshop.

End this article with **Homework assignment 5** and close by tracing the full
path from application event to actionable alert.

References:

- [VMRule](https://docs.victoriametrics.com/operator/resources/vmrule/)
- [VMAlert](https://docs.victoriametrics.com/victoriametrics/vmalert/)

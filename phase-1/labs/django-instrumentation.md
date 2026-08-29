# Expose /metrics from the Django application

This lab gives Django a Prometheus text endpoint at `/metrics`. No custom
metrics yet—those come in homework 4, after the scrape path works.

## 1. Install the exporter

```sh
python -m pip install django-prometheus
```

Record `django-prometheus` in the dependency file used by your image, then
rebuild and deploy it.

## 2. Configure Django

Add the application and place the middleware around all existing middleware:

```python
# settings.py
INSTALLED_APPS = [
    "django_prometheus",
    *INSTALLED_APPS,
]

MIDDLEWARE = [
    "django_prometheus.middleware.PrometheusBeforeMiddleware",
    *MIDDLEWARE,
    "django_prometheus.middleware.PrometheusAfterMiddleware",
]
```

Expose the exporter at the root `/metrics` path:

```python
# project/urls.py
from django.urls import include, path

urlpatterns = [
    path("", include("django_prometheus.urls")),
    # existing routes...
]
```

## 3. Verify before Kubernetes

```sh
curl -fsS http://localhost:8000/metrics | head
```

Generate a few requests against the app, repeat the command, and confirm the
response contains `django_http_` metrics in Prometheus text format
(`# HELP`, `# TYPE`, then sample lines).

## 4. Connect Prometheus

Adapt and apply [`app-monitoring.yaml`](app-monitoring.yaml):

1. Point the `ServiceMonitor` selector at your app's Service labels.
2. Make sure the Service port is named `http`, or change `port:` to match.
3. `kubectl apply -f app-monitoring.yaml`

Then in the Prometheus web UI, confirm the target is healthy:

```sh
kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 9090:9090
# Visit http://localhost:9090/targets — your app target should show up == 1
```

Query `up` first. If `up` is 1 for your target, every later query has data.

## Workshop limitation

Run one Gunicorn worker per pod for this lab. Multiple pods are fine because
Prometheus scrapes each endpoint separately. Production multi-process Python
metrics require the Prometheus client's multiprocess configuration and are
outside this half-day workshop.

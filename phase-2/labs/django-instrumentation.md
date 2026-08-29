# Instrument the Django application

This lab exposes Django HTTP metrics at `/metrics` and adds one deliberately
low-cardinality business counter.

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

## 3. Add one business metric

Create a module imported by the code path that creates an item:

```python
# app/metrics.py
from prometheus_client import Counter

BUSINESS_EVENTS = Counter(
    "hamamooz_business_events_total",
    "Completed business events",
    ["event"],
)
BUSINESS_EVENTS.labels(event="item_created")
```

Increment it only after the operation succeeds:

```python
from .metrics import BUSINESS_EVENTS

# immediately after a successful create/save
BUSINESS_EVENTS.labels(event="item_created").inc()
```

Do not add user IDs, email addresses, request paths, or other unbounded values
as labels. Every unique label combination creates another time series.

## 4. Verify before Kubernetes

```sh
curl -fsS http://localhost:8000/metrics | grep -E \
  'django_http_requests|hamamooz_business_events_total'
```

Generate one successful create request, repeat the command, and confirm the
counter increased.

## Workshop limitation

Run one Gunicorn worker per pod for this lab. Multiple pods are fine because
VMAgent scrapes each endpoint separately. Production multi-process Python
metrics require the Prometheus client's multiprocess configuration and are
outside this half-day workshop.

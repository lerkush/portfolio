---
title: 'OpenTelemetry ile Distributed Tracing'
description: 'Microservice mimarisinde request''leri uçtan uca izlemek için OpenTelemetry nasıl kurulur? FastAPI, Kubernetes ve Jaeger entegrasyonu ile pratik örnekler.'
pubDate: '2024-03-01'
tags: ['OpenTelemetry', 'Observability', 'FastAPI', 'Jaeger', 'DevOps']
readingTime: 8
---

## Distributed Tracing Neden Önemli?

Monolitik uygulamalardan microservice'lere geçiş, debugging'i inanılmaz derecede zorlaştırır. Bir request 10 farklı servisten geçiyorsa, hataları bulmak için distributed tracing şart.

## FastAPI'de OpenTelemetry Kurulumu

```python
# requirements.txt
opentelemetry-api==1.22.0
opentelemetry-sdk==1.22.0
opentelemetry-instrumentation-fastapi==0.43b0
opentelemetry-exporter-otlp-proto-grpc==1.22.0
```

```python
# main.py
from fastapi import FastAPI
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

# Tracer setup
provider = TracerProvider()
exporter = OTLPSpanExporter(endpoint="http://otel-collector:4317")
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

app = FastAPI()
FastAPIInstrumentor.instrument_app(app)

tracer = trace.get_tracer(__name__)

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    with tracer.start_as_current_span("get-user-from-db") as span:
        span.set_attribute("user.id", user_id)
        # DB query...
        user = await db.get_user(user_id)
        span.set_attribute("user.found", user is not None)
        return user
```

## Kubernetes'te OTel Collector

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
  memory_limiter:
    limit_mib: 512

exporters:
  jaeger:
    endpoint: jaeger-collector:14250
    tls:
      insecure: true
  prometheus:
    endpoint: "0.0.0.0:8889"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [jaeger]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
```

## Custom Span Attributes ile Zengin Context

Context propagation, distributed system'larda bir request'in yolculuğunu tam olarak anlamamızı sağlar.

```python
from opentelemetry.propagate import inject, extract
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

async def call_downstream_service(data: dict, headers: dict):
    # Inject trace context into outgoing request headers
    propagator = TraceContextTextMapPropagator()
    carrier = {}
    inject(carrier)
    headers.update(carrier)
    
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "http://service-b/process",
            json=data,
            headers=headers
        )
    return response
```

## Grafana ile Trace Visualization

Jaeger'ı Grafana'ya bağlayarak hem metrics hem traces'i aynı panelde görebilirsiniz. Bu, bir performance anomalisini hem Prometheus metriclerinde hem trace'lerde aynı anda analiz etmenizi sağlar — "exemplars" özelliği ile.

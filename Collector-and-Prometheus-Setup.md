# Collector and Prometheus setup

otelx sends traces to an OTLP gRPC collector and serves metrics for Prometheus
to scrape. This guide connects both. It adapts the configuration in
[examples/gingonic-simple](https://github.com/twistingmercury/otelx/tree/main/examples/gingonic-simple).

## Goal

Run a collector that receives your service's spans, and a Prometheus server
that scrapes its metrics.

```mermaid
flowchart LR
    svc["Your service<br/>otelx"] -->|"OTLP gRPC :4317"| col["OpenTelemetry<br/>Collector"]
    prom["Prometheus"] -->|"scrapes /metrics :9090"| svc
```

Traces are pushed to the collector. Metrics are pulled by Prometheus, so they
do not pass through the collector. See [[How-it-works]] for the reason.

## Minimal working snippet

### Point the service at the collector

otelx reads the collector settings from the standard `OTEL_EXPORTER_OTLP_*`
environment variables, so you set them on the process, not in `Config`:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
export OTEL_EXPORTER_OTLP_HEADERS="authorization=Bearer%20my-token"
```

- **`OTEL_EXPORTER_OTLP_ENDPOINT`** is the collector address. The default is
  `https://localhost:4317`.
- **`OTEL_EXPORTER_OTLP_HEADERS`** adds headers to every export request, as
  URL-encoded `key=value` pairs. Separate several pairs with commas. Use it
  for a hosted collector or backend that needs an API key.
- **TLS** follows the endpoint:
  - An `https://` endpoint uses TLS, which is also the default.
  - An `http://` endpoint turns TLS off.
  - `OTEL_EXPORTER_OTLP_INSECURE=true` also turns TLS off.

The service also needs `Tracing: true` and a `MetricsAddr`; see
[[Getting-Started]]. [[Configuration]] lists the other `OTEL_EXPORTER_OTLP_*`
variables the exporter honors.

### A minimal collector configuration

Save this as `otel-collector-config.yaml`. It accepts OTLP over gRPC, batches
spans and prints them to the collector's log. It is a reduced form of the
example's configuration:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024

exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

The `debug` exporter is for trying things out. To send spans to a backend,
replace it with that backend's exporter. The example sends them to Jaeger with
an `otlp/jaeger` exporter:

```yaml
exporters:
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true
```

### A Prometheus scrape configuration

Save this as `prometheus.yml`. The target is your service's `MetricsAddr`, and
the path defaults to `/metrics`, which is also Prometheus' default:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "my-service"
    static_configs:
      - targets: ["my-service:9090"]
```

If you set `Config.MetricsPath` to something else, add a `metrics_path` key to
the job.

### Run it with Docker Compose

This compose file starts the collector and Prometheus beside your service. It
follows the example's `docker-compose.yaml`, with the Jaeger container and
the build of the example service removed. Replace the `my-service` entry with
your own image:

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    container_name: otel-collector
    command: ["--config=/etc/otel-collector-config.yaml"]
    volumes:
      - ./otel-collector-config.yaml:/etc/otel-collector-config.yaml:ro
    ports:
      - "4317:4317"
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9091:9090"
    depends_on:
      - my-service
  my-service:
    image: my-service:latest
    container_name: my-service
    ports:
      - "9090:9090"
    environment:
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
      - OTEL_EXPORTER_OTLP_INSECURE=true
    depends_on:
      - otel-collector
```

Prometheus listens on port 9090 inside its container and is published on
`9091` so it does not clash with the service's metrics port.

## What to expect

- The collector log shows each batch of spans, with the resource attributes
  otelx sets, such as `service.name`. [[Log-Fields-and-Resource-Attributes]]
  lists them.
- Prometheus shows the target as up at `http://localhost:9091/targets`, and
  your instruments, the Go runtime metrics and `target_info` are queryable.
- Counters carry a `_total` suffix in Prometheus. A counter named `requests`
  is queried as `requests_total`.

## Common pitfalls

- **The default endpoint is `https://localhost:4317`.** With no environment
  variables set, the exporter dials `localhost` over TLS. In a container,
  `localhost` is the service itself, not the collector, so spans go nowhere.
  Set `OTEL_EXPORTER_OTLP_ENDPOINT` to the collector's address.
- **A collector without TLS needs an `http://` scheme or
  `OTEL_EXPORTER_OTLP_INSECURE=true`.** The collector configuration above
  has no TLS settings. If the endpoint is `https://` or has no scheme, the
  TLS handshake fails and spans are dropped. Either use an `http://`
  endpoint, as the compose file does, or set
  `OTEL_EXPORTER_OTLP_INSECURE=true`. Use neither against an endpoint that
  carries credentials in headers over an untrusted network.
- **Export failures do not stop the service.** A collector that is down shows
  up as a `traces export` error in the log, typically at flush or shutdown,
  and the spans in that batch are lost. See [[FAQ-and-Troubleshooting]].
- **The scrape target must reach the metrics port.** `MetricsAddr: ":9090"`
  listens on every interface. An address such as `"127.0.0.1:9090"` is not
  reachable from another container.
- **Only traces use the collector.** otelx exports metrics through the
  Prometheus endpoint and logs as JSON. Adding `metrics` or `logs` pipelines
  to the collector, as the example does, has no effect on what otelx sends.
- **A collector `latest` tag can change under you.** Pin the image tags for
  anything beyond a local trial.

# otelx wiki

Every Go service needs the same telemetry plumbing: a tracer provider, a
metrics endpoint, a logger that can be tied back to traces, and a clean
shutdown. otelx does that setup in one call and hands back the real
OpenTelemetry SDK providers. For the short version and a quick start, see the
[README](https://github.com/twistingmercury/otelx#readme).

## Start here

1. [[Why-otelx]] explains the problem and what otelx does and doesn't own.
2. [[Getting-Started]] gets a first trace, metric and log line out of a service.
3. [[Collector-and-Prometheus-Setup]] points it at a real collector and scraper.

## Concepts

- [[Why-otelx]]: the problem otelx solves and its design stance
- [[How-it-works]]: logging, metrics, tracing, resources and global state

## Guides

- [[Getting-Started]]: install, initialize, shut down
- [[Graceful-Shutdown]]: flush telemetry when a signal stops the service
- [[Collector-and-Prometheus-Setup]]: OTLP endpoint, TLS and scraping
- [[Sampling-Traces]]: choosing a sampler
- [[Correlating-Logs-and-Traces]]: trace and span IDs in log lines
- [[Gin-Middleware]]: request logging for Gin services
- [[Testing-with-otelx]]: in-memory exporters and random metrics ports

## Reference

- [[Configuration]]: every `Config` field and `OTEL_*` variable
- [[API-Reference]]: every exported function, type and option
- [[Log-Fields-and-Resource-Attributes]]: everything otelx emits

## Help

- [[Migrating-from-v1]]: the v1 to v2 mapping
- [[FAQ-and-Troubleshooting]]: symptoms and fixes

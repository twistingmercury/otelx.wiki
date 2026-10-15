# FAQ and troubleshooting

Symptoms first, then the cause and the fix. Each entry links to the page that
explains it. For the settings themselves, see [[Configuration]].

- [Initialize returns an error](#initialize-returns-an-error)
- [No spans appear in the backend](#no-spans-appear-in-the-backend)
- [The metrics endpoint is missing](#the-metrics-endpoint-is-missing)
- [Logs have no trace_id](#logs-have-no-trace_id)
- [The last spans before a restart are missing](#the-last-spans-before-a-restart-are-missing)
- [Initialize is called more than once](#initialize-is-called-more-than-once)
- [What does otelx change globally](#what-does-otelx-change-globally)
- [Gin handlers](#gin-handlers)

## Initialize returns an error

### ServiceName is required

The error reads `invalid configuration: ServiceName is required unless
OTEL_SERVICE_NAME is set`. Neither `Config.ServiceName` nor the environment
variable has a value. Set one of them. No provider is created and no global
changes when validation fails.

### invalid LogLevel

The error reads `invalid LogLevel "<value>": ...`. `LogLevel` must be a name
that zerolog accepts: `trace`, `debug`, `info`, `warn`, `error`, `fatal`,
`panic` or `disabled`. Case does not matter, and an empty string means `info`.

### The service name is blank but there was no error

`OTEL_SERVICE_NAME` is only checked for being non-empty. A value of only spaces
passes validation, but the SDK trims it when it builds the resource, so no
service name is set. Check the variable in your deployment. See
[[Configuration]].

### A panic mentioning "host/path missing /"

`MetricsPath` has no leading slash, such as `"metrics"`. The check is not made
during validation, so `Initialize` panics while it registers the handler. Write
`"/metrics"`.

### failed to listen on metrics address

The full text is `failed to setup metrics: failed to listen on metrics
address "<addr>": ...`. Another process holds the port, or the address cannot
be bound. `Initialize` binds the port before it returns, so the failure shows
up here and not later, and any tracer provider it had already created is shut
down. Free the port, or use `":0"` and read the result from
`Telemetry.MetricsURL`. See [[How-it-works]] and [[Testing-with-otelx]].

## No spans appear in the backend

Work through these in order.

1. **`Tracing` is false.** It defaults to `false`. Without it there is no
   tracer provider, `Telemetry.TracerProvider` is nil, and `otel.Tracer`
   returns a no-op tracer, so spans are never created. A call such as
   `tel.TracerProvider.ForceFlush` then panics on the nil pointer. Set
   `Tracing: true`. See [[Getting-Started]].
2. **A custom `TraceExporter` without `Tracing`.** `TraceExporter` and
   `Sampler` are ignored while `Tracing` is false.
3. **The endpoint is wrong.** With no variables set, the exporter dials
   `localhost:4317`. In a container, `localhost` is the service itself. Set
   `OTEL_EXPORTER_OTLP_ENDPOINT` to the collector's address. The variable is
   ignored if you pass your own `TraceExporter`. See
   [[Collector-and-Prometheus-Setup]].
4. **TLS does not match the collector.** The exporter uses TLS unless the
   endpoint starts with `http://` or `OTEL_EXPORTER_OTLP_INSECURE=true` is set.
   A collector without TLS and an endpoint without `http://` fails the
   handshake, and the spans are dropped. The reverse also fails: an `http://`
   endpoint against a collector that expects TLS. See
   [[Collector-and-Prometheus-Setup]].
5. **Export errors do not stop the service.** A collector that is down or
   refusing the connection does not make `Initialize` fail, because the batch
   exporter sends in the background. Look for `traces export` errors in the
   output, typically at flush or shutdown. Spans in a failed batch are lost.
6. **The spans were not sampled.** `OTEL_TRACES_SAMPLER` may be `always_off` or
   a low ratio, and the default sampler follows the parent span, so a request
   that arrives with an unsampled parent is not exported. See
   [[Sampling-Traces]].
7. **The process exits before the batch is sent.** Spans are batched. Call
   `Shutdown` before the program exits so they are flushed, and log its error.
   See [[Getting-Started]].
8. **A sampler variable has a typo.** An unrecognized `OTEL_TRACES_SAMPLER`
   name, or an `OTEL_TRACES_SAMPLER_ARG` that is not a number from 0.0 to 1.0,
   is reported through the OpenTelemetry error handler, and the default sampler
   or a ratio of 1.0 stays in place. Nothing is returned to your code. See
   [[Configuration]].

## The metrics endpoint is missing

- **`MetricsAddr` is empty.** Metrics are off by default. With no address
  there is no meter provider and no metrics server, `Telemetry.MeterProvider`
  is nil, and `MetricsURL` returns an empty string. Set `MetricsAddr`, such as
  `":9090"`.
- **The port is in use.** `Initialize` returns the error described
  [above](#failed-to-listen-on-metrics-address), so there is no server at all.
- **The path differs.** The server answers on `MetricsPath`, which defaults to
  `/metrics`. `MetricsPath` has no effect when `MetricsAddr` is empty.
- **The address is not reachable.** `":9090"` listens on every interface, but
  `"127.0.0.1:9090"` is not reachable from another container, so a scraper
  there sees nothing. See [[Collector-and-Prometheus-Setup]].
- **An expected metric is missing.** Metrics you register on the Prometheus
  default registry do not appear, because each `Telemetry` serves its own
  registry. Create instruments with `otel.Meter` or the provider on
  `Telemetry`. The exporter adds `_total` to counter names, so a counter called
  `jobs` is scraped as `jobs_total`. See [[How-it-works]].

## Logs have no trace_id

`Telemetry.Logger` never carries trace fields. Only a logger built with
`LoggerWithSpan` from a context that holds a span does. Check these:

- **You logged with `tel.Logger` directly.** Build a logger with
  `otelx.LoggerWithSpan(tel.Logger, ctx)` and log with that.
- **You passed the wrong context.** Use the context returned by `Start`, not
  the one you passed in.
- **There is no span.** `LoggerWithSpan` returns the logger unchanged when the
  context has no valid span. That includes code that runs before a span starts
  and any request that is not traced. Tracing must also be on, or there are no
  spans to read.
- **Gin without `otelgin`.** The Gin middleware reads the span but does not
  start one. Register `otelgin.Middleware` before the otelx middleware. See
  [[Gin-Middleware]].

The reverse also happens: a `trace_id` on a log line does not mean the trace
reached the backend. An unsampled span still has valid IDs. See
[[Correlating-Logs-and-Traces]] and [[Sampling-Traces]].

## The last spans before a restart are missing

The spans and metrics from just before a deploy or restart never arrive, and
the log has no sign that `Shutdown` ran. The usual cause is a signal. When
`docker stop` or Kubernetes sends SIGTERM, Go ends the process at once by
default, so `defer tel.Shutdown(ctx)` in `main` never runs and the batch span
processor loses whatever it was holding. Catch the signal with
`signal.NotifyContext`, stop the HTTP server, and call `Shutdown` with a fresh
context that has a timeout. See [[Graceful-Shutdown]].

## Initialize is called more than once

It is safe. Each call returns an independent `Telemetry` with its own logger,
providers, Prometheus registry and metrics server, so two instances in one
process do not interfere. Before v2 a second call broke the metrics endpoint
with duplicate `target_info` errors; that is fixed.

Consider these points:

- **Two fixed ports collide.** The second call returns the address-in-use
  error if both use `":9090"`. Use `":0"` for the extra instances.
- **The globals follow the latest call.** `otel.Tracer` and `otel.Meter` use
  the providers of the most recent call. Take the provider from the specific
  `Telemetry` when you need a particular instance.
- **Shut down each instance.** Each one holds a server and exporters.

This pattern is common in tests; see [[Testing-with-otelx]].

## What does otelx change globally

`Initialize` calls only these, and only after every step has succeeded:

- `otel.SetTracerProvider` and `otel.SetTextMapPropagator`, when `Tracing` is
  true
- `otel.SetMeterProvider`, when `MetricsAddr` is set

It does not change zerolog's global level, so the configured `LogLevel`
applies to the returned logger only and other zerolog loggers in the process
keep theirs. It does not use the default Prometheus registry, and it sets no
global logger. A failed call leaves the globals as they were.

`Shutdown` does not reset them. After it, `otel.Tracer` still hands out
tracers from a stopped provider, and spans started from them are not
exported. Tests that call `Initialize` replace the earlier registration, so
avoid `t.Parallel` where tests rely on the global tracer. See
[[How-it-works]] and [[Testing-with-otelx]].

## Gin handlers

- **`MustLogger` panics.** The logger is not on the Gin context because the
  route runs without `LoggingMiddleware` or `CorrelationMiddleware`, which is
  common in a test that builds a bare engine. Register the middleware, or call
  `Logger(c, tel)`, which falls back to a logger built from the request
  context.
- **No request line for a panicking handler.** With `gin.Recovery()` before the
  otelx middleware, the panic unwinds past it. See [[Gin-Middleware]].
- **The query string is missing from request lines.** This is deliberate,
  because it can carry tokens or personal data. See [[Gin-Middleware]].

## Still stuck

Compare the symptom with [[API-Reference]] for the exact behavior of each
call. If you are upgrading from v1, see [[Migrating-from-v1]].

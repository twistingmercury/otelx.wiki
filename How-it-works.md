# How it works

`Initialize` takes a `Config`, reads the standard `OTEL_*` environment
variables through the SDK, and returns a `Telemetry` holding a logger and the
providers that `Config` enabled. For the reasons behind this shape, see
[[Why-otelx]].

```mermaid
flowchart LR
    cfg["otelx.Config"] --> init["otelx.Initialize"]
    env["OTEL_* environment"] --> init
    init --> log["Logger<br/>zerolog JSON"]
    init --> mp["MeterProvider"]
    init --> tp["TracerProvider"]
    mp --> prom["/metrics<br/>Prometheus"]
    tp --> otlp["OTLP gRPC<br/>collector"]
    log -. "LoggerWithSpan<br/>adds trace_id, span_id" .- tp
```

`Initialize` builds the resource first, then tracing, then metrics. If metrics
setup fails, it shuts down the tracer provider it already created and returns
the error. It registers the global providers only after every step has
succeeded, so a failed call leaves the globals alone.

## Logging

The logger is always on. It is a zerolog JSON logger that writes to
`Config.LogWriter` and tags every line with a timestamp and the service
identity: `service`, `version` and `environment`, taken from the resource so
that values from `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES` show up in
the logs too. A field is left out when its value is empty. The level applies to
this logger only. At `debug` or `trace`, lines also carry the caller.

Logs do not go through the OpenTelemetry logs signal in otelx. Rather,
`LoggerWithSpan` takes the trace and span IDs of the span in a context and
puts them on a copy of the logger as `trace_id` and `span_id`. When the
context has no valid span, it returns the logger unchanged. A log backend can
then join a log line to its trace. The full field list is in
[[Log-Fields-and-Resource-Attributes]].

The following diagram shows how a span ID reaches a log line.

```mermaid
sequenceDiagram
    participant H as Handler
    participant T as Tracer
    participant L as LoggerWithSpan
    participant O as Log output
    H->>T: Start(ctx, "operation")
    T-->>H: ctx carrying the span
    H->>L: LoggerWithSpan(tel.Logger, ctx)
    L->>L: read trace ID and span ID from ctx
    L-->>H: logger with trace_id and span_id
    H->>O: logger.Info().Msg("handled request")
    Note over O: JSON line with service, trace_id, span_id
```

## Metrics

Metrics are on when `Config.MetricsAddr` is set. otelx uses the OpenTelemetry
Prometheus exporter, so instruments you create with `otel.Meter` appear in
Prometheus format.

- Every `Telemetry` owns a separate Prometheus registry and HTTP server
  instead of using the default registry, so several instances in one process
  do not collide.
- The registry also holds the Go runtime and process collectors.
- The server serves `Config.MetricsPath`, which defaults to `/metrics`, and
  uses a 10 second read header timeout.
- `Initialize` binds the port before it returns, so a port conflict comes back
  as an error. Use `":0"` to let the operating system pick a port, and
  `MetricsURL` to find out which one it chose. When the server listens on every
  interface, `MetricsURL` reports `localhost` as the host.

## Tracing

Tracing is on when `Config.Tracing` is true.

- Spans go to the OTLP gRPC exporter through a batch span processor. The
  exporter reads its endpoint, headers and TLS settings from the
  `OTEL_EXPORTER_OTLP_*` variables. To send spans elsewhere, set
  `Config.TraceExporter`.
- The sampler comes from `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG`,
  unless `Config.Sampler` is set. The default is `parentbased_always_on`, which
  defers to the parent span's decision, so a trace begun upstream is kept
  complete.
- The propagator combines W3C Trace Context and Baggage.

## Resources

Traces and metrics share one resource with `service.name`, `service.version`,
`deployment.environment.name`, `host.name`, `process.pid` and the SDK's own
`telemetry.sdk.*` attributes. Attributes from `OTEL_RESOURCE_ATTRIBUTES` and
`OTEL_SERVICE_NAME` are applied last, so they override the values in `Config`.
See [[Log-Fields-and-Resource-Attributes]] for the list, and [[Configuration]]
for every setting.

## Global state

`Initialize` sets these process-wide globals:

- `otel.SetTracerProvider`, when tracing is on
- `otel.SetTextMapPropagator`, with W3C Trace Context and Baggage, when
  tracing is on
- `otel.SetMeterProvider`, when metrics are on

It does not touch anything else. In particular:

- It does not change zerolog's global level. The configured level applies to
  the returned logger only.
- It does not use the default Prometheus registry.
- It does not set a global logger, or the OpenTelemetry global logger provider.

Each call to `Initialize` replaces the globals, so they always point at the
providers from the most recent call. Code that fetches a tracer or meter
through `otel` after a later call gets the later call's providers. To use a
specific instance, take the provider from its `Telemetry` value.

## Shutdown

`Shutdown` flushes and stops the tracer provider, the meter provider and the
metrics server. It attempts all three even if one fails, and returns the
failures joined with `errors.Join`. It does not reset the globals.

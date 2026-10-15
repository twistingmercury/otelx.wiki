# Why otelx

A Go service that wants traces, metrics and logs it can correlate has to wire
up a lot before it handles its first request. otelx does that wiring in one
call, so the code you write is the code that matters to your service.

## The boilerplate without otelx

With the OpenTelemetry SDK and Prometheus client alone, a service has to:

- Build a resource that names the service, its version and its environment,
  and share it between traces and metrics.
- Create an OTLP trace exporter and wrap it in a batch span processor.
- Create a tracer provider with that resource and a sampler, and register it
  as the global provider.
- Register a text map propagator so trace context crosses service boundaries.
- Create a Prometheus registry, register the Go runtime and process
  collectors, and connect the registry to a meter provider through the
  OpenTelemetry Prometheus exporter.
- Create a meter provider and register it as the global provider.
- Start an HTTP server for the metrics endpoint, and find out about a port
  conflict before the service claims to be ready.
- Build a logger that carries the service identity and can add the current
  trace and span IDs to a line.
- Shut all of it down in the right order, flushing spans and metrics, and
  report every failure rather than just the first.

None of these steps is hard. The trouble is that every service repeats them,
and small mistakes go unnoticed: a missing propagator breaks traces across
services without any error, a metrics server that fails to bind fails
silently in a goroutine, and a forgotten shutdown drops the last batch of
spans.

## With otelx

```go
tel, err := otelx.Initialize(ctx, otelx.Config{
    ServiceName: "my-service",
    MetricsAddr: ":9090",
    Tracing:     true,
})
if err != nil {
    log.Fatal(err)
}
defer tel.Shutdown(ctx)
```

`Initialize` builds the shared resource, the tracer provider, the meter
provider, the Prometheus server and the logger. It registers the providers
globally, so the rest of your code uses the standard `otel.Tracer` and
`otel.Meter` functions. `Shutdown` flushes and stops everything and returns
every failure joined together. [[How-it-works]] covers each piece in detail.

## Design stance

otelx configures what a service needs and leaves everything else to the
standard `OTEL_*` environment variables.

- **Config holds service identity and signal switches.** Service name,
  version, environment, log level, the metrics address and whether tracing is
  on.
- **The environment holds everything the SDK already reads.** The collector
  endpoint, headers, TLS, the sampler and extra resource attributes are set
  with `OTEL_EXPORTER_OTLP_*`, `OTEL_TRACES_SAMPLER` and
  `OTEL_RESOURCE_ATTRIBUTES`. otelx adds no fields for the endpoint, headers or
  TLS. For the sampler and exporter it offers optional `Config.Sampler` and
  `Config.TraceExporter` overrides; when they are nil, the environment decides.
  What you already know about OpenTelemetry configuration still applies, and
  operators can change these settings without a code change.
- **You get the real SDK types.** `Telemetry.TracerProvider` is a
  `*sdktrace.TracerProvider` and `Telemetry.MeterProvider` is a
  `*sdkmetric.MeterProvider`. There is no wrapper to learn, and anything the
  SDK offers, such as `ForceFlush`, is available directly.

## Next steps

- [[Getting-Started]] walks through a first service.
- [[How-it-works]] explains what `Initialize` sets up and which globals it
  changes.
- [[Configuration]] lists every `Config` field and environment variable.

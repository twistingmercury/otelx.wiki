# Migrating from v1

This page maps the v1 API to v2 and covers the module path change. For the
full history, see the
[CHANGELOG](https://github.com/twistingmercury/otelx/blob/main/CHANGELOG.md).
For the v2 settings, see [[Configuration]] and [[API-Reference]].

## Update the module paths

The library code now lives under `src/`, so the module paths include it. The
CHANGELOG lists this under Unreleased.

- Core library: change the old path `github.com/twistingmercury/otelx/v2` to
  `github.com/twistingmercury/otelx/src/v2`.
- Gin middleware: change the old path
  `github.com/twistingmercury/otelx/middleware/gin/v2` to
  `github.com/twistingmercury/otelx/src/middleware/gin/v2`.

Change the imports and the `require` lines in `go.mod`. Releases are tagged
`src/v*` and `src/middleware/gin/v*`. The old `v2.0.0` tags still resolve under
the old paths but get no further updates.

In v2 the Gin middleware is its own module, so a project that uses it needs a
second `require` line.

## Replace the options with a Config

v1 configured `Initialize` with functional options. v2 takes a `Config`
struct. Fields that v1 spread over many options are plain fields, and the
exporter and sampler settings come from the standard `OTEL_*` variables.

- `WithService(name, version, env)`: `Config.ServiceName`, `ServiceVersion`,
  `Environment`. Only the name is required, and `OTEL_SERVICE_NAME` can supply
  it.
- `WithLogLevel(zerolog.Level)`: `Config.LogLevel` as a level name, such as
  `"debug"`
- `WithLogWriter(w)`: `Config.LogWriter`
- `WithoutLogging()`: `Config.LogLevel: "disabled"`
- `WithMetrics(port)`: `Config.MetricsAddr`, such as `":9090"`
- `WithMetricsPath(path)`: `Config.MetricsPath`
- `WithTracing()`: `Config.Tracing: true`
- `WithTraceExporter(e)`: `Config.TraceExporter`
- `WithTraceSampleRate(r)`: `OTEL_TRACES_SAMPLER=parentbased_traceidratio`
  with `OTEL_TRACES_SAMPLER_ARG=r`, or `Config.Sampler`
- `WithOTLPEndpoint(e)`: `OTEL_EXPORTER_OTLP_ENDPOINT`
- `WithOTLPInsecure()`: `OTEL_EXPORTER_OTLP_INSECURE=true`, or an `http://`
  endpoint
- `WithAllSignals`, `WithDevelopmentDefaults`, `WithProductionDefaults`:
  Removed. Set the fields directly.
- `tel.Tracer(name)`, `tel.Meter(name)`: `otel.Tracer(name)`,
  `otel.Meter(name)`, or the provider fields
- `tel.Config()`: Removed
- `NewDefaultConfig`, `Config.Validate`, `Config.Clone`: Removed
- `NewResource`, `MetricsServer`, `LogLevel`, `Default*` constants: Unexported
  or removed

`WithTraceSampleRate` needs a closer look. The `parentbased_` sampler follows
the parent span's decision, which the v1 sampler did not. See
[[Sampling-Traces]].

## Behavior that changed

Check these when you upgrade, because the code may compile and still behave
differently.

- **Endpoint, headers, TLS and sampling come from the environment.** otelx no
  longer overrides the `OTEL_EXPORTER_OTLP_*` and `OTEL_TRACES_SAMPLER`
  variables with its own defaults. See [[Collector-and-Prometheus-Setup]].
- **The environment overrides `Config`.** `OTEL_SERVICE_NAME` and
  `OTEL_RESOURCE_ATTRIBUTES` win over the values in `Config`. See the
  precedence list in [[Configuration]].
- **The resource attribute is `deployment.environment.name`.** It replaces the
  deprecated `deployment.environment`, so a dashboard or query that filters on
  the old name needs the new one. See [[Log-Fields-and-Resource-Attributes]].
- **Metrics use a per-instance registry.** Each `Telemetry` serves its own
  Prometheus registry, not the global default one, so metrics you registered
  with the default registry no longer appear on `/metrics`. Create instruments
  with `otel.Meter` instead. See [[How-it-works]].
- **A busy metrics port is an error.** `Initialize` returns it instead of
  printing it from a background goroutine.
- **zerolog's global level is untouched.** `Initialize` no longer calls
  `zerolog.SetGlobalLevel`, so a program that relied on it must set the global
  level itself.
- **The Gin request log omits the query string.** It could carry tokens or
  personal data. See [[Gin-Middleware]].

If something goes wrong after the upgrade, see [[FAQ-and-Troubleshooting]].

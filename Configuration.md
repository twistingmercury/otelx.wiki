# Configuration

Reference for every setting that `otelx.Initialize` honors: the fields of
`Config` and the `OTEL_*` environment variables. For a first working setup,
see the quick start in the
[README](https://github.com/twistingmercury/otelx#readme). For how the pieces
fit together, see [[How-it-works]].

Import path: `github.com/twistingmercury/otelx/src/v2`.

## Config

`Config` is defined in `src/config.go`. The zero value is valid apart from
`ServiceName`, which is required unless `OTEL_SERVICE_NAME` is set. In the
list below, `sdktrace` is `go.opentelemetry.io/otel/sdk/trace`.

- `ServiceName` (`string`, no default): Becomes `service.name` and the
  `service` log field. Required.
- `ServiceVersion` (`string`, default empty): Becomes `service.version` and the
  `version` log field. Omitted when empty.
- `Environment` (`string`, default empty): Becomes
  `deployment.environment.name` and the `environment` log field. Omitted when
  empty.
- `LogLevel` (`string`, default `"info"`): Minimum level of the returned
  logger.
- `LogWriter` (`io.Writer`, default `os.Stdout`): Destination of the JSON log
  lines.
- `MetricsAddr` (`string`, default empty): Listen address of the Prometheus
  server. Metrics are disabled when empty.
- `MetricsPath` (`string`, default `"/metrics"`): HTTP path the metrics are
  served on.
- `Tracing` (`bool`, default `false`): Creates the tracer provider when true.
- `TraceExporter` (`sdktrace.SpanExporter`, default the OTLP gRPC exporter):
  Replaces the default exporter when non-nil.
- `Sampler` (`sdktrace.Sampler`, default from the environment): Replaces the
  sampler chosen by the environment when non-nil. See [Sampler](#sampler).

### Validation

`Initialize` validates `Config` before it creates anything. It collects every
failure, joins them with `errors.Join`, and returns them wrapped as
`invalid configuration: ...`. No provider is created and no global is changed.

Two rules apply:

- `ServiceName` is empty and `OTEL_SERVICE_NAME` is empty. The error text is
  `ServiceName is required unless OTEL_SERVICE_NAME is set`.
- `LogLevel` is not accepted by `zerolog.ParseLevel`. The error text is
  `invalid LogLevel "<value>": ...`.

Nothing else is validated:

- `OTEL_SERVICE_NAME` is checked only for being non-empty. The SDK trims
  whitespace when it builds the resource, so a value of only spaces passes
  validation but sets no service name.
- `MetricsAddr` is not parsed. A bad or busy address fails later with
  `failed to setup metrics: failed to listen on metrics address "<addr>": ...`.
- `MetricsPath` is not checked. A path without a leading slash, such as
  `"metrics"`, makes `Initialize` panic while registering the handler
  (`host/path missing /`). Always start it with `/`.
- `MetricsPath` has no effect when `MetricsAddr` is empty.

### Field details

#### ServiceName, ServiceVersion, Environment

Written to the shared resource, and read back from the resource for the log
fields, so the logger and the telemetry agree. See
[Precedence](#precedence) for how the environment overrides them, and
[[Log-Fields-and-Resource-Attributes]] for where each lands.

#### LogLevel

Accepted values, compared without regard to case: `trace`, `debug`, `info`,
`warn`, `error`, `fatal`, `panic`, `disabled`. `zerolog.ParseLevel` also
accepts an integer from -128 to 127. An empty string becomes `info`.

The level applies to the returned logger only. `Initialize` does not change
zerolog's global level. At `debug` and `trace` (and any numeric level at or
below `debug`), log lines also carry a `caller` field.

#### LogWriter

Receives one JSON object per line. Any `io.Writer` works, such as a
`bytes.Buffer` in tests. A nil value becomes `os.Stdout`.

#### MetricsAddr and MetricsPath

When `MetricsAddr` is set, `Initialize` binds it before returning, so a port
conflict is returned as an error. `":0"` selects a free port; read it back with
`Telemetry.MetricsURL`. The server has a 10 second read header timeout and its
own Prometheus registry, which also holds the Go runtime and process
collectors.

#### Tracing

When false, no tracer provider exists, `Telemetry.TracerProvider` is nil, and
`Initialize` registers neither the global tracer provider nor the propagator.
`TraceExporter` and `Sampler` are ignored.

#### TraceExporter

Any `sdktrace.SpanExporter`. The default is the OTLP gRPC exporter created with
`otlptracegrpc.New`, configured by the
[OTLP exporter variables](#otlp-exporter-variables). Spans reach the exporter
through a batch span processor. When `TraceExporter` is set, the
`OTEL_EXPORTER_OTLP_*` variables have no effect.

#### Sampler

The sampler is chosen in this order:

1. `Config.Sampler`, when non-nil. `OTEL_TRACES_SAMPLER` and
   `OTEL_TRACES_SAMPLER_ARG` are ignored.
2. The sampler named by `OTEL_TRACES_SAMPLER`, when set and recognized.
3. `ParentBased(AlwaysSample)`, the SDK default.

See [[Sampling-Traces]] for guidance.

## Environment variables

otelx reads `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES` itself, through
the SDK's resource detector, and relies on the SDK for the rest. Variables for
the exporter apply only when `Config.Tracing` is true and
`Config.TraceExporter` is nil.

### Resource variables

- `OTEL_SERVICE_NAME`: Sets `service.name`. Satisfies the `ServiceName`
  requirement.
- `OTEL_RESOURCE_ATTRIBUTES`: Comma-separated `key=value` pairs added to the
  resource.

### Sampler variables

- `OTEL_TRACES_SAMPLER`: Sampler name, compared without regard to case.
- `OTEL_TRACES_SAMPLER_ARG`: Ratio for the two ratio samplers, a number from
  0.0 to 1.0.

Recognized `OTEL_TRACES_SAMPLER` values:

- `always_on`: `AlwaysSample()`
- `always_off`: `NeverSample()`
- `traceidratio`: `TraceIDRatioBased(arg)`
- `parentbased_always_on`: `ParentBased(AlwaysSample())`
- `parentbased_always_off`: `ParentBased(NeverSample())`
- `parentbased_traceidratio`: `ParentBased(TraceIDRatioBased(arg))`

Details from the SDK:

- A ratio sampler without `OTEL_TRACES_SAMPLER_ARG` uses a ratio of 1.0.
- An argument that does not parse, or lies outside 0.0 to 1.0, is reported
  through the OpenTelemetry error handler and the ratio falls back to 1.0.
- An unrecognized sampler name is reported through the error handler and the
  default sampler stays in place.
- `OTEL_TRACES_SAMPLER_ARG` is ignored by the other samplers.

### OTLP exporter variables

These are read by the OTLP gRPC trace exporter (`otlptracegrpc` v1.47.0).
Each has a general form and a per-signal form. The per-signal form, with
`TRACES` in the name, overrides the general one.

- `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`:
  Collector address. Default `https://localhost:4317`, which uses
  TLS. An `http://` scheme turns TLS off.
- `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_TRACES_HEADERS`: Headers
  sent with every export, as `key=value` pairs separated by commas.
- `OTEL_EXPORTER_OTLP_INSECURE`, `OTEL_EXPORTER_OTLP_TRACES_INSECURE`: `true`
  turns TLS off.
- `OTEL_EXPORTER_OTLP_TIMEOUT`, `OTEL_EXPORTER_OTLP_TRACES_TIMEOUT`: Export
  timeout in milliseconds, such as `10000`. Default 10 seconds (`10000`). A
  value with a unit, such as `10s`, is rejected and the default stays.
- `OTEL_EXPORTER_OTLP_COMPRESSION`, `OTEL_EXPORTER_OTLP_TRACES_COMPRESSION`:
  `gzip` enables compression. Any other value means none.
- `OTEL_EXPORTER_OTLP_CERTIFICATE`, `OTEL_EXPORTER_OTLP_TRACES_CERTIFICATE`:
  Path to a certificate authority file used to verify the collector.
- `OTEL_EXPORTER_OTLP_CLIENT_CERTIFICATE`,
  `OTEL_EXPORTER_OTLP_TRACES_CLIENT_CERTIFICATE`: Path to the client
  certificate for mutual TLS.
- `OTEL_EXPORTER_OTLP_CLIENT_KEY`, `OTEL_EXPORTER_OTLP_TRACES_CLIENT_KEY`:
  Path to the client key for mutual TLS.

For setup, see [[Collector-and-Prometheus-Setup]]. otelx always creates the
gRPC exporter; to use another transport, pass your own `TraceExporter`.

`OTEL_EXPORTER_OTLP_PROTOCOL` and `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL` have no
effect; otelx always uses gRPC. For HTTP, pass an `otlptracehttp` exporter as
`TraceExporter`.

### Other SDK variables

The SDK also reads these, and applies them to otelx's batch span processor and
tracer provider. They are listed here by name only; see the OpenTelemetry SDK
documentation for their meaning.

- Batch span processor: `OTEL_BSP_SCHEDULE_DELAY`, `OTEL_BSP_EXPORT_TIMEOUT`,
  `OTEL_BSP_MAX_QUEUE_SIZE` and `OTEL_BSP_MAX_EXPORT_BATCH_SIZE`.
- Span limits: `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT`,
  `OTEL_SPAN_EVENT_COUNT_LIMIT`, `OTEL_SPAN_LINK_COUNT_LIMIT` and
  `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT`.

## Precedence

Highest first.

- `service.name`: 1. `OTEL_SERVICE_NAME`. 2. `service.name` in
  `OTEL_RESOURCE_ATTRIBUTES`. 3. `Config.ServiceName`.
- `service.version`: 1. `service.version` in `OTEL_RESOURCE_ATTRIBUTES`.
  2. `Config.ServiceVersion`.
- `deployment.environment.name`: 1. `deployment.environment.name` in
  `OTEL_RESOURCE_ATTRIBUTES`. 2. `Config.Environment`.
- Sampler: 1. `Config.Sampler`. 2. `OTEL_TRACES_SAMPLER`.
  3. `ParentBased(AlwaysSample)`.
- Trace exporter: 1. `Config.TraceExporter`. 2. The OTLP gRPC exporter,
  configured by `OTEL_EXPORTER_OTLP_*`.
- Exporter endpoint, headers and TLS: 1. `OTEL_EXPORTER_OTLP_TRACES_*`.
  2. `OTEL_EXPORTER_OTLP_*`. 3. Exporter defaults.

The `service`, `version` and `environment` log fields read the resource, so
they follow the same order. Tests that cover this are
`TestNewResource_EnvironmentOverridesConfig` in `src/resource_test.go` and
`TestLogging_ServiceNameFromEnvironment` in `src/logging_test.go`.

A value in `Config` that the environment overrides is not an error: the
environment wins silently.

## What is not configurable

`Config` has no field for the exporter endpoint, headers, TLS or timeout, for
the propagator (W3C Trace Context and Baggage, fixed), or for the metrics
reader. Use the variables above, or supply your own `TraceExporter`.

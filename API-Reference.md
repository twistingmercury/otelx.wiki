# API Reference

Every exported symbol of the two otelx modules, with signatures copied from
the source. For settings, see [[Configuration]]. For the fields the loggers
write, see [[Log-Fields-and-Resource-Attributes]].

- Core module: `github.com/twistingmercury/otelx/src/v2`, package `otelx`.
- Gin middleware module:
  `github.com/twistingmercury/otelx/src/middleware/gin/v2`, package `gin`.
  Import it with an alias such as `ginmw` to avoid a clash with Gin itself.

## Core module

### Initialize

```go
func Initialize(ctx context.Context, cfg Config) (*Telemetry, error)
```

Creates the logger, and the meter and tracer providers that `cfg` enables, and
registers the providers as the OpenTelemetry globals.

- Returns `invalid configuration: ...` when `cfg` fails validation, and
  `failed to create resource`, `failed to setup tracing` or
  `failed to setup metrics` (each wrapping the cause) for later failures. See
  [[Configuration]].
- If metrics setup fails after the tracer provider was created, the tracer
  provider is shut down before the error is returned.
- Sets the globals only after every step succeeded: `otel.SetTracerProvider`
  and `otel.SetTextMapPropagator` when tracing is on, `otel.SetMeterProvider`
  when metrics are on.
- Does not change zerolog's global level, use the default Prometheus registry,
  or set a global logger.
- Safe to call more than once. The globals follow the latest call.

### Config

```go
type Config struct {
    ServiceName    string
    ServiceVersion string
    Environment    string
    LogLevel       string
    LogWriter      io.Writer
    MetricsAddr    string
    MetricsPath    string
    Tracing        bool
    TraceExporter  sdktrace.SpanExporter
    Sampler        sdktrace.Sampler
}
```

Field types, defaults and validation are in [[Configuration]].

### Telemetry

```go
type Telemetry struct {
    Logger         zerolog.Logger
    MeterProvider  *sdkmetric.MeterProvider
    TracerProvider *sdktrace.TracerProvider
    // unexported fields
}
```

Here `sdkmetric` is `go.opentelemetry.io/otel/sdk/metric` and `sdktrace` is
`go.opentelemetry.io/otel/sdk/trace`.

- `Logger`: Always set. JSON, tagged with the service identity.
- `MeterProvider`: Nil when `Config.MetricsAddr` is empty.
- `TracerProvider`: Nil when `Config.Tracing` is false.

### Telemetry.Shutdown

```go
func (t *Telemetry) Shutdown(ctx context.Context) error
```

Flushes and stops the tracer provider, the meter provider and the metrics
server, skipping any that are nil. It attempts all three even if one fails and
returns every failure joined with `errors.Join`, each prefixed with
`tracer provider shutdown`, `meter provider shutdown` or
`metrics server shutdown`. It does not reset the globals.

### Telemetry.MetricsURL

```go
func (t *Telemetry) MetricsURL() string
```

Returns the URL the metrics are served on, such as
`http://localhost:9090/metrics`, or `""` when metrics are disabled. The host is
the one the server listens on; when it listens on every interface, the host is
`localhost`. With `MetricsAddr: ":0"` the URL carries the port the operating
system chose.

### LoggerWithSpan

```go
func LoggerWithSpan(logger zerolog.Logger, ctx context.Context) zerolog.Logger
```

Returns a copy of `logger` with `trace_id` and `span_id` fields taken from the
span in `ctx`. Returns `logger` unchanged when `ctx` has no valid span. The
span need not be sampled.

## Gin module

### LoggingMiddleware

```go
func LoggingMiddleware(tel *otelx.Telemetry, opts ...Option) gin.HandlerFunc
```

Stores a trace-correlated logger on the Gin context before the handlers run,
and writes one `request completed` line after they return. The level is
`error` for status 500 and above, `warn` for 400 to 499, and otherwise the
level set by `WithLogLevel` (`info` by default). Paths from `WithSkipPaths`
get no line. A panic that unwinds through the middleware also skips the line.

The middleware reads the span already on the request context and does not
create one.

### CorrelationMiddleware

```go
func CorrelationMiddleware(tel *otelx.Telemetry) gin.HandlerFunc
```

Stores the trace-correlated logger on the Gin context and writes nothing.

### Logger

```go
func Logger(c *gin.Context, tel *otelx.Telemetry) zerolog.Logger
```

Returns the logger stored by the middleware. When none is stored, it returns
`otelx.LoggerWithSpan(tel.Logger, c.Request.Context())`, and when `tel` is nil
as well it returns `zerolog.Nop()`. It never panics.

### MustLogger

```go
func MustLogger(c *gin.Context) zerolog.Logger
```

Returns the logger stored by the middleware. Panics when the context holds no
logger, or a value that is not a `zerolog.Logger`.

### Option

```go
type Option func(*config)
```

The type of the options below. `config` is unexported, so create values only
through the `With...` functions. Options configure `LoggingMiddleware` only;
`CorrelationMiddleware` takes none.

### WithSkipPaths

```go
func WithSkipPaths(paths ...string) Option
```

Suppresses the request line for requests whose URL path equals one of `paths`
exactly. The logger is still stored and the handler still runs. Repeated calls
add to the set.

### WithLogLevel

```go
func WithLogLevel(level zerolog.Level) Option
```

Sets the level of the request line for responses below status 400. Default
`zerolog.InfoLevel`. Status 400 and above ignore it.

### WithRequestHeaders

```go
func WithRequestHeaders(headers ...string) Option
```

Adds each named request header to the line, when present and non-empty, under
the name lower-cased with hyphens replaced by underscores. Repeated calls add
to the list.

### WithCustomFields

```go
func WithCustomFields(fn func(*gin.Context) map[string]interface{}) Option
```

Calls `fn` after the handlers return and adds each key and value to the line
with `Interface`. A later call replaces an earlier one.

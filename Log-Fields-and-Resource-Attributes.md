# Log Fields and Resource Attributes

Every field the otelx logger and the Gin middleware write, and every resource
attribute otelx sets. For how the logger is built, see [[How-it-works]]; for
the settings behind these values, see [[Configuration]].

## Logger fields

Every line written by `Telemetry.Logger`, in `src/logging.go`. The names
`time`, `level`, `message` and `caller` are zerolog's defaults.

- `time` (string): The time of the event, in RFC 3339 format, from
  `Timestamp()`. Never omitted.
- `level` (string): The level of the event. Never omitted.
- `message` (string): The text passed to `Msg`. Omitted when the event has no
  message.
- `service` (string): Resource attribute `service.name`. Omitted when the
  resource has no `service.name`.
- `version` (string): Resource attribute `service.version`. Omitted when the
  resource has none, which means `Config.ServiceVersion` is empty and the
  environment does not set it.
- `environment` (string): Resource attribute `deployment.environment.name`.
  Omitted when the resource has none, which means `Config.Environment` is
  empty and the environment does not set it.
- `caller` (string): Source file and line of the log call. Omitted when the
  logger level is above `debug`.

`service`, `version` and `environment` read the resource, so values from
`OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES` appear in them.

## Trace fields

Added by `LoggerWithSpan`, in `src/logging.go`, and by the Gin middleware
through it.

- `trace_id` (string): Trace ID of the span in the context, 32 hex characters.
  Omitted when the context has no valid span.
- `span_id` (string): Span ID of the span in the context, 16 hex characters.
  Omitted when the context has no valid span.

Both are present or both are absent. They do not depend on the sampling
decision: a span that is not sampled still gives IDs.

## Gin request line

Written by `LoggingMiddleware`, in `src/middleware/gin/middleware.go`, with the
message `request completed`, in addition to the logger and trace fields above.
Fields appear in the order listed.

- `method` (string): `c.Request.Method`. Never omitted.
- `path` (string): `c.Request.URL.Path`, without the query string. Never
  omitted.
- `status` (int): `c.Writer.Status()`. Never omitted.
- `latency_ms` (float): Time from the middleware starting until the handlers
  return, in milliseconds. Never omitted.
- `client_ip` (string): `c.ClientIP()`. Never omitted.
- Header fields (string): One per name given to `WithRequestHeaders`, holding
  the header value under the lower-cased name with hyphens replaced by
  underscores, so `X-Request-ID` becomes `x_request_id`. Omitted when the
  header is absent or empty.
- Custom fields (any): The map returned by the `WithCustomFields` function,
  written with `Interface`. Omitted when no function is set.
- `error` (string): `c.Errors.String()`. Omitted when `c.Errors` is empty.
- `bytes` (int): `c.Writer.Size()`, the response body size. Never omitted.

Notes:

- The line's level is `error` for status 500 and above, `warn` for 400 to 499,
  and otherwise the `WithLogLevel` level, `info` by default.
- The query string is never logged.
- Custom fields are written after the header fields. A custom key that repeats
  a standard name appears twice in the JSON line.
- Handler logs obtained from `Logger` or `MustLogger` carry the logger and
  trace fields only.

## Resource attributes

Set on the one resource shared by the tracer provider and the meter provider,
in `src/resource.go`. They are attached to every exported span and appear on
metrics as resource attributes. The schema URL is the OpenTelemetry semantic
conventions schema of `semconv/v1.43.0`.

- `service.name`: `Config.ServiceName`, overridden by
  `OTEL_RESOURCE_ATTRIBUTES` and `OTEL_SERVICE_NAME`. Omitted when empty in
  `Config` and not set in the environment, a case `Initialize` rejects. It is
  also omitted when `OTEL_SERVICE_NAME` is only whitespace and
  `Config.ServiceName` is empty, which validation does not catch.
- `service.version`: `Config.ServiceVersion`, overridden by
  `OTEL_RESOURCE_ATTRIBUTES`. Omitted when empty in `Config` and not set in
  the environment.
- `deployment.environment.name`: `Config.Environment`, overridden by
  `OTEL_RESOURCE_ATTRIBUTES`. Omitted when empty in `Config` and not set in
  the environment.
- `host.name`: `os.Hostname()`. Never omitted; if the lookup fails, the value
  is empty.
- `process.pid`: `os.Getpid()`. Never omitted.
- `telemetry.sdk.name`, `telemetry.sdk.language` and `telemetry.sdk.version`:
  Set by the OpenTelemetry SDK through `resource.WithTelemetrySDK`. Never
  omitted.
- Any other key: Taken from `OTEL_RESOURCE_ATTRIBUTES`, a comma-separated list
  of `key=value` pairs. Present only when that variable names it.

Precedence between `Config` and the environment is in the Precedence section
of [[Configuration]].

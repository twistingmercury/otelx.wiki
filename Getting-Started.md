# Getting started

This guide takes you from an empty module to a service that logs JSON, records
a span and a counter, and serves Prometheus metrics. For why otelx exists, see
[[Why-otelx]].

## Goal

Make one call to `otelx.Initialize` and use the standard OpenTelemetry API
from then on.

Install the library. Services that use Gin also install the middleware, which
is a separate module (see [[Gin-Middleware]]):

```bash
go get github.com/twistingmercury/otelx/src/v2
go get github.com/twistingmercury/otelx/src/middleware/gin/v2
```

## Minimal working snippet

This program starts telemetry, creates a span and a counter, writes a log
line, fetches its own metrics endpoint and shuts down. `MetricsAddr: ":0"`
lets the operating system pick a free port, and `MetricsURL` reports which one.
Use a fixed address such as `":9090"` in a real service.

```go
package main

import (
    "context"
    "io"
    "log"
    "net/http"

    otelx "github.com/twistingmercury/otelx/src/v2"
    "go.opentelemetry.io/otel"
)

func main() {
    ctx := context.Background()

    tel, err := otelx.Initialize(ctx, otelx.Config{
        ServiceName: "getting-started",
        Tracing:     true,
        MetricsAddr: ":0",
    })
    if err != nil {
        log.Fatal(err)
    }
    defer tel.Shutdown(ctx)

    ctx, span := otel.Tracer("getting-started").Start(ctx, "say-hello")
    defer span.End()

    counter, err := otel.Meter("getting-started").Int64Counter("hello")
    if err != nil {
        log.Fatal(err)
    }
    counter.Add(ctx, 1)

    logger := otelx.LoggerWithSpan(tel.Logger, ctx)
    logger.Info().Msg("hello from otelx")

    resp, err := http.Get(tel.MetricsURL())
    if err != nil {
        log.Fatal(err)
    }
    defer resp.Body.Close()

    body, err := io.ReadAll(resp.Body)
    if err != nil {
        log.Fatal(err)
    }
    log.Printf("%s", body)
}
```

`Initialize` registers the tracer and meter providers globally, so
`otel.Tracer` and `otel.Meter` work without passing `tel` around. `defer
tel.Shutdown(ctx)` flushes pending spans and metrics and stops the metrics
server. [[How-it-works]] explains each step.

## What to expect

- **A JSON log line** on standard output, with the service name and the IDs of
  the span that was active:

  ```json
  {
    "level": "info",
    "service": "getting-started",
    "trace_id": "ee33b7c763b8780354bbfb51d6271daf",
    "span_id": "cb625beb2857ac50",
    "time": "2026-10-15T14:51:22-05:00",
    "message": "hello from otelx"
  }
  ```

  The program prints it on one line; it is wrapped here for reading.

  The IDs and time differ on every run. The `trace_id` and `span_id` fields
  appear because the logger came from `LoggerWithSpan`; see
  [[Correlating-Logs-and-Traces]].
- **Prometheus text** from `tel.MetricsURL()`, printed by the program. It holds
  Go runtime and process metrics, a `target_info` line that carries the
  service name, and your counter. The OpenTelemetry Prometheus exporter adds a
  `_total` suffix to counters, so `hello` appears as `hello_total`:

  ```text
  hello_total{otel_scope_name="getting-started",...} 1
  ```

- **An export error when no collector is running.** Tracing is on, and spans go
  to `https://localhost:4317` by default. With nothing listening there, the
  program prints a `traces export` error, a few seconds after the last line,
  while `Shutdown` tries to flush the span. Metrics and logs are not affected.
  To see the span, run a collector as described in
  [[Collector-and-Prometheus-Setup]].

## Common pitfalls

- **`TracerProvider` is nil when `Tracing` is false.** `Tracing` defaults to
  `false`, so a `Config` without it leaves `tel.TracerProvider` nil. Code that
  calls methods on it, such as `tel.TracerProvider.ForceFlush`, panics. The
  global `otel.Tracer` is safe either way, but it returns a no-op tracer
  unless some earlier call registered a provider.
- **`MeterProvider` is nil when `MetricsAddr` is empty.** Metrics are on only
  when `MetricsAddr` is set. Without it there is no meter provider and no
  metrics server, and `tel.MetricsURL()` has nothing to report.
- **`ServiceName` is required.** Set `Config.ServiceName`, or set
  `OTEL_SERVICE_NAME` instead. See [[Configuration]].
- **The port is bound before `Initialize` returns.** A port that is already in
  use comes back as an error from `Initialize`, not as a later failure.
- **`defer tel.Shutdown(ctx)` ignores its error.** `Shutdown` returns every
  failure joined together. In a service, log the result so a failed flush is
  visible.

## Next steps

- [[Collector-and-Prometheus-Setup]] connects the service to a collector and a
  Prometheus server.
- [[Sampling-Traces]] controls how many traces are kept.
- [[Configuration]] lists every setting.

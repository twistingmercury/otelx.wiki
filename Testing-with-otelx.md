# Testing with otelx

This guide shows how to test code that uses otelx without a collector, a fixed
port or a terminal full of JSON. Three `Config` fields do the work:
`TraceExporter`, `LogWriter` and `MetricsAddr`. It builds on
[[Getting-Started]].

## Goal

In a test, run the real `otelx.Initialize` and then assert on what your code
emitted:

- spans, by replacing the exporter with an in-memory one
- log lines, by replacing the writer with a buffer
- metrics, by binding to a free port and reading the endpoint

## Minimal working snippet

This program does what a test would, outside `testing` so it runs on its own.
It captures a span and a log line and reads the metrics endpoint.

```go
package main

import (
    "bytes"
    "context"
    "fmt"
    "io"
    "log"
    "net/http"
    "strings"

    otelx "github.com/twistingmercury/otelx/src/v2"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/sdk/trace/tracetest"
)

func main() {
    ctx := context.Background()

    exporter := tracetest.NewInMemoryExporter()
    var logs bytes.Buffer

    tel, err := otelx.Initialize(ctx, otelx.Config{
        ServiceName:   "testing-demo",
        Tracing:       true,
        TraceExporter: exporter,
        LogWriter:     &logs,
        MetricsAddr:   ":0",
    })
    if err != nil {
        log.Fatal(err)
    }
    defer tel.Shutdown(ctx)

    spanCtx, span := otel.Tracer("testing-demo").Start(ctx, "work")
    counter, err := otel.Meter("testing-demo").Int64Counter("jobs")
    if err != nil {
        log.Fatal(err)
    }
    counter.Add(spanCtx, 1)
    logger := otelx.LoggerWithSpan(tel.Logger, spanCtx)
    logger.Info().Msg("did the work")
    span.End()

    // The batch processor holds spans back; flush before reading them.
    if err := tel.TracerProvider.ForceFlush(ctx); err != nil {
        log.Fatal(err)
    }
    fmt.Println("spans:", len(exporter.GetSpans()), exporter.GetSpans()[0].Name)
    fmt.Print("log: ", logs.String())

    resp, err := http.Get(tel.MetricsURL())
    if err != nil {
        log.Fatal(err)
    }
    defer resp.Body.Close()

    body, err := io.ReadAll(resp.Body)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println("metric present:", strings.Contains(string(body), "jobs_total"))
}
```

## What to expect

Output like this, with different IDs and times (the log line is one line in
real output):

```text
spans: 1 work
log: {"level":"info","service":"testing-demo","trace_id":"...",
  "span_id":"...","time":"...","message":"did the work"}
metric present: true
```

No export error appears: with `TraceExporter` set, nothing dials a collector.

### In-memory exporter

`Config.TraceExporter` replaces the default OTLP gRPC exporter with any
OpenTelemetry SDK `SpanExporter`. `tracetest.NewInMemoryExporter()`, from
`go.opentelemetry.io/otel/sdk/trace/tracetest`, keeps spans in memory, and its
`GetSpans()` returns them with names, attributes, parents and the resource.
Set `Tracing: true` as well; the exporter is ignored when tracing is off.

Spans reach the exporter through a batch processor, so they are not there the
moment `span.End()` returns. Call `tel.TracerProvider.ForceFlush(ctx)` before
reading them, as otelx's own tests do.

### Log buffer

`Config.LogWriter` is any `io.Writer` and defaults to standard output. A
`bytes.Buffer` is enough for a single goroutine. If handlers log
concurrently, use a writer that locks, such as a small struct wrapping a
`bytes.Buffer` and a `sync.Mutex`; the race detector will flag a bare buffer.
Each line is one JSON object, so splitting the output on newlines and calling
`json.Unmarshal` on each line gives you maps to assert on.

otelx's own tests use a helper of this kind, `LogCapture`, but it lives in an
`internal` package and cannot be imported from your module. Copy the idea, not
the import.

To silence logs in a test without capturing them, pass `io.Discard`.

### A free port for metrics

`MetricsAddr: ":0"` makes the operating system pick a free port, so parallel
tests and busy machines do not collide. `Initialize` binds the port before it
returns, and `tel.MetricsURL()` returns the full address including the path,
for example `http://localhost:41873/metrics`. The host is `localhost` when the
address listens on every interface. `MetricsURL()` returns an empty string
when `MetricsAddr` is empty.

Because the listener exists before `Initialize` returns, the endpoint is ready
to read at once; there is no need to poll for it.

## Common pitfalls

- **Reading spans without flushing.** An empty `GetSpans()` right after
  `span.End()` is usually the batch processor, not a bug. Flush first.
- **Forgetting `Tracing: true`.** `TraceExporter` alone leaves
  `tel.TracerProvider` nil.
- **Global state between tests.** `Initialize` registers the tracer and meter
  providers globally, so each test that calls it replaces the previous
  registration. Shut down with `t.Cleanup` and avoid `t.Parallel` in tests
  that rely on the global `otel.Tracer`, or pass `tel.TracerProvider` to the
  code under test.
- **A fixed metrics port.** `":9090"` fails with an address-in-use error from
  `Initialize` when a second test or a running service holds it. Use `":0"`.
- **Counter names.** The Prometheus exporter adds `_total` to counters, so
  assert on `jobs_total`, not `jobs`. See [[Collector-and-Prometheus-Setup]].
- **Testing Gin handlers.** Pass a `Telemetry` built this way to
  `LoggingMiddleware` and drive the engine with `httptest`; see
  [[Gin-Middleware]].

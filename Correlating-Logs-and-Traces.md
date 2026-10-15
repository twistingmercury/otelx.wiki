# Correlating logs and traces

This guide shows how to put the active trace and span IDs on a log line, so a
log backend can take you from a log line to its trace and back. It builds on
[[Getting-Started]].

## Goal

Every log line written while a span is active carries `trace_id` and
`span_id`. otelx gives you one function for this, `otelx.LoggerWithSpan`:

```go
func LoggerWithSpan(logger zerolog.Logger, ctx context.Context) zerolog.Logger
```

It reads the span from `ctx` and returns a copy of `logger` with the two
fields added. The logger you pass in is not modified.

## Minimal working snippet

This program logs once with a `ctx` that has no span, starts a span, and logs
again with the span's context. `Tracing` is on so the span is real; with no
collector running, the exporter reports an error at shutdown (see
[[Getting-Started]]).

```go
package main

import (
    "context"
    "log"

    otelx "github.com/twistingmercury/otelx/src/v2"
    "go.opentelemetry.io/otel"
)

func main() {
    ctx := context.Background()

    tel, err := otelx.Initialize(ctx, otelx.Config{
        ServiceName: "correlation-demo",
        Tracing:     true,
    })
    if err != nil {
        log.Fatal(err)
    }
    defer tel.Shutdown(ctx)

    // No span in ctx yet, so the logger comes back unchanged.
    plain := otelx.LoggerWithSpan(tel.Logger, ctx)
    plain.Info().Msg("before the span")

    spanCtx, span := otel.Tracer("correlation-demo").Start(ctx, "handle-order")
    defer span.End()

    // A span is active, so trace_id and span_id are added.
    traced := otelx.LoggerWithSpan(tel.Logger, spanCtx)
    traced.Info().Msg("inside the span")
}
```

`LoggerWithSpan` returns a `zerolog.Logger` value. Zerolog's level methods
have pointer receivers, so assign the result to a variable before calling
`Info()`; chaining `otelx.LoggerWithSpan(...).Info()` does not compile.

## What to expect

Two JSON lines on standard output, wrapped here for reading. The IDs and
times differ on every run:

```json
{
  "level": "info",
  "service": "correlation-demo",
  "time": "2026-10-15T14:54:19-05:00",
  "message": "before the span"
}
{
  "level": "info",
  "service": "correlation-demo",
  "trace_id": "59844673775801d106d3498c292750ea",
  "span_id": "70fc77757d61e16b",
  "time": "2026-10-15T14:54:19-05:00",
  "message": "inside the span"
}
```

- **With no active span, the logger emits no `trace_id` or `span_id` at all.**
  This was run with `context.Background()`: the first line has the usual
  fields (`level`, `service`, `time`, `message`) and nothing else. There is
  no error, no empty string and no all-zero ID. `LoggerWithSpan` returns the
  logger unchanged when the span in `ctx` is not valid.
- **With an active span, both fields are 32 and 16 hex characters** and match
  the span's IDs as exported. The remaining fields are the same as on any
  otelx logger; see [[Log-Fields-and-Resource-Attributes]].

## Joining logs to traces in a backend

The IDs are the same ones the trace carries, in the same hex form, so the join
is an equality match:

1. Ship the JSON log lines to your log backend and parse them as JSON, so
   `trace_id` and `span_id` become searchable fields.
2. Configure the backend's trace link, if it has one, to take the value of
   `trace_id` and open the trace with that ID in your trace backend.
3. Going the other way, copy a trace's ID from the trace view and filter logs
   on `trace_id`.

How a backend names this setting differs per product; check its documentation
for derived fields or trace links. A log line has the ID only when the logger
was built from a context that held the span, so correlation is only as
complete as your use of `LoggerWithSpan`.

## Common pitfalls

- **Passing the wrong context.** Use the `ctx` returned by `Start`, not the
  one you passed in. The original context has no span.
- **Logging with `tel.Logger` directly.** It never has trace fields. Build a
  per-request or per-operation logger with `LoggerWithSpan` and pass it down.
- **Expecting fields when no span exists.** Code that runs before a span
  starts, or in a request that was not traced, logs without the IDs, as shown
  above. Do not write queries that assume they are always present.
- **Sampling.** A span that is not sampled still has valid IDs, so its log
  lines carry them even though the backend never receives the trace. See
  [[Sampling-Traces]].
- **Gin handlers.** The Gin middleware builds this logger for you; see
  [[Gin-Middleware]].

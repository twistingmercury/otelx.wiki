# Graceful shutdown

This guide makes a long-running service flush its telemetry when a deploy or
`docker stop` ends it. For what `Shutdown` does, see [[API-Reference]].

## Goal

Spans and metrics that are still in memory when the process stops reach the
collector. `defer tel.Shutdown(ctx)` in `main`, as in [[Getting-Started]], is
enough for a program that returns on its own. It is not enough for a service
that a signal stops. Go's default action for SIGTERM and SIGINT is to end the
process at once, so deferred functions never run, `Shutdown` never runs, and
spans still waiting in the batch span processor are lost. SIGTERM is what
`docker stop` and Kubernetes send.

The fix is to catch the signal, stop taking work, and call `Shutdown` yourself
before `main` returns.

## Minimal working snippet

```go
package main

import (
    "context"
    "errors"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"

    otelx "github.com/twistingmercury/otelx/src/v2"
    "go.opentelemetry.io/otel"
)

func main() {
    ctx, stop := signal.NotifyContext(context.Background(),
        os.Interrupt, syscall.SIGTERM)
    defer stop()

    tel, err := otelx.Initialize(ctx, otelx.Config{
        ServiceName: "graceful",
        Tracing:     true,
        MetricsAddr: ":9090",
    })
    if err != nil {
        log.Fatal(err)
    }

    mux := http.NewServeMux()
    mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        _, span := otel.Tracer("graceful").Start(r.Context(), "handle")
        defer span.End()

        w.Write([]byte("hello\n"))
    })
    srv := &http.Server{Addr: ":8080", Handler: mux}

    go func() {
        if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
            tel.Logger.Error().Err(err).Msg("http server failed")
            stop()
        }
    }()

    <-ctx.Done()
    tel.Logger.Info().Msg("shutting down")

    // ctx is cancelled now, so give the shutdown work a fresh deadline.
    shutdownCtx, cancel := context.WithTimeout(context.Background(),
        20*time.Second)
    defer cancel()

    if err := srv.Shutdown(shutdownCtx); err != nil {
        tel.Logger.Error().Err(err).Msg("http shutdown failed")
    }
    if err := tel.Shutdown(shutdownCtx); err != nil {
        tel.Logger.Error().Err(err).Msg("telemetry shutdown failed")
    }
    tel.Logger.Info().Msg("shutdown complete")
}
```

`signal.NotifyContext` returns a context that is cancelled on the first
SIGINT or SIGTERM, which turns the signal into a value the program can wait
on. After `<-ctx.Done()` the program stops the HTTP server first, then
telemetry, and uses a new context with its own deadline for both. Set
`OTEL_EXPORTER_OTLP_ENDPOINT` to your collector as described in
[[Collector-and-Prometheus-Setup]].

## What to expect

These results come from running the program as a real process, sending it
`kill -TERM` and reading its exit code.

- **With a collector running**, the process logs `shutting down`, then
  `shutdown complete`, and exits with code 0 in about a tenth of a second. A
  span created by a request just before the signal reaches the collector
  during `Shutdown`, well before the batch processor's own timer would have
  sent it:

  ```text
  {"level":"info","service":"graceful","time":"...",
   "message":"shutting down"}
  {"level":"info","service":"graceful","time":"...",
   "message":"shutdown complete"}
  ```

  A test receiver on port 4317 printed `received span "handle"` at the same
  second.
- **With no collector listening**, `Shutdown` waits for the exporter to give
  up. It took about 10 seconds here, and the exit code was still 0. The
  failure shows up as a `traces export` line from the OpenTelemetry error
  handler, between the two log lines above:

  ```text
  traces export: exporter export timeout: rpc error: code = Unavailable desc =
  connection error: desc = "transport: Error while dialing: dial tcp
  127.0.0.1:4317: connect: connection refused"
  ```

  The program prints it on one line; it is wrapped here for reading. `Shutdown`
  returned no error in this run, so the program's own `telemetry shutdown
  failed` line did not appear. The spans in that batch are lost.
- **Without signal handling**, the same program stopped by `docker stop` ends
  with exit code 143 and prints no shutdown line.

## Common pitfalls

- **`defer` does not run on a signal.** A deferred call runs when `main`
  returns, not when the process is killed. Waiting on the signal context and
  calling `Shutdown` before `main` returns is what makes it run.
- **Reusing the signal context for `Shutdown`.** That context is already
  cancelled when the program wakes up, so every export fails at once and
  nothing is flushed. Build a new one from `context.Background()` with
  `context.WithTimeout`.
- **No timeout on that context.** With an unreachable collector, `Shutdown`
  blocks until the exporter times out, about 10 seconds in the run above. The
  deadline bounds the wait. Without one a stuck collector can hold the process
  until something kills it.
- **Stopping telemetry before the HTTP server.** Requests still in flight
  finish their spans after `Shutdown` has run, and those spans are dropped.
  Call `srv.Shutdown` first, so handlers finish and end their spans, then
  `tel.Shutdown`.
- **A grace period shorter than your timeout.** The orchestrator sends SIGKILL
  when its grace period ends, and nothing in the process can catch that. In
  Kubernetes, keep `terminationGracePeriodSeconds` longer than your shutdown
  timeout. `docker stop` waits 10 seconds by default; raise it with `docker
  stop --time` or in the Compose file if your timeout is longer.
- **Expecting `Shutdown` to stop at the first failure.** It attempts tracing,
  metrics and the metrics server, and joins every failure into the returned
  error, so log the result. See [[API-Reference]].
- **Expecting it to reset the globals.** `Shutdown` does not touch the
  OpenTelemetry globals. After it, `otel.Tracer` still returns tracers from a
  stopped provider, and spans started from them are not exported. Stop
  starting work before you call it. See [[How-it-works]].
- **Testing it.** To assert on spans in a test without a collector, flush with
  `ForceFlush` as described in [[Testing-with-otelx]].

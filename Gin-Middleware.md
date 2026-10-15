# Gin middleware

otelx ships a Gin middleware module that gives every handler a logger tagged
with the request's trace and span IDs, and writes one log line per request. It
is a separate module from the core library:

```bash
go get github.com/twistingmercury/otelx/src/middleware/gin/v2
```

## Goal

Get request logs and handler logs that carry `trace_id` and `span_id`, without
building the logger by hand in every handler (the manual way is in
[[Correlating-Logs-and-Traces]]).

The middleware does **not** create spans. It reads the span that is already on
the request context. Something else must start it, normally `otelgin` from
OpenTelemetry's contrib repository, and it must run before the otelx
middleware. Without a span, the logs are still written, just without the two
ID fields.

## Minimal working snippet

This program wires `otelgin` first, then `LoggingMiddleware`, sends one request
through the engine in-process and prints the request log line. It needs
`go.opentelemetry.io/contrib/instrumentation/github.com/gin-gonic/gin/otelgin`
as well; `go mod tidy` adds it.

```go
package main

import (
    "context"
    "log"
    "net/http"
    "net/http/httptest"

    "github.com/gin-gonic/gin"
    ginmw "github.com/twistingmercury/otelx/src/middleware/gin/v2"
    otelx "github.com/twistingmercury/otelx/src/v2"
    "go.opentelemetry.io/contrib/instrumentation/github.com/gin-gonic/gin/otelgin"
)

func main() {
    ctx := context.Background()

    tel, err := otelx.Initialize(ctx, otelx.Config{
        ServiceName: "gin-demo",
        Tracing:     true,
    })
    if err != nil {
        log.Fatal(err)
    }
    defer tel.Shutdown(ctx)

    gin.SetMode(gin.ReleaseMode)
    engine := gin.New()
    engine.Use(gin.Recovery())
    engine.Use(otelgin.Middleware("gin-demo")) // creates the span
    engine.Use(ginmw.LoggingMiddleware(tel))   // reads the span

    engine.GET("/hello", func(c *gin.Context) {
        logger := ginmw.Logger(c, tel)
        logger.Info().Msg("inside the handler")
        c.String(http.StatusOK, "hello")
    })

    req := httptest.NewRequest(http.MethodGet, "/hello?token=secret", nil)
    engine.ServeHTTP(httptest.NewRecorder(), req)
}
```

For a service that listens on a port, replace the last two statements with
`engine.Run(":8080")`. The repository's
[gingonic-simple](https://github.com/twistingmercury/otelx/tree/main/examples/gingonic-simple)
and
[gingonic-decorator](https://github.com/twistingmercury/otelx/tree/main/examples/gingonic-decorator)
examples are complete services built the same way, with a collector and
Prometheus alongside.

## What the package provides

The module's import path is
`github.com/twistingmercury/otelx/src/middleware/gin/v2`; the package name is
`gin`, so importing it with an alias such as `ginmw` avoids a clash with Gin
itself.

- `LoggingMiddleware(tel, opts...)` (middleware): Stores a trace-correlated
  logger on the Gin context and logs one line when each request completes.
- `CorrelationMiddleware(tel)` (middleware): Stores the logger only. It logs
  nothing itself.
- `Logger(c, tel)` (function): Returns the logger for this request. Safe without
  the middleware.
- `MustLogger(c)` (function): Returns the logger for this request. Panics
  without the middleware.
- `WithSkipPaths(paths...)` (option): Suppresses the request-completed line for
  exact paths.
- `WithLogLevel(level)` (option): Sets the level of the request-completed line.
- `WithRequestHeaders(headers...)` (option): Adds request headers to the line.
- `WithCustomFields(fn)` (option): Adds fields computed from the Gin context.

The options configure `LoggingMiddleware` only. They are values of the exported
`Option` type.

### LoggingMiddleware and CorrelationMiddleware

Both build the logger with `otelx.LoggerWithSpan` from the request context
before the handler runs, and store it on the Gin context. `LoggingMiddleware`
then also logs after the handler returns.

Use `CorrelationMiddleware` when you want correlated handler logs but write
your own request logging, or use another logging middleware.

### Logger and MustLogger

`Logger(c, tel)` returns the stored logger. If the middleware did not run, it
falls back to `otelx.LoggerWithSpan(tel.Logger, c.Request.Context())`, and if
`tel` is nil as well it returns a logger that discards everything. Prefer it
for code that may run with or without the middleware.

`MustLogger(c)` takes no `tel` and has no fallback. Use it only where the
middleware is guaranteed.

## What a request log line contains

`LoggingMiddleware` writes one line, with the message `request completed`,
after the handler returns. On top of the base fields of the otelx logger
(`level`, `service`, `time`, and `version` and `environment` when set) and the
trace fields, it adds:

- `method`: The HTTP method.
- `path`: The URL path, without the query string.
- `status`: The response status code.
- `latency_ms`: Time from the middleware starting to the handlers returning,
  in milliseconds, as a float.
- `client_ip`: The address Gin reports from `c.ClientIP()`.
- `bytes`: The size of the response body.
- `error`: Present only when handlers recorded Gin errors; the errors, as text.

The header fields from `WithRequestHeaders` and the fields from
`WithCustomFields` follow `client_ip`, in that order, ahead of `error` and
`bytes`. The program
above prints two lines, the handler's first because the request line is
written after the handler returns (wrapped here for reading):

```json
{
  "level": "info",
  "service": "gin-demo",
  "trace_id": "61d3474c23220343207d37f06f06b483",
  "span_id": "83100877422192cd",
  "time": "2026-10-15T14:55:27-05:00",
  "message": "inside the handler"
}
{
  "level": "info",
  "service": "gin-demo",
  "trace_id": "61d3474c23220343207d37f06f06b483",
  "span_id": "83100877422192cd",
  "method": "GET",
  "path": "/hello",
  "status": 200,
  "latency_ms": 0.034598,
  "client_ip": "192.0.2.1",
  "bytes": 5,
  "time": "2026-10-15T14:55:27-05:00",
  "message": "request completed"
}
```

The `?token=secret` query string from the program's request appears nowhere.
The IDs, the time and the latency differ on every run. As in
[[Getting-Started]], the program also prints a trace export error a few
seconds later when no collector is running.

### Level by status

The level of the line depends on the response status, not only on
`WithLogLevel`:

- status 500 and above logs at `error`
- status 400 to 499 logs at `warn`
- anything else logs at the configured level, `info` by default

`WithLogLevel` therefore only changes the level for successful and redirect
responses.

### Why the query string is not logged

`path` is the URL path only. Query strings often carry tokens, API keys and
personal data, and once written to a log they are copied to every system that
stores logs. The middleware leaves them out and has no option to put them
back. If you need a specific query value, add it deliberately with
`WithCustomFields`, after deciding it is safe to log.

## Options

### WithSkipPaths

```go
ginmw.LoggingMiddleware(tel, ginmw.WithSkipPaths("/health", "/ready"))
```

Paths are matched exactly against the URL path, with no patterns, so
`/health` does not skip `/health/live`. Skipping only suppresses the
request-completed line: the logger is still stored for the handler, and the
handler still runs. Keep probes and scrapes out of your request logs this way.

### WithLogLevel

```go
ginmw.LoggingMiddleware(tel, ginmw.WithLogLevel(zerolog.DebugLevel))
```

Takes a `zerolog.Level`. The line is still dropped when the logger's own level,
`Config.LogLevel`, is higher. See [[Configuration]].

### WithRequestHeaders

```go
ginmw.LoggingMiddleware(tel, ginmw.WithRequestHeaders("X-Request-ID"))
```

Each named header becomes a field whose name is the header in lower case with
hyphens replaced by underscores, so `X-Request-ID` becomes `x_request_id`.
Headers that are absent or empty on a request are left out. Calling the option
more than once adds to the list.

### WithCustomFields

```go
ginmw.LoggingMiddleware(tel, ginmw.WithCustomFields(
    func(c *gin.Context) map[string]interface{} {
        return map[string]interface{}{"user_id": c.GetString("user_id")}
    },
))
```

The function runs after the handlers finish, so it sees values they stored
with `c.Set`. Only one function is kept; a later `WithCustomFields` replaces an
earlier one. Custom fields are written after `client_ip` and the header
fields, and before `error` and `bytes`. A key that repeats a standard
name appears twice in the line, so pick distinct names.

## What to expect

- One `request completed` line per request, except on skipped paths.
- Handler logs from `Logger` or `MustLogger` carry the same `trace_id` and
  `span_id` as the request line.
- The IDs match the span `otelgin` created, so the line joins to the trace in
  your backend.

## Common pitfalls

- **`MustLogger` panics without the middleware.** It panics when the logger is
  not on the Gin context, for example in a route registered on an engine
  without `LoggingMiddleware` or `CorrelationMiddleware`, or in a handler
  called from a test that skips them. Use `Logger(c, tel)` where that is
  possible.
- **No span, no IDs.** The middleware does not start spans. If `otelgin` is
  missing, or runs after the otelx middleware, request lines have no
  `trace_id` or `span_id`. Register `otelgin.Middleware` first.
- **Registering both middleware.** `LoggingMiddleware` already stores the
  logger. Adding `CorrelationMiddleware` as well repeats the work and gains
  nothing.
- **Skipped paths are exact.** Paths with route parameters or trailing
  slashes are compared as they appear in the URL.
- **Panics skip the request line.** With `gin.Recovery()` registered before
  the otelx middleware, as above, a panicking handler unwinds through
  `LoggingMiddleware` and no `request completed` line is written for that
  request. Register `LoggingMiddleware` before `gin.Recovery()` if you want
  a line for recovered panics. That line reports status 500 at `error`
  level, unless the handler had already written a response, in which case it
  reports the status already sent, such as 200 at `info`.

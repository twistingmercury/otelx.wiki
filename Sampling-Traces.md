# Sampling traces

Sampling decides which traces are recorded and exported. This guide covers the
default, how to change it from the environment, and how to set it in code. It
applies only when `Config.Tracing` is true.

## Goal

Keep the traces you need without exporting every request, and without breaking
traces that start in another service.

## Minimal working snippet

Choose a sampler with environment variables. No code change is needed:

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

This keeps about 10 percent of new traces. To set the sampler in code, pass it
in `Config`. A non-nil `Config.Sampler` takes precedence over
`OTEL_TRACES_SAMPLER`:

```go
package main

import (
    "context"
    "log"

    otelx "github.com/twistingmercury/otelx/src/v2"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
)

func main() {
    ctx := context.Background()

    tel, err := otelx.Initialize(ctx, otelx.Config{
        ServiceName: "my-service",
        Tracing:     true,
        Sampler:     sdktrace.ParentBased(sdktrace.TraceIDRatioBased(0.1)),
    })
    if err != nil {
        log.Fatal(err)
    }
    defer tel.Shutdown(ctx)
}
```

## What to expect

- **The default is `parentbased_always_on`.** With no sampler configured,
  otelx records every trace that starts in your service, and follows the
  decision of the parent for every trace that starts elsewhere.
- **Parent-based means the caller decides.** When a request arrives with trace
  context, the sampler copies the parent span's decision to the new span. A
  sampled parent gives a sampled child and an unsampled parent gives an
  unsampled child, whatever ratio you set. A trace that starts upstream
  therefore stays whole across services. The ratio applies only to spans with
  no parent, which are the roots of new traces. The behavior is covered by
  `TestTracing_RespectsParentSamplingDecision` in `src/tracing_test.go`.
- **`Config.Sampler` wins over the environment.** When `Config.Sampler` is set,
  `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG` are ignored. A test in
  `src/tracing_test.go` sets `OTEL_TRACES_SAMPLER=always_on` and
  `Config{Sampler: sdktrace.NeverSample()}`, and no span is sampled. When
  `Config.Sampler` is nil, the environment decides.
- **Context is passed on by the propagator.** otelx registers W3C Trace
  Context and Baggage, which is what carries the parent's decision between
  services. See [[How-it-works]].

## Common pitfalls

- **A ratio sampler without `parentbased_` can split traces.** A plain
  `traceidratio` sampler decides for every span on its own and ignores the
  parent. Prefer the `parentbased_` variant unless you need that.
- **`OTEL_TRACES_SAMPLER_ARG` needs a sampler that reads it.** The ratio
  samplers read it. `always_on` and `parentbased_always_on` do not.
- **Unsampled spans are cheap but not free.** A span that is not sampled is not
  exported, but it still carries a valid trace context, and `LoggerWithSpan`
  still adds its IDs to log lines. A log line can therefore carry a `trace_id`
  for a trace that was never exported. See [[Correlating-Logs-and-Traces]].
- **Setting the variable on only one service.** Each service applies its own
  sampler to the traces it starts. Set the ratio on the services that receive
  traffic from outside, and leave the others parent-based so they follow.
- **An environment change needs a restart.** The sampler is read once, during
  `Initialize`.

See [[Configuration]] for the other variables and [[FAQ-and-Troubleshooting]]
if traces go missing.

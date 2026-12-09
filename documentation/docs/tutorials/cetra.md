---
description: Integrate goose with cetra to observe performance
---

# Observability with cetra

This tutorial covers how to integrate goose with cetra to trace your goose sessions and see the model and tool calls behind each reply.

## What is cetra

[cetra](https://cetra.sh/) is an [open-source](https://github.com/cetra-ai/cetra) LLM observability and evaluation platform. It runs as one binary, self-hosted or on cetra Cloud, and ingests OpenTelemetry traces over OTLP.

## Set up cetra

Create an account on [cetra Cloud](https://app.cetra.sh/signup) or self-host cetra with the [deployment guide](https://cetra.sh/docs/self-hosting/deploy/). Then create a project API key with the `ingest` scope in **Project Settings → API keys**.

## Configure goose to export OTLP to cetra

goose exports OpenTelemetry data over OTLP/HTTP. Point the exporter to cetra and provide your API key as an authorization header.

### cetra Cloud

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="https://eu1.cetra.sh"
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer%20sk-cetra-..."
```

### Self-hosted cetra

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="http://localhost:8080"
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer%20sk-cetra-..."
```

cetra accepts logs and metrics but stores only traces, so you can turn off those exporters:

```bash
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

To include model messages and tool arguments/results in traces, explicitly enable GenAI message content capture:

```bash
export OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true
```

Only enable content capture when your telemetry storage is appropriate for potentially sensitive content.

:::tip
If you use the `cetra` CLI, `cetra agents setup goose` prints these `export` lines for your shell profile. See the [cetra goose guide](https://cetra.sh/docs/integrations/goose/).
:::

## Run goose with cetra enabled

Start goose normally. With the OTLP environment variables set, goose exports traces to cetra:

```bash
goose session
```

## What you see

- **Traces**: each reply is one trace, with a `reply` root span holding the prompt and answer, model spans with token counts and API-equivalent cost, and tool spans.
- **Sessions**: traces are grouped by goose session ID.
- **Dashboards**: the **Coding agents** dashboard template shows spend and tool usage per session.

## Learn more

- [cetra goose guide](https://cetra.sh/docs/integrations/goose/)
- [cetra OTLP endpoint reference](https://cetra.sh/docs/reference/otlp/)

# Civitai Orchestrator Issues

Public issue tracker for developers building against the **Civitai Orchestrator API**.
Hit a bug or want a feature? File it here.

> The orchestrator is closed source. This repo is **issue tracking only** — no
> orchestrator code, internal docs, or deployment details live here.

## Before you file

- **Read the docs** — [developer.civitaic.com/orchestration](https://developer.civitaic.com/orchestration/)
  covers [authentication](https://developer.civitaic.com/orchestration/guide/authentication),
  submitting work, results & webhooks, and errors & retries.
- **Check the [recipes](https://developer.civitaic.com/orchestration/recipes/)** —
  ready-to-run examples for image, video, audio, and text. Many "how do I…" questions
  are answered here.
- **Search [existing issues](https://github.com/civitai/orchestrator-issues/issues)** —
  upvote or comment on a match instead of opening a duplicate.

If the docs don't answer it and it's not already filed, open an issue.

## How to file a good report

Use a template (bug report or feature request). The more specific you are, the faster
we can help:

- **Request IDs and job IDs** — these let us trace your exact request in our systems.
- **Model / AIR** — the [AIR URN](https://developer.civitaic.com/site/guide/air) you
  generated with, e.g. `urn:air:sdxl:checkpoint:civitai:101055@128078`.
- **Timestamps with a timezone** (UTC preferred).
- **Expected vs. actual** behavior.
- **Repro steps** — the endpoint and the client/SDK you used.
- **Logs, error messages, or response payloads.**

> **Don't paste secrets.** This is a public repo — redact API keys, tokens, and
> `Authorization` headers from any payloads or logs you attach.

## Building with the orchestrator

- **API reference** — [full endpoint reference](https://developer.civitaic.com/orchestration/reference/)
  and the [quick start](https://developer.civitaic.com/orchestration/guide/getting-started).
- **API key** — [create one in your account settings](https://civitai.com/user/account).
- **ComfyUI nodes** — [`civitai-comfy-nodes`](https://github.com/civitai/civitai-comfy-nodes)
  runs Civitai's cloud recipes as nodes in a local ComfyUI graph (early access). Report
  node-specific bugs there; orchestrator behavior belongs here.
- **MCP** — drive generation from any MCP-aware agent via the
  [orchestration MCP](https://developer.civitaic.com/orchestration/mcp/).

## A note on the templates

The templates are a starting point and will evolve as we learn what's most useful, so
don't be surprised if fields change. If a field doesn't fit, fill in what you can and
add the rest under additional context.

Thanks for helping us make the orchestrator better.

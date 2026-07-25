# Provora

AI agents are only as good as the tools they can call. Most APIs were designed for human developers, and agents routinely pick the wrong endpoint, pass the wrong arguments, or misread the response. Provora exists to close that gap.

We build infrastructure that turns any API into a hosted [MCP](https://modelcontextprotocol.io) server agents can actually use, then proves it keeps working with scheduled multi-model evaluations. Every claim is backed by a reproducible eval run, not a demo.

## What we make

**provora-eval** is our open-source evaluation CLI. Point it at any MCP server, yours or anyone's, and it runs prompt-to-tool test cases across multiple LLMs, asserting on tool selection, argument matching, latency, and judged response quality. Machine-readable reports, CI-friendly exit codes, zero platform coupling.

```sh
npm install provora-eval
```

The hosted platform builds on the same eval semantics: nightly runs against current models, regression baselines, deploy gates, and a public Agent-Readiness Score with a published methodology.

## Links

- Website: [provora.dev](https://provora.dev)
- npm: [provora-eval](https://www.npmjs.com/package/provora-eval)

Questions or feedback: contact@provora.dev

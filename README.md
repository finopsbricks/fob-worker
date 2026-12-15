# fob-worker

Run and debug [FinOpsBricks Orchestrator](https://orchestrator.finopsbricks.com) worker steps on your own machine, and see what's sitting in each station's bins.

```bash
npm install -g @finopsbricks/fob-worker
```

**Beta.** Docs: [finopsbricks.com/docs/workers](https://finopsbricks.com/docs/workers) · For LLMs: [llms.txt](https://finopsbricks.com/llms.txt) · [About](https://finopsbricks.com/cli/fob-worker)

## Example

From the root of a worker repo built on [worker-template](https://github.com/finopsbricks/worker-template):

```bash
fob-worker steps run IN1_01_count --scenario two-invoices
fob-worker lines status IN
fob-worker workpieces show 2026-10-03-acme
```

## Docs

- Get started, run steps, inspect lines and workpieces, run under pm2, the limits:
  [finopsbricks.com/docs/workers](https://finopsbricks.com/docs/workers). Start with
  [Get started](https://finopsbricks.com/docs/workers/get-started).
- Every command and option: `fob-worker <resource> <action> --help`, and the
  [command reference](https://finopsbricks.com/docs/workers/reference/steps).
- Use it from Node: [docs/reference/library.md](https://github.com/finopsbricks/fob-worker/blob/main/docs/reference/library.md).
- Changes: [CHANGELOG.md](https://github.com/finopsbricks/fob-worker/blob/main/CHANGELOG.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security issues as described in [SECURITY.md](SECURITY.md).

## License

Apache-2.0

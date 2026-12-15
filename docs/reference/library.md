# fob-worker Exports Its Step Loader and Config for Scripts

fob-worker is a CLI first. The package also exports the parts the CLI uses, for a script that
needs them. How to use the CLI: [finopsbricks.com/docs/workers](https://finopsbricks.com/docs/workers).

```js
import { loadConfig, loadSteps } from '@finopsbricks/fob-worker';

const steps = await loadSteps(loadConfig().stepsDir); // slug → step definition
```

| Export | What it does |
| --- | --- |
| `loadConfig()` | Resolves the worker repo's paths from the current directory, such as `stepsDir` and `tempDir` |
| `loadSteps(stepsDir)` | Finds the step files under `stepsDir` and returns them by slug |
| `resolveTemplates(config, tempDir)` | Fills a config's `{{env.VAR}}` values from the environment and its step-output values from the outputs saved in `tempDir` |
| `run()` | Runs the CLI |

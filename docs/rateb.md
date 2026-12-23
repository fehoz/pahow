# rateb

rateb detects `console.log` and `debugger` statements left in JavaScript and TypeScript source.

## Why
Debug output leaks internal data into browser consoles and server logs. A stray `debugger` pauses anyone who has dev tools open. The check finds them outside allowed files.

## Install
```sh
npm install -g rateb
```

## Usage
```sh
rateb src/
rateb --allow src/cli/ --methods log,debug .
```
```typescript
import { debugLeftovers } from "rateb";

for (const f of await debugLeftovers("src")) {
  console.warn(f.rule, f.location, f.message);
}
```
rateb returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Here is one finding from `rateb src/` on a project that has the mistake:
```
src/checkout/pay.ts:88  console.log(order) left in production code
```

## Options
| Flag | What it does |
|---|---|
| `--allow DIR` | paths where console is fine |
| `--methods LIST` | console methods to flag |
| `--json` | output findings as JSON |

## In CI
A first run of rateb on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. rateb needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
rateb:
  stage: test
  script:
    - rateb src/
```

## Configuration
Defaults can live in a `.ratebrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "allow": "src/cli/",
  "methods": "log,debug",
  "json": true
}
```

## Limits
Logging through wrapper objects is not flagged. Test files are skipped by default.

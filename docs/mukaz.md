# mukaz

mukaz checks JavaScript code for `==` comparisons with values where type coercion changes the result.

## Why
`"0" == false` is true and `null == 0` is false, which surprises many readers. Bugs from these comparisons are rare but painful. The check flags loose equality except the `== null` idiom.

## Install
```sh
npm install -g mukaz
```

## Usage
```sh
mukaz src/
mukaz --allow-null-check lib/
```
```javascript
const { looseEquality } = require("mukaz");

const findings = await looseEquality("src");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
mukaz exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `mukaz src/` on a project that has the mistake:
```
src/forms/validate.js:22  value == 0 coerces strings; use ===
```

## Options
| Flag | What it does |
|---|---|
| `--allow-null-check` | accept x == null as a null-or-undefined check |
| `--fix` | rewrite to strict equality where safe |
| `--json` | output findings as JSON |

## In CI
Point mukaz at a single file while editing, or at the repository root in CI to audit everything at once. Because it only parses the files, mukaz gives the same answer on a laptop and on a build server.
```yaml
- name: mukaz
  run: mukaz src/
```

## Configuration
Defaults can live in a `.mukazrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "allow_null_check": true,
  "fix": true,
  "json": true
}
```

## Limits
TypeScript code with matching types is skipped when type info is available.

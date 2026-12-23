# remok

remok lints INI files for keys that appear before any section header.

## Why
Some INI readers place header-less keys in a default section, while others drop them or raise an error. Moving a file between tools like Git, systemd-style readers and Python's configparser exposes the mistake. The check flags each orphan key with its line.

## Install
```sh
go install codeberg.org/remok/remok@latest
```

## Usage
```sh
remok setup.cfg
remok --dialect configparser tox.ini
```
```go
findings, err := remok.OrphanKeys("setup.cfg")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
remok returns 1 whenever it detects problems, so shell pipelines can stop on its findings. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `remok setup.cfg` that catches the mistake shows:
```
tox.ini:3  key "envlist" appears before any [section]; configparser raises MissingSectionHeaderError
```

## Options
| Flag | What it does |
|---|---|
| `--dialect NAME` | apply configparser, git or php.ini rules |
| `--allow-default` | accept keys under an implicit DEFAULT section |
| `--format json` | emit findings as JSON |

## In CI
Point remok at a single file while editing, or at the repository root in CI to audit everything at once. remok is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
remok:
  stage: test
  script:
    - remok setup.cfg
```

## Configuration
Defaults can live in a `.remok.toml` file at the repository root, which remok reads before parsing flags.
```toml
dialect = "configparser"
allow_default = true
```

## Limits
Line continuation rules differ by dialect, so pick the right one. Include directives are not followed.

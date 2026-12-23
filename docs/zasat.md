# zasat

zasat is a linter that detects git submodules pinned to commits that are not on any branch of the submodule remote.

## Why
A submodule pointer to a commit that was only ever on someone's laptop breaks every fresh clone. The error appears only when others run `submodule update`. Checking reachability on push avoids it.

## Install
```sh
go install github.com/zasat-dev/zasat/cmd/zasat@latest
```

## Usage
```sh
zasat .
zasat --fetch vendor/lib
```
```go
findings, err := zasat.UnreachableSubmodules(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
zasat exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `zasat .` on a tree with this mistake prints a line like:
```
vendor/proto -> 9e1d2c7 is not reachable from any remote branch of origin
```

## Options
| Flag | What it does |
|---|---|
| `--fetch` | fetch submodule remotes before checking |
| `--branch NAME` | require the commit to be on this branch |
| `--json` | output findings as JSON |

## In CI
Point zasat at a single file while editing, or at the repository root in CI to audit everything at once. zasat works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
zasat:
  stage: test
  script:
    - zasat .
```

## Configuration
Defaults can live in a `.zasat.toml` file at the repository root, which zasat reads before parsing flags.
```toml
fetch = true
json = true
```

## Limits
Without --fetch it uses the local clone's remote refs, which may be stale.

# ditaz

ditaz checks `.gitattributes` files for patterns that set conflicting `eol` and `text` attributes on the same paths.

## Why
Line ending rules are layered, and a later pattern can quietly override an earlier one. A shell script may end up with CRLF endings on checkout and fail with odd syntax errors. Seeing the final attribute set per path helps catch the clash.

## Install
```sh
go install codeberg.org/ditaz/ditaz@latest
```

## Usage
```sh
ditaz .
ditaz --path scripts/deploy.sh
```
```go
findings, err := ditaz.EolConflicts(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from ditaz means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Running `ditaz .` on a tree with this mistake prints a line like:
```
.gitattributes:9  "*.sh text eol=crlf" overrides line 4 "*.sh eol=lf" for 14 tracked files
```

## Options
| Flag | What it does |
|---|---|
| `--path FILE` | explain the final attributes for one path |
| `--tracked` | only consider files git tracks |
| `--json` | output findings as JSON |

## In CI
Running ditaz in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. ditaz works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: ditaz
      name: ditaz
      entry: ditaz .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.ditaz.toml` file at the repository root, which ditaz reads before parsing flags.
```toml
path = "scripts/deploy.sh"
tracked = true
json = true
```

## Limits
System and global attribute files are not read. Macro attributes are expanded with git's built-in set.

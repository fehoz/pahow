# kisos

kisos checks Terraform resources for `lifecycle { prevent_destroy }` missing on stateful types like databases and buckets.

## Why
One bad refactor or a mistaken `terraform destroy` can wipe a production database. `prevent_destroy` makes Terraform refuse the plan instead. The check lists stateful resources without that guard.

## Install
```sh
go install codeberg.org/kisos/kisos@latest
```

## Usage
```sh
kisos environments/prod
kisos --types aws_db_instance,google_sql_database_instance .
```
```go
findings, err := kisos.UnguardedStateful("environments/prod")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps kisos easy to wire into scripts. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `kisos environments/prod` that catches the mistake shows:
```
rds.tf:3  aws_db_instance.main has no lifecycle.prevent_destroy
```

## Options
| Flag | What it does |
|---|---|
| `--types LIST` | resource types treated as stateful |
| `--json` | output findings as JSON |
| `--env DIR` | only require the guard under this directory |

## In CI
Point kisos at a single file while editing, or at the repository root in CI to audit everything at once. Because it only parses the files, kisos gives the same answer on a laptop and on a build server.
```yaml
- repo: local
  hooks:
    - id: kisos
      name: kisos
      entry: kisos environments/prod
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.kisos.toml` file at the repository root, which kisos reads before parsing flags.
```toml
types = "aws_db_instance,google_sql_database_instance"
json = true
```

## Limits
It does not know your backup setup. Resources inside third-party modules are not visible.

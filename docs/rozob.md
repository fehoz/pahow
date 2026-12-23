# rozob

rozob checks SQL migration sets for a down migration missing or not reversing the up migration's changes.

## Why
Rollbacks fail exactly when you need them most. A down file that drops a column the up file never added, or forgets an index, leaves the schema broken. The check compares objects touched in each pair.

## Install
```sh
go install github.com/rozob-dev/rozob/cmd/rozob@latest
```

## Usage
```sh
rozob migrations/
rozob --format golang-migrate db/migrations
```
```go
findings, err := rozob.UnbalancedPairs("migrations")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from rozob means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `rozob migrations/` reports:
```
000031_add_status.down.sql: up adds index orders_status_idx; down does not drop it
```

## Options
| Flag | What it does |
|---|---|
| `--format NAME` | file layout: golang-migrate, flyway or dbmate |
| `--allow-irreversible` | accept migrations marked irreversible |
| `--json` | output findings as JSON |

## In CI
rozob needs no network access and no running services, which makes it safe for locked-down build agents. A first run of rozob on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
rozob:
  stage: test
  script:
    - rozob migrations/
```

## Configuration
Defaults can live in a `.rozob.toml` file at the repository root, which rozob reads before parsing flags.
```toml
format = "golang-migrate"
allow_irreversible = true
json = true
```

## Limits
It matches object names, not data. Data migrations are reported as unverifiable.

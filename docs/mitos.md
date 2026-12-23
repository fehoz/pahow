# mitos

mitos detects PHP SQL queries built by concatenating request variables.

## Why
`"SELECT * FROM users WHERE id = " . $_GET['id']` is a classic SQL injection. It still appears in legacy code and quick admin scripts. Prepared statements fix it.

## Install
```sh
composer require --dev mitos/mitos
```

## Usage
```sh
mitos src/
mitos --sources _GET,_POST,_REQUEST legacy/
```
```php
$report = \Mitos\Checker::concat_queries("src");
foreach ($report->findings() as $f) {
    echo $f->line(), " ", $f->message(), PHP_EOL;
}
```
mitos returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `mitos src/` on a project that has the mistake:
```
legacy/admin/user.php:12  query string built with $_GET['id']; use a prepared statement
```

## Options
| Flag | What it does |
|---|---|
| `--sources LIST` | superglobals treated as untrusted |
| `--json` | output findings as JSON |
| `--format sarif` | write a SARIF report |

## In CI
A first run of mitos on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. mitos needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: mitos
  run: mitos src/
```

## Configuration
Defaults can live in a `.mitos.toml` file at the repository root, which mitos reads before parsing flags.
```toml
sources = "_GET,_POST,_REQUEST"
json = true
```

## Limits
Data flowing through several functions is traced only within a file.

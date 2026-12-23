# fefiz

fefiz is a validator that checks XML sitemap files for format limits such as 50,000 URLs and 50 MB.

## Why
Search engines ignore sitemaps over the limits, and the file looks fine until you count. Sitemap index files also need absolute URLs and valid lastmod dates. The check applies every format rule.

## Install
```sh
npm install --save-dev fefiz
```

## Usage
```sh
fefiz public/sitemap.xml
fefiz public/sitemap-index.xml
```
```javascript
const { sitemapLimits } = require("fefiz");

const findings = await sitemapLimits("public/sitemap.xml");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
When fefiz detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Running `fefiz public/sitemap.xml` on a tree with this mistake prints a line like:
```
sitemap.xml: 61,204 URLs exceeds the 50,000 limit; split into an index
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--lastmod` | validate lastmod date formats |
| `--host HOST` | require every URL to use this host |

## In CI
fefiz works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, fefiz gives the same answer on a laptop and on a build server.
```yaml
- name: fefiz
  run: fefiz public/sitemap.xml
```

## Configuration
Defaults can live in a `.fefizrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "json": true,
  "lastmod": true
}
```

## Limits
It does not fetch the listed URLs.

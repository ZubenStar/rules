# Personal Mihomo Rules

Personal Mihomo / Clash rule-providers.

## Structure

```text
rulesets/
  apple/      Apple service rules
  game/       Game and launcher rules
  streaming/  Streaming service rules
  custom/     Miscellaneous personal rules
examples/    Example Mihomo configuration snippets
```

## Available Rulesets

The machine-readable catalog is maintained in `index.yaml`.

| Name | Path | Behavior | Purpose |
| --- | --- | --- | --- |
| App Store Download Direct | `rulesets/apple/app-store-download-direct.yaml` | `classical` | Route App Store browsing, purchase, download, and update traffic directly. |

## Usage

```yaml
rule-providers:
  AppStoreDownloadDirect:
    type: http
    behavior: classical
    format: yaml
    path: ./ruleset/app-store-download-direct.yaml
    url: https://raw.githubusercontent.com/<username>/<repo>/<branch>/rulesets/apple/app-store-download-direct.yaml
    interval: 86400
```

Place this rule before broader Apple, proxy, GEOIP, MATCH, or FINAL rules.

```yaml
rules:
  - RULE-SET,AppStoreDownloadDirect,DIRECT
```

Replace `<username>`, `<repo>`, and `<branch>` with your GitHub repository
details after publishing this repository.

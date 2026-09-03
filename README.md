# Personal Mihomo Rules

Personal Mihomo / Clash rule-providers.

## Structure

```text
rulesets/
  apple/      Apple service rules
  game/       Game and launcher rules
  streaming/  Streaming service rules
  ai/         AI platform rules (ChatGPT / OpenAI, Claude / Anthropic)
  custom/     Miscellaneous personal rules
examples/    Example Mihomo configuration snippets
```

## Available Rulesets

The machine-readable catalog is maintained in `index.yaml`.

| Name | Path | Behavior | Purpose |
| --- | --- | --- | --- |
| App Store Download Direct | `rulesets/apple/app-store-download-direct.yaml` | `classical` | Route App Store browsing, purchase, download, and update traffic directly. |
| Chat GPT / OpenAI Platform | `rulesets/ai/chatgpt.yaml` | `classical` | Route ChatGPT and OpenAI platform traffic (site, API, CDN) to a ChatGPT-capable proxy group. |
| Claude / Anthropic Platform | `rulesets/ai/claude.yaml` | `classical` | Route Claude and Anthropic platform traffic (site, API, console, CDN) to a Claude-capable proxy group. |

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

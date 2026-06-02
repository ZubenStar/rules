# Rulesets

Rulesets are grouped by service category.

## Naming

- Use lowercase kebab-case file names.
- Include the intended routing policy in the name when useful, such as
  `direct`, `proxy`, or `reject`.
- Prefer `behavior: classical` for mixed or future-proof rulesets.

## Categories

- `apple/`: Apple services and Apple CDN traffic.
- `game/`: Game platforms, launchers, and game-specific services.
- `streaming/`: Video, music, and live streaming services.
- `custom/`: Personal rules that do not fit a stable category yet.

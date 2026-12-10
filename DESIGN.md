# Design

Where design work starts. Decision contracts in `docs/decisions/` own every
rule; this file holds values and points at the contract that owns each element.

## Values

Source: `app/globals.css`. Update this section when that source changes.

| Token | Light | Dark |
| --- | --- | --- |
| `--background` | `oklch(1 0 0)` | `oklch(0.145 0 0)` |
| `--foreground` | `oklch(0.145 0 0)` | `oklch(0.985 0 0)` |
| `--primary` | `oklch(0.488 0.243 264.376)` | `oklch(0.424 0.199 265.638)` |
| `--muted` | `oklch(0.97 0 0)` | `oklch(0.269 0 0)` |
| `--destructive` | `oklch(0.577 0.245 27.325)` | `oklch(0.704 0.191 22.216)` |
| `--border` | `oklch(0.922 0 0)` | `oklch(1 0 0 / 10%)` |

Text roles: `font-sans` is Pretendard Variable.
Radius and spacing: `--radius` 0.625rem.

## Components

Source: `components/ui/`. Update this section when it changes.

- `Button`

## Rejected patterns

- Hand-built markup for UI that shadcn already provides → [ui-composition](docs/decisions/ui-composition.md)
- Per-screen hard-coded colors instead of semantic tokens → [ui-composition](docs/decisions/ui-composition.md)
- AI-made numbers labeled as backtest results → [forecast-evidence](docs/decisions/forecast-evidence.md)
- Single-number or guarantee-style forecasts → [forecast-evidence](docs/decisions/forecast-evidence.md)
- Cases or counter-cases without a source link → [forecast-evidence](docs/decisions/forecast-evidence.md)

## Map

- Component choice, page shell, tokens, and state design → [ui-composition](docs/decisions/ui-composition.md)
- Forecast numbers and their confidence label → [forecast-evidence](docs/decisions/forecast-evidence.md)
- Case and counter-case cards and their source links → [forecast-evidence](docs/decisions/forecast-evidence.md)

# ThemeFoundry

ThemeFoundry is a cross-project theme data source. It owns theme catalog data,
ThemeFoundry contracts, and DTCG-aligned token JSON files.

It does not own parsers, validators, code generation, runtime adapters, or
platform-specific output. Consumer projects decide how to read and use the data.

## Structure

```text
ThemeFoundry/
  themes.json
  contracts/
    core.contract.json
  themes/
    deep-sea-milk/
      light.tokens.json
      dark.tokens.json
    cinder-candy/
      light.tokens.json
      dark.tokens.json
    wisteria-matcha/
      light.tokens.json
      dark.tokens.json
    clear-water-navy/
      light.tokens.json
      dark.tokens.json
```

## Rules

- `themes.json` is the catalog and the authority for contract id/path mappings.
- `*.contract.json` files are ThemeFoundry contract files, not DTCG token files.
- `*.tokens.json` files use DTCG-style `$value`, `$type`, and `$extensions`.
- Token files use tree structure; token paths are derived from nested keys.
- Token descriptions live in contract files, not token files.
- Color `components` are authoritative. `hex` is an uppercase 6-digit RGB helper
  with a `#` prefix and does not encode alpha.

See [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) for the detailed plan and
validation rules.

# Renovate

Shared [Renovate](https://docs.renovatebot.com) rules for my projects. A project uses them with this `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>GVisser1/renovate"]
}
```

Rules for a single project go in its own `packageRules`. They apply after the shared ones, so they win.

A change to [`default.json`](default.json) on `main` applies to every project the next time Renovate runs.

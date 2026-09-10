# Harnesses

Harnesses wrap **worker tests** with environment setup — start docker compose, spawn processes, etc.

## Selection

Configured in `teez.config.lua`:

```lua
return {
    harnesses = { "process", "docker" },
}
```

## Manifest

```json
{
  "kind": "harness",
  "name": "docker",
  "plugin": "teez-harness-docker.lua",
  "priority": 100
}
```

## Lua contract

Harness plugins implement setup/teardown hooks called from worker runner before/after test files. See individual `teez-harness-*.lua` files for API.

## Search order

`project_harness_search_dirs()`:

1. Project `plugins_dir`
2. `.teez/harness/` (legacy)
3. Bundled plugins dir

## vs runners

| | Runner | Harness |
|---|--------|---------|
| Discovered by anchors | yes | no (config only) |
| Executes tests | yes | no (wraps worker) |
| `kind` in manifest | `runner` | `harness` |

User-facing overview: [teez-worker Harnesses](https://github.com/Coditary/teez-worker/wiki/Harnesses).

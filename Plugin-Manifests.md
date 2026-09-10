# Plugin Manifests

Each plugin has a `*.json` manifest next to its `*.lua` file.

## Example

```json
{
  "name": "pytest",
  "plugin": "teez-plugin-pytest.lua",
  "anchors": ["pytest.ini", "pyproject.toml"],
  "include": ["**/*.py", "**/test_*.py"],
  "exclude": ["**/*.teez.lua"],
  "priority": 100
}
```

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Plugin id (defaults to filename stem) |
| `kind` | string | `runner` or `harness` (default: `runner`) |
| `plugin` | string | Lua filename relative to plugins dir |
| `version` | string | Optional; matched when `plugins = { { name = "x", version = "1" } }` |
| `priority` | int | Higher wins on conflict (default: 0) |
| `anchors` | string[] | Exact filenames that must exist in project dir |
| `glob_anchors` | string[] | Glob patterns; match if any file matches |
| `include` | string[] | Glob patterns for test files (runner-specific) |
| `exclude` | string[] | Glob patterns to exclude |
| `requires` | string[] | Tools that must exist on PATH |

## Matching

A runner matches when:

1. At least one anchor or glob_anchor matches the project directory, **or**
2. Implicit worker fallback: `*.teez.lua` files exist and `teez-worker` manifest is available

`plugin_file` must exist on disk or the manifest is skipped.

## Worker manifest

```json
{
  "name": "teez-worker",
  "plugin": "teez-plugin-worker.lua",
  "glob_anchors": ["*.teez.lua"],
  "include": ["**/*.teez.lua"],
  "priority": 150
}
```

## Harness manifest

```json
{
  "kind": "harness",
  "name": "process",
  "plugin": "teez-harness-process.lua",
  "priority": 100
}
```

Harnesses are selected via `harnesses` in config, not auto-discovered by anchors alone.

## Project-local plugins

Copy manifest + lua into `plugins/` and set `plugins_dir` if not default. No C++ changes required.

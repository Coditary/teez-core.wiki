# Configuration Resolution

## Search

`TeezConfig::resolve()` walks **upward** from `search_dir` (usually cwd) looking for `teez.config.lua`. Stops at filesystem root.

Options:

| Field | Description |
|-------|-------------|
| `search_dir` | Where to start searching |
| `target_path` | Run target (for project path resolution) |
| `config_file` | Explicit path (skips search) |
| `profile` | CLI profile override |

## Lua execution

Config files are Lua tables returned via `return { ... }`. Core parses the table into `nlohmann::json` for structured access and passes the raw table to Lua plugins as global `config`.

## Profiles

`profiles.<name>` objects are **deep-merged** over the base config when `profile` is active.

## Projects

`projects` is a list of relative paths from config root. When `target_path` equals config root, `resolve_project_paths()` expands to all project paths.

## Plugin-related keys

Parsed by `plugin_config.cpp`:

| Key | Parser |
|-----|--------|
| `plugins_dir` | `resolve_plugins_dir_relative` |
| `plugins` / `plugin` | `parse_config_plugins` |
| `harnesses` / `harness` | `parse_config_harnesses` |
| `runners` | `parse_config_runners` |
| `parallel_runners` | `parse_parallel_runners` |

## Runner config merge

`runners.<manifest_name>` merges into `context.runner` in Lua plugins. Keys are plugin-specific (`build_dir`, `regex`, `args`, `include`, …).

## Worker types

`types` map → `TestFilters` type resolution in worker (via config passed to filter module).

## Validation

`teez config --validate` checks that `projects` paths exist on disk.

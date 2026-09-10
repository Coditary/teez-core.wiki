# Architecture

teez-core sits between the CLI (or any host) and external test tools.

## Data flow

```
RunContext { command, target_path, filters }
        │
        ▼
  TeezConfig::resolve()     ← teez.config.lua (parent search)
        │
        ▼
  DiscoveryContext          ← bundled + project plugins
        │
        ▼
  discover_plugin()         ← manifest match by anchors/globs
        │
        ▼
  Lua plugin.build_command() → CommandSpec { command, args, env }
        │
        ▼
  ProcessRunner             ← async child, stdout line-by-line
        │
        ▼
  Lua plugin.parse_line()   → JSON event
        │
        ▼
  CLI / reporter            ← UI, test report, exit code
```

## Key C++ types

| Type | Location | Purpose |
|------|----------|---------|
| `RunContext` | `context.hpp` | Command name, target path, filters |
| `CommandSpec` | `plugin.hpp` | Executable + args + env |
| `PluginManifest` | `discovery.hpp` | Parsed `*.json` manifest |
| `DiscoveryContext` | `plugin_config.hpp` | Plugin dirs, selections, runner config |
| `TeezConfig` | `teez_config.hpp` | Resolved Lua config table |

## Libraries inside teez-core

| Dependency | Role |
|------------|------|
| Lua 5.4 + sol2 | Plugin runtime |
| nlohmann/json | Event serialization, config |
| zstd | Compressed test reports |
| coditary_fs / coditary_utils | Glob, subprocess helpers |

## Embedded worker

When `teez-cli` links `teez_worker_lib`, worker tests run **in-process** via `set_in_process_worker()`. The worker plugin still builds a command spec but core redirects to the embedded runner.

## Plugin directory resolution

Release binaries resolve plugins from `$ORIGIN/../share/teez/plugins`. Development builds use compile-time `TEEZ_PLUGIN_DIR` pointing at `teez-core/plugins/`.

See `install_paths.cpp` and [[Integrating teez-core]].

## Related repos

| Repo | Relationship |
|------|--------------|
| teez-cli | Primary consumer; parses argv, renders UI |
| teez-worker | Optional embedded library for `*.teez.lua` |

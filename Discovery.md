# Discovery

Discovery selects which runner plugin(s) apply to a `target_path`.

## Algorithm (simplified)

1. Load all manifests from bundled + project plugin directories
2. Sort by `priority` descending
3. For each manifest, check anchors / glob_anchors against `target_path`
4. Verify `plugin_file` exists
5. If `plugins` is set in config, only consider listed names (in order)
6. **Implicit worker rule:** if directory contains `*.teez.lua` and no higher-priority match, use `teez-worker`

## Match reasons

`teez discover` reports why a runner matched:

| Reason kind | Example |
|-------------|---------|
| `anchor` | `pytest.ini` |
| `glob_anchor` | `*.teez.lua` |
| `configured` | Explicit `plugins` entry |

## `find_manifest_by_name`

Used for harness lookup and implicit worker fallback:

```cpp
find_manifest_by_name("teez-worker", std::nullopt, "runner", discovery);
```

Project plugin dirs are searched before bundled dir for explicit name lookup.

## Multiple matches

When several runners match and `parallel_runners` is true, teez may execute all of them. Disable or pin with `plugins` config.

## Glob anchors

Implemented via `coditary_fs` glob walk from project root. Pattern `*.teez.lua` matches any such file in the tree.

## Debugging

```bash
teez discover /path --json
```

From C++ tests, use temp directories with controlled manifests (`test_discovery.cpp`).

## API surface

| Function | Header |
|----------|--------|
| `load_manifests` | `discovery.hpp` |
| `discover_plugin` | `discovery.hpp` |
| `find_runner_match` | `discovery.hpp` |
| `make_discovery_context` | `plugin_config.hpp` |
| `resolve_bundled_plugins_dir` | `install_paths.hpp` |

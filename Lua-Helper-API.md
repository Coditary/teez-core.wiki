# Lua Helper API

C++ injects these globals into every plugin Lua state (`lua_helpers.cpp`).

## `fs` — filesystem

```lua
fs.exists("pytest.ini")           -- boolean
fs.glob(".", "*.teez.lua")        -- list of matching paths
```

## `json`

```lua
local data = json.decode('{"ok":true}')
local text = json.encode({ event = "pass" })
```

## `sys` — subprocess

```lua
local output = sys.exec("pytest", { "--collect-only", "-q", "." })
-- sys.exec(command, args, options?) → stdout string; throws on non-zero exit

local result = sys.run("cmd", args)  -- when available: { exit_code, stdout, stderr }
```

## `filter`

Glob matching and test id helpers used by plugins and worker runtime:

```lua
filter.glob_match(path, pattern)
filter.serialize_id(descriptor)
filter.matches(descriptor, filters)
```

## `teez` — host metadata

Injected fields vary by host:

| Field | Description |
|-------|-------------|
| `teez.worker_bin` | Path to worker executable |
| `teez.worker_subcommand` | e.g. `"worker"` when embedded |

## `config`

Global table from resolved `teez.config.lua` (read-only in plugins).

## `http`

Available in **worker** runtime and harness plugins linked with `coditary_lua_net` — not in all core-only plugin contexts.

## Error handling

Failed `sys.exec` raises Lua error → C++ catches and surfaces as run failure.

## Adding new helpers

1. Register in `lua_helpers.cpp` / `register_lua_api`
2. Document in plugin wiki
3. Add tests in `test_lua_helpers.cpp`

# Plugin System

Runners and harnesses are **Lua files** paired with **JSON manifests**. teez-core loads manifests, matches them to projects, and calls plugin functions from C++ via sol2.

## Plugin kinds

| Kind | Manifest `kind` | Purpose |
|------|-----------------|--------|
| Runner | `runner` (default) | Execute tests (pytest, ctest, worker) |
| Harness | `harness` | Setup/teardown around worker tests (docker, process) |

## Required Lua functions (runners)

| Function | Required | Description |
|----------|----------|-------------|
| `build_command(context)` | yes | Returns `{ command, args, env? }` |
| `parse_line(line)` | yes | Maps stdout line → event table or `nil` |
| `list(context)` | optional | Returns test id strings for `teez list` |

## Context object

Passed to `list` and `build_command`:

```lua
{
    target_path = "/abs/path",
    command = "run",           -- or "list"
    filters = { ... },         -- CLI filters when set
    runner = { ... },          -- merged from teez.config.lua runners.<name>
}
```

Global `config` table (from `teez.config.lua`) and teez-injected helpers (`fs`, `json`, `sys`, `filter`, `teez`) are also available.

## Event contract

`parse_line` returns a table serialized to JSON, e.g.:

```lua
{ event = "pass", id = "tests/test_foo.py::test_bar" }
{ event = "fail", id = "...", message = "assertion failed" }
{ event = "output", text = "unparsed line" }
```

Return `nil` to ignore a line.

## Loading order

1. Bundled plugins (`share/teez/plugins` or compile-time path)
2. Project `plugins_dir` (default `plugins/`)
3. Legacy `.teez/plugins/` if present

Manifests sorted by **priority** (higher first).

## Further reading

- [[Plugin Manifests]] — JSON schema
- [[Writing Plugins]] — step-by-step guide
- [[Lua Helper API]] — injected functions
- [[Built-in Runners]] — reference implementations

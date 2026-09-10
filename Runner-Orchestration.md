# Runner Orchestration

## `run_context`

High-level entry: given `DiscoveryContext` + `RunContext`, core:

1. Finds runner match for `target_path`
2. Loads Lua plugin from manifest
3. Calls `build_command`
4. Starts subprocess (or in-process worker)
5. Parses each stdout line via `parse_line`
6. Invokes callback with JSON events
7. Returns normalized exit code

## `list_context`

Calls plugin `list(context)` when defined; otherwise may run list command and parse output.

## Parallel runners

When multiple matches exist and `parallel_runners` is true, core may launch runners concurrently (implementation in `runner.cpp`). Each runner's events are multiplexed to the callback.

## Filters

`RunContext.filters` carries CLI filter state into Lua `context.filters`. Worker plugin encodes filters as `TEEZ_FILTERS` env JSON.

## In-process worker

```cpp
set_in_process_worker([](path, ostream&) { return run_worker(path, runtime, ostream); });
```

When set, worker plugin's command is not spawned — core calls the lambda instead.

## Coverage path

`run_coverage_context` uses plugin-specific coverage hooks when `--with-coverage` is active.

## Signals

`signals.cpp` registers SIGINT/SIGTERM handlers to terminate child process group. See [[Signals and Exit Codes]].

## Test report collection

CLI wraps callbacks with `TestRunCollector` to build canonical `TestRunReport` for `--report` output.

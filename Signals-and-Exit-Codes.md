# Signals and Exit Codes

## Constants (`exit_code.hpp`)

```cpp
kExitSuccess = 0;
kExitFailure = 1;
kExitInterrupted = 130;
```

## Normalization

`normalize_exit_code(interrupted, saw_failure, child_exit_code)` maps subprocess results:

- User interrupt → `130`
- Any test failure or error → `1`
- Clean pass → `0`

Child exit codes are not forwarded verbatim — teez normalizes for CI consistency.

## Signal registration

`register_signal_handlers()` installs handlers for SIGINT and SIGTERM during `teez run`. Cleans up on scope exit.

## Child termination

Active child PID is tracked; signal handler kills the process group to avoid orphaned pytest/ctest processes.

## Plugin errors

Lua exceptions and missing manifests throw `std::runtime_error` → CLI prints `error: ...` and returns `1`.

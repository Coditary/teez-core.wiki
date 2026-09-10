# Process Streaming

## Child process lifecycle

`process.cpp` spawns the command from `CommandSpec`:

- Sets environment variables from `spec.env`
- Reads **stdout** asynchronously line-by-line
- Waits for exit code
- Forwards lines to plugin `parse_line`

## Line protocol

Each line is passed as a Lua string. Plugins return event tables or `nil`. Core serializes events to JSON for the host callback.

## Signal handling

On SIGINT/SIGTERM:

1. Handler in `signals.cpp` fires
2. Active child process group receives signal
3. Run aborts with exit code `130`

## Platform notes

- POSIX: `fork` + `exec`, pipe for stdout
- macOS: `util.h` for `forkpty` where needed (not used for basic streaming)
- Portable `read_file_line()` via `fgets` (not GNU `getline`)

## In-process bypass

When `in_process_worker` callback is set, no subprocess is spawned for worker runs — events emitted directly from worker C++ code.

## Backpressure

Stdout is consumed on a dedicated thread; callback invoked synchronously per line. Heavy JSON parsing in callback may slow consumption.

## Testing

`test_process.cpp`, `test_process_extended.cpp` cover pipe reading and error paths.

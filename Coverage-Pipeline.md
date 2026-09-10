# Coverage Pipeline

## Reporters

Registered in `coverage_reporter.cpp`:

| Name | Output |
|------|--------|
| `json` | Canonical coverage table JSON |
| `msgpack` | Binary msgpack |
| `lcov` | LCOV tracefile |
| `cobertura` | Cobertura XML |
| `junit` | JUnit XML with line-rate metrics |

## Input formats

Readers accept **LCOV** or **Cobertura** as input (see `coverage_lcov.cpp`, `coverage_cobertura.cpp`).

## CLI resolution

`resolve_coverage_report_options()` merges:

1. Base config / profile `coverage_report` table
2. CLI `--reporter`, `--input`, `--output`, `--min-line-rate`

## Lua integration

`coverage_lua.cpp` exposes reporter names to Lua for plugins that emit coverage during test runs.

## Programmatic export

```cpp
export_coverage_report(options);  // coverage_reporter.hpp
```

## Tests

`test_coverage_reporter.cpp`, fixtures in `tests/fixtures/coverage/`.

User docs: [teez CLI Coverage](https://github.com/Coditary/teez-cli/wiki/Coverage).

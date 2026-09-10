# Test Report Model

Canonical structure: `TestRunReport` (`test_report.hpp`).

## Hierarchy

```
TestRunReport
├── metadata (command, config, timing)
└── suites[]
    ├── name, path
    └── cases[]
        ├── id, name, status
        ├── message, duration
        └── ...
```

## Codecs

`TestReportCodec` implementations:

| Name | Extension | Direction |
|------|-----------|-----------|
| `json` | `.json` | encode + decode |
| `junit` | `.xml` | encode + decode |
| `msgpack` | `.msgpack` | binary |
| `zst` | `.zst` | zstd-compressed msgpack |

CLI `--report` uses this registry.

## Collection

`TestRunCollector` listens to run events and builds the report incrementally:

- `begin_run` / `finish_run`
- `begin_suite` / per-event `on_event`
- Maps `pass`/`fail`/`skip` events to case status

## File API

```cpp
write_test_report(report, "junit", path);
auto report = read_test_report(path, "json");
```

## Round-trip tests

`test_test_codec.cpp` verifies JSON and JUnit round-trips preserve essential fields.

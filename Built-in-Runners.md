# Built-in Runners

Shipped in `teez-core/plugins/` and bundled with release binaries.

## pytest (`teez-plugin-pytest`)

| Anchors | `pytest.ini`, etc. |
| Command | `pytest` with collected test paths |
| List | `pytest --collect-only -q` |
| Parses | Node ids (`file::test`), pass/fail lines |

Runner config keys: `pattern` (`-k`), `markers` (`-m`), `args`, `include`, `exclude`.

## ctest (`teez-plugin-ctest`)

| Anchors | CTest build tree |
| Command | `ctest` with `-R`, `-E`, `-L`, parallelism |
| List | Parses `ctest -N` output |
| Special | Catch2 tree index for `:*` tests |

Runner config: `build_dir`, `regex`, `exclude`, `label`, `parallel`.

## teez-worker (`teez-plugin-worker`)

| Anchors | `*.teez.lua` |
| Command | `teez worker <dir>` or in-process |
| List | Worker `--list` |
| Events | Worker JSON lines from `parse_line` |

## dummy (`dummy.lua`)

Walking skeleton: runs `echo` with target path. Used in core unit tests.

## Harness plugins (not runners)

| Name | Purpose |
|------|---------|
| `process` | Subprocess lifecycle |
| `docker` | Container setup |
| `kubernetes` | K8s resources |
| `hyperfine` | Benchmark wrapper |
| `mqtt-tools` | MQTT test utilities |

See [[Harnesses]].

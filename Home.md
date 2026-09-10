# teez-core Wiki

**teez-core** is the orchestration library behind teez. It discovers plugins, loads Lua adapters, builds subprocess commands, streams stdout into a unified event model, and handles configuration, coverage, and test reports.

This wiki is for **contributors and integrators** who embed teez-core or write runner/harness plugins. End users should use the [teez CLI Wiki](https://github.com/Coditary/teez-cli/wiki).

## Quick links

| I want to… | Start here |
|------------|------------|
| Understand the architecture | [[Architecture]] |
| Write a new runner plugin | [[Writing Plugins]] |
| Define manifest anchors / globs | [[Plugin Manifests]] |
| See injected Lua APIs | [[Lua Helper API]] |
| Understand discovery priority | [[Discovery]] |
| Stream child process output | [[Process Streaming]] |
| Resolve `teez.config.lua` | [[Configuration Resolution]] |
| Build and run core tests | [[Building and Testing]] |

## Component map

```
teez-cli  ──►  teez-core  ──►  Lua plugin  ──►  child process
                    │                              (pytest, ctest, …)
                    └──► teez-worker (embedded or subprocess)
```

| Repo | Role |
|------|------|
| [teez-cli](https://github.com/Coditary/teez-cli) | Argument parsing, terminal UI, user commands |
| **teez-core** | Discovery, plugins, process orchestration, reports |
| [teez-worker](https://github.com/Coditary/teez-worker) | `*.teez.lua` test runtime |

## Chapters

- **[[Architecture]]** — data flow, key C++ types
- **[[Plugin System]]** — manifest + Lua contract
- **[[Plugin Manifests]]** — JSON schema, anchors, priority
- **[[Writing Plugins]]** — `list`, `build_command`, `parse_line`
- **[[Discovery]]** — matching rules, implicit worker fallback
- **[[Runner Orchestration]]** — `run_context`, parallel runners
- **[[Configuration Resolution]]** — parent search, profiles, projects
- **[[Lua Helper API]]** — `fs`, `json`, `sys`, `filter`
- **[[Built-in Runners]]** — pytest, ctest, worker, dummy
- **[[Harnesses]]** — process, docker, kubernetes, …
- **[[Process Streaming]]** — async stdout, signals, exit codes
- **[[Test Report Model]]** — canonical JSON, codecs
- **[[Coverage Pipeline]]** — LCOV, Cobertura, JUnit export
- **[[Signals and Exit Codes]]** — SIGINT, CI exit mapping
- **[[Building and Testing]]** — CMake, Catch2, fuzz
- **[[Integrating teez-core]]** — embed in your own binary
